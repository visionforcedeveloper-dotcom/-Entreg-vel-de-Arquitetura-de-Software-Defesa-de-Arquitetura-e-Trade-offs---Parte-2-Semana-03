[← Voltar ao README](../README.md)

# Apresentação — Defesa Arquitetural: Os Três Sistemas

> **Referências:** [ADR-001 E-commerce](../adr/adr-001-ecommerce.md) · [ADR-002 Banco](../adr/adr-002-banco.md) · [ADR-003 Jogo](../adr/adr-003-jogo.md)

---

## Slide 1 — O que estamos decidindo (e por que importa)

Arquitetura não é sobre escolher o que está na moda. É sobre entender o que o sistema não pode errar — e fazer a escolha que reduz o risco certo, mesmo que introduza outros.

Neste estudo de caso, analisamos três sistemas com necessidades radicalmente diferentes:

| Sistema | O que não pode falhar |
|---|---|
| E-commerce | Estar de pé e aceitando pedidos no pico |
| App Bancário | Nunca processar uma transação errada |
| Jogo Multiplayer | Responder em milissegundos |

Cada um recebeu um estilo arquitetural diferente. Vamos explicar por quê.

---

## Slide 2 — E-commerce: RNFs e Prioridades

**Atributo dominante (ISO 25010): Confiabilidade — Disponibilidade**

| Prioridade | RNF | Métrica |
|---|---|---|
| 🔴 Crítica | Escalabilidade elástica (EC-01) | Disponibilidade ≥ 99,9% no pico; RTO ≤ 15 min |
| 🔴 Crítica | Autoscaling do checkout (EC-02) | Autoscaling ativo em ≤ 5 min; ≥ 500 req/s |
| 🟡 Alta | Desempenho do catálogo (EC-03) | p99 ≤ 500 ms |
| 🟡 Alta | RPO de pedidos (EC-04) | RPO ≤ 15 min |
| 🟡 Alta | Segurança de pagamento (EC-05) | 100% via PCI-DSS |

O problema central: o tráfego sobe 10x na Black Friday em questão de horas, sem aviso preciso. O sistema precisa absorver isso sem mostrar erro 503 para quem está com o cartão na mão.

---

## Slide 3 — App Bancário: RNFs e Prioridades

**Atributo dominante (ISO 25010): Segurança**

| Prioridade | RNF | Métrica |
|---|---|---|
| 🔴 Crítica | Consistência ACID (BK-01) | 100% das transações ACID; RPO = 0 |
| 🔴 Crítica | Resistência a ataques (BK-02) | ≤ 5 tentativas antes de bloqueio; MFA obrigatório |
| 🟡 Alta | Auditoria imutável (BK-03) | 100% das operações registradas; retenção 5 anos |
| 🟡 Alta | Disponibilidade sob DDoS (BK-04) | Núcleo transacional ≥ 99,95%/mês |
| 🟡 Alta | Conformidade LGPD (BK-06) | Zero acesso não autorizado a dados pessoais |

O banco prefere estar lento ou temporariamente fora do ar a processar uma transação incorreta. Essa hierarquia guia tudo.

---

## Slide 4 — Jogo Multiplayer: RNFs e Prioridades

**Atributo dominante (ISO 25010): Desempenho — Eficiência Temporal**

| Prioridade | RNF | Métrica |
|---|---|---|
| 🔴 Crítica | Tick rate do servidor (JG-01) | ≥ 20 Hz (atualização a cada ≤ 50 ms) |
| 🔴 Crítica | Latência de round-trip (JG-02) | p99 ≤ 100 ms nominal / ≤ 250 ms pico |
| 🟡 Alta | Escalabilidade de sessões (JG-03) | 10x sessões em ≤ 10 min |
| 🟡 Alta | Reconexão rápida (JG-04) | Estado restaurado em ≤ 3 s |
| 🟡 Alta | Protocolo de rede (JG-06) | UDP; overhead ≤ 5% do payload |

Consistência forte é conscientemente sacrificada aqui. O cliente prevê o movimento localmente; o servidor reconcilia depois. Isso é uma decisão de engenharia — não um descuido.

---

## Slide 5 — Decisão Arquitetural: E-commerce → Microsserviços

> **[ADR-001](../adr/adr-001-ecommerce.md)**

**Escolha:** Microsserviços (com Event-Driven nos fluxos assíncronos)

> 🍽️ **Analogia:** praça de alimentação — cada serviço opera e escala sozinho. Se a pizzaria tem problema, a hamburgueria continua vendendo.

