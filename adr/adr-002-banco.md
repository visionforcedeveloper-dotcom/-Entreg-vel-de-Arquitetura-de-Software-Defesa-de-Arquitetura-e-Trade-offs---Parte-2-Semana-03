[← Voltar ao README](../README.md)

# ADR-002 — App Bancário: Monolito Modular

**Status:** Aceito
**Relacionados:** [Requisitos Não-Funcionais do App Bancário](../requisitos/requisitos-nao-funcionais.md#2-app-bancário) · [ADR-001](adr-001-ecommerce.md) · [ADR-003](adr-003-jogo.md)

---

## Contexto

O app bancário é um sistema que gerencia contas, transferências, pagamentos e crédito para pessoas físicas. Parece simples dito assim, mas a complexidade está nos detalhes: cada operação envolve dinheiro real de verdade, e qualquer inconsistência — um débito que sai sem o crédito correspondente, um saldo exibido errado, uma sessão sequestrada — tem consequência direta na vida financeira do cliente e responsabilidade legal para o banco.

Os RNFs dominantes são [consistência transacional ACID (BK-01)](../requisitos/requisitos-nao-funcionais.md#2-app-bancário) e [segurança (BK-02)](../requisitos/requisitos-nao-funcionais.md#2-app-bancário). O banco opera sob regulação do BACEN e da LGPD, o que significa que rastreabilidade, integridade de dados e controle de acesso não são opções — são obrigações legais.

O atributo de qualidade dominante, segundo a [ISO/IEC 25010](../requisitos/requisitos-nao-funcionais.md#2-app-bancário), é **Segurança**. O sistema prefere ser lento ou temporariamente indisponível a processar uma transação incorreta ou expor dados de um cliente.

---

## Alternativas Consideradas

### Microsserviços

**Vantagens:** escalabilidade independente por domínio (consulta de saldo pode escalar separado de transferências), times autônomos, deploys independentes.

**Desvantagens quanto a segurança e consistência:** consistência distribuída em microsserviços exige implementação de sagas ou two-phase commit — ambas aumentam a complexidade e criam janelas de inconsistência. Se o serviço de débito confirmar e o de crédito falhar antes de registrar, o dinheiro some até a compensação rodar. A superfície de ataque de rede entre serviços também aumenta: cada comunicação interna é um vetor adicional.

**Motivo da rejeição:** o risco de inconsistência transacional em sistemas de pagamento é inaceitável com consistência distribuída. A complexidade adicional de segurança (autenticação entre serviços, secrets management, comunicação mútua TLS) supera os benefícios de escalabilidade para o volume típico de um app bancário.

---

### Event-Driven (puro)

**Vantagens:** excelente desacoplamento, resiliência a falhas pontuais, bom para notificações e processamento de extratos.

**Desvantagens quanto a segurança e consistência:** eventos assíncronos criam uma janela entre o momento em que o débito é enfileirado e o momento em que o crédito é confirmado. Para notificações e relatórios isso é aceitável; para o núcleo transacional de um banco, não. Um cliente que transferiu R$ 1.000 e vê o saldo inalterado por 3 segundos vai ligar para o SAC imediatamente.

**Motivo da rejeição:** assincronicidade no núcleo transacional é incompatível com a exigência de consistência imediata (RPO = 0) e com as expectativas regulatórias de integridade de saldo.

---

### Peer-to-Peer

**Vantagens:** sem servidor central, custo de infraestrutura reduzido.

**Desvantagens quanto a segurança e consistência:** é essencialmente impossível implementar controle centralizado de saldo, auditoria regulatória e políticas de segurança num modelo P2P. Cada peer seria um vetor de ataque e não haveria uma fonte de verdade para o saldo.

**Motivo da rejeição:** incompatível com os requisitos de um sistema bancário regulado.

---

## Decisão

**Monolito Modular** é o estilo arquitetural escolhido para o app bancário.

O sistema será organizado em módulos bem definidos dentro de um único processo: **autenticação**, **contas e saldo**, **transferências e pagamentos**, **crédito**, **notificações** e **auditoria**. Cada módulo tem suas responsabilidades claramente delimitadas, mas a transação financeira acontece dentro do mesmo processo e do mesmo banco de dados relacional — o que garante ACID nativo, sem nenhuma magia de consistência distribuída.

**Por que isso funciona para banco?** Porque a maioria dos problemas de um app bancário não é de escala horizontal — é de corretude e segurança. Um banco com 2 milhões de usuários ativos consegue operar perfeitamente num monolito bem projetado. O que ele não consegue é abrir mão da garantia de que "se debitou, creditou" — e essa garantia é trivial num banco de dados relacional com transação ACID, e complexa demais numa arquitetura distribuída.

A conformidade regulatória também fica mais simples: um único ponto de verdade para o saldo, um único fluxo de auditoria, uma superfície de ataque menor.

> **Analogia:** Pensa num cofre-forte de banco. É uma estrutura pesada, robusta e compartimentada por dentro (os módulos). Não é a construção mais ágil de reformar — para mudar uma parede interna, você precisa coordenar com a segurança do prédio inteiro. Mas é exatamente isso que você quer: previsibilidade, controle e uma superfície de ataque mínima. Um prédio de microsserviços com 20 portas é mais moderno, mas cada porta é uma entrada em potencial.

---

## Status

**Aceito.**

---

## Consequências

### O que ganhamos

- **Consistência transacional garantida:** toda transferência é uma transação ACID no banco de dados. Débito e crédito acontecem atomicamente. Não existe estado intermediário inconsistente visível para o cliente ou para o sistema.
- **Superfície de ataque reduzida:** sem comunicação de rede entre serviços internos, não há APIs internas para autenticar, secrets entre serviços para gerenciar, nem tráfego interno para interceptar.
- **Auditoria e rastreabilidade simplificadas:** um único fluxo de execução facilita a geração de trilha de auditoria imutável ([BK-03](../requisitos/requisitos-nao-funcionais.md#2-app-bancário)), o que é exigência do BACEN.
- **Conformidade regulatória mais direta:** LGPD e regulações do BACEN são mais fáceis de demonstrar quando há um único ponto de verdade para os dados do cliente.
- **Resiliência a ataques de credential stuffing e DDoS:** com rate limiting e bloqueio de conta centralizado no módulo de autenticação ([BK-02](../requisitos/requisitos-nao-funcionais.md#2-app-bancário)), ataques de força bruta são barrados antes de chegarem ao núcleo transacional. Em caso de DDoS, o WAF e o load balancer absorvem o tráfego malicioso; o núcleo continua processando as transações legítimas em andamento, e o saldo permanece íntegro.

### O que assumimos como custo (a dívida que entra junto)

- **Escalabilidade limitada no núcleo transacional:** a lógica de transferência não escala horizontalmente de forma trivial — escalar verticalmente (mais memória, mais CPU por instância) tem um teto. Se o banco crescer para dezenas de milhões de usuários com altíssimo volume de transferências simultâneas, será necessário repensar a arquitetura.
- **Velocidade de entrega menor para times grandes:** quando 5 times diferentes precisam mudar o mesmo código, coordenação de merge e deploy se torna um gargalo. Um novo módulo de crédito não sobe sozinho — sobe junto com o resto do sistema.
- **Risco de acoplamento progressivo:** monolitos modulares exigem disciplina. Sem governance ativa, os módulos começam a se chamar diretamente, as fronteiras somem, e o "modular" vira só "monolito". Isso é uma dívida técnica que cresce silenciosamente se não for gerenciada.
- **Custo de consistência no desempenho:** transações ACID com isolamento alto (serializable ou repeatable read) adicionam lock contention em momentos de alta concorrência. Um pico de transferências simultâneas pode aumentar o tempo de resposta mesmo que o servidor tenha CPU e memória sobrando.

**O trade-off central:** a arquitetura troca agilidade de escala e velocidade de entrega por corretude garantida e segurança estrutural. Para um banco, esse é o trade-off certo. Para uma startup de tecnologia sem obrigação regulatória, provavelmente não seria.