**Por que funciona:** no pico da Black Friday, o gargalo está no checkout. Com microsserviços, damos autoscaling independente ao checkout sem mexer no catálogo. Filas absorvem o excesso de pedidos sem derrubar o sistema.

**⚠️ O lado ruim (trade-off assumido):**
Complexidade operacional cresce muito. Rastrear uma falha em produção exige observabilidade distribuída. Uma compra simples envolve chamadas entre 4 serviços — cada uma é um ponto de falha que precisa de retry e circuit breaker. Custo de DevOps e infraestrutura é significativamente maior que um monolito.

---

## Slide 6 — Decisão Arquitetural: App Bancário → Monolito Modular

> **[ADR-002](../adr/adr-002-banco.md)**

**Escolha:** Monolito Modular

> 🏦 **Analogia:** cofre-forte de banco — compartimentado por dentro (módulos), robusto por fora, não é o mais ágil de reformar mas é exatamente o que você quer quando está guardando dinheiro de verdade.

**Por que funciona:** transações ACID garantidas sem saga distribuída. Superfície de ataque menor (sem APIs internas, sem comunicação de rede entre módulos). Auditoria centralizada. Conformidade com BACEN e LGPD mais direta.

**⚠️ O lado ruim (trade-off assumido):**
Escala vertical tem teto. Para times grandes, coordenar deploy do sistema inteiro para mudar um módulo é lento. Sem disciplina, os módulos começam a se acoplar e o "modular" some — fica só o monolito.

---

## Slide 7 — Decisão Arquitetural: Jogo Multiplayer → Servidor Autoritativo + Event-Driven

> **[ADR-003](../adr/adr-003-jogo.md)**

**Escolha:** Servidor Autoritativo (loop de gameplay) + Event-Driven (serviços de apoio)

> ⚽ **Analogia:** árbitro de futebol — os jogadores antecipam as jogadas (predição do cliente), mas a decisão que vale é a do árbitro (servidor). Se o árbitro não apitou, não foi gol.

**Por que funciona:** tick fixo no servidor + client-side prediction = jogo responsivo mesmo com 80 ms de latência de rede. Sharding por grupo de partidas permite escalar horizontalmente no lançamento sem afetar sessões em andamento.

**⚠️ O lado ruim (trade-off assumido):**
Implementar predição + reconciliação corretamente é difícil. Erros viram "rubber banding" visível. Servidores stateful custam mais por jogador simultâneo que APIs stateless. Consistência eventual cria artefatos visuais que precisam ser suavizados no cliente.

---

## Slide 8 — Diagrama C4: E-commerce (nível Container)

> **Sistema:** E-commerce · **Nível:** Container

```mermaid
flowchart TD
    subgraph Clientes
        A[Usuário Web\nbrowser]
        B[Usuário Mobile\napp iOS/Android]
    end

    subgraph Gateway
        C[API Gateway\nautenticação, rate limit, roteamento]
        D[CDN\nassets estáticos e catálogo em cache]
    end

    subgraph Microsserviços
        E[Serviço de Catálogo\nprodutos e preços]
        F[Serviço de Carrinho\nsessão de compra]
        G[Serviço de Checkout\nconfirmação de pedido]
        H[Serviço de Pagamento\nintegração PCI-DSS]
        I[Serviço de Estoque\nreserva e baixa]
        J[Serviço de Notificação\ne-mail / push]
    end

    subgraph Mensageria
        K[Fila de Eventos\nex.: pedido confirmado, estoque reservado]
    end

    subgraph Dados
        L[(DB Catálogo)]
        M[(DB Pedidos)]
        N[(DB Estoque)]
    end

    A --> C
    B --> C
    A --> D
    C --> E
    C --> F
    C --> G
    G --> H
    G --> K
    K --> I
    K --> J
    E --> L
    G --> M
    I --> N
```

**Leitura rápida:** o usuário passa pelo gateway, que roteia para o serviço correto. Checkout confirma o pedido, publica um evento na fila, e os serviços de estoque e notificação consomem de forma assíncrona — sem bloquear a resposta para o cliente.

---

## Slide 9 — Simulação de Crise: E-commerce — Black Friday

**Pergunta:** o que acontece se o e-commerce crescer 10x em 1 mês?

**Cenário:** a Black Friday começa às 00h. Em 20 minutos, o tráfego chega a 10x o volume médio.

| RNF impactado | O que acontece | Como a arquitetura responde |
|---|---|---|
| EC-01 — Disponibilidade | Volume de requisições explode no checkout e pagamento | Autoscaling sobe novas instâncias dos serviços de checkout e pagamento automaticamente. Outros serviços não são afetados. |
| EC-02 — Autoscaling | Pico súbito sem aviso prévio | Autoscaling configurado para reagir em ≤ 5 minutos. Filas de eventos absorvem pedidos que chegam antes das novas instâncias subirem. |

**Resultado esperado:** o catálogo fica em cache via CDN (sem pressão no serviço). O checkout escala para absorver o pico. Os pedidos que chegam durante o autoscaling ficam na fila e são processados quando as instâncias sobem. Disponibilidade ≥ 99,9% mantida.

**O que poderia dar errado:** se o banco de dados de pedidos não estiver preparado para o volume de escritas, ele se torna o gargalo mesmo com autoscaling nos serviços. Mitigação: pool de conexões adequado, réplicas de leitura e particionamento do banco de pedidos.

---

## Slide 10 — Simulação de Crise: App Bancário — Ataque Hacker

**Pergunta:** o que acontece se o banco sofrer um ataque de credential stuffing e DDoS simultâneos?

**Cenário:** um atacante usa uma lista de 1 milhão de e-mails e senhas vazados de outros serviços para tentar acessar contas bancárias. Ao mesmo tempo, um DDoS tenta derrubar a API de autenticação.

| RNF impactado | O que acontece | Como a arquitetura responde |
|---|---|---|
| BK-02 — Segurança | 50.000 tentativas de login por minuto com credenciais inválidas | Rate limiting bloqueia IPs com mais de 5 tentativas falhas. Contas-alvo são bloqueadas temporariamente. MFA exigido para transações. |
| BK-04 — Disponibilidade sob DDoS | Tráfego malicioso tenta saturar a camada de autenticação | WAF e load balancer absorvem o tráfego malicioso antes de chegar ao núcleo. O módulo de transferências continua processando as transações legítimas em andamento. |
| BK-01 — Consistência ACID | Tentativa de acesso a contas durante instabilidade | O núcleo transacional não é afetado pelo DDoS (isolado pela camada de borda). Saldo permanece íntegro e consistente durante todo o ataque. |

**Resultado esperado:** contas potencialmente comprometidas são bloqueadas preventivamente com notificação ao usuário. O saldo de nenhum cliente é alterado. O serviço de consulta de saldo pode ficar degradado; transferências grandes ficam suspensas temporariamente. A trilha de auditoria registra cada tentativa de acesso para análise forense posterior.

---

## Slide 11 — Simulação de Crise: Jogo Multiplayer — Pico de Lançamento

**Pergunta:** o que acontece se o jogo crescer 10x em jogadores simultâneos no dia do lançamento?

**Cenário:** o jogo lança às 18h de sexta. Em 2 horas, 10x o volume esperado de jogadores tenta entrar.

| RNF impactado | O que acontece | Como a arquitetura responde |
|---|---|---|
| JG-02 — Latência | Mais jogadores por servidor aumenta o processamento por tick | O sistema cria novos shards (instâncias de servidor de jogo) para novas partidas. Partidas em andamento não são afetadas. |
| JG-03 — Escalabilidade | 10x de sessões simultâneas precisam ser alocadas | Autoscaling de servidores de jogo cria novas instâncias em ≤ 10 minutos. Fila de matchmaking absorve os jogadores aguardando. |
| JG-01 — Tick rate | Servidor potencialmente sobrecarregado | Cada shard tem um limite de partidas. Se o shard está cheio, novas partidas são alocadas num shard novo. O tick rate do shard atual não é afetado. |

**O componente que degrada primeiro:** a fila de matchmaking. Jogadores podem esperar mais tempo para entrar numa partida. Isso é aceitável — o jogador aguarda numa tela de espera, mas quando entra, a experiência é a mesma de sempre.

**O que a arquitetura não resolve:** se a infraestrutura regional não tiver servidores suficientes disponíveis para alocar novos shards, a fila de espera cresce indefinidamente. Mitigação: pre-warming de servidores antes do lançamento e acordos de capacidade com o provedor de cloud.

---

## Slide 12 — Conclusão

Nenhuma das três decisões é "a melhor arquitetura". Cada uma é a melhor resposta para um problema específico.

**O que aprendemos:**

- Microsserviços resolvem escala elástica — mas criam complexidade operacional que precisa ser gerenciada ativamente.
- Monolito Modular resolve consistência e segurança — mas tem teto de escala e exige disciplina de times.
- Servidor Autoritativo resolve latência em tempo real — mas exige implementação cuidadosa de reconciliação e tem custo de infraestrutura por jogador mais alto.

**A pergunta que valida qualquer escolha arquitetural não é "está na moda?" — é "resolve o problema certo e o time consegue operar isso?"**

Toda escolha tem um lado ruim. Quem não menciona o lado ruim não entende a escolha que fez.
