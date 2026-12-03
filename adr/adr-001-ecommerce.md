[← Voltar ao README](../README.md)

# ADR-001 — E-commerce: Microsserviços

**Status:** Aceito
**Relacionados:** [Requisitos Não-Funcionais do E-commerce](../requisitos/requisitos-nao-funcionais.md#1-e-commerce) · [ADR-002](adr-002-banco.md) · [ADR-003](adr-003-jogo.md)

---

## Contexto

A plataforma de e-commerce é um sistema de varejo online que precisa funcionar durante os picos mais intensos do calendário comercial — especialmente a Black Friday, quando o volume de requisições pode chegar a **10x o tráfego médio em questão de horas**, sem qualquer previsão exata de quando vai subir ou cair.

Os RNFs mais críticos aqui são [escalabilidade elástica (EC-01, EC-02)](../requisitos/requisitos-nao-funcionais.md#1-e-commerce) e disponibilidade. O sistema precisa estar de pé e aceitando pedidos mesmo sob pressão extrema. Não adianta o catálogo ser lindo se o checkout cair no pico. O atributo de qualidade dominante, segundo a [ISO/IEC 25010](../requisitos/requisitos-nao-funcionais.md#1-e-commerce), é **Confiabilidade — Disponibilidade**.

O maior risco do negócio não é performance fina — é o sistema simplesmente não aguentar a carga e mostrar uma página de erro quando o cliente está com o cartão na mão.

---

## Alternativas Consideradas

### Monolito Modular

**Vantagens:** mais simples de desenvolver, testar e fazer deploy. Um único processo facilita transações internas (sem chamadas de rede). Funciona bem para times pequenos.

**Desvantagens quanto à escalabilidade elástica:** o monolito só escala como um bloco inteiro. Se o módulo de checkout está sobrecarregado, você precisa subir mais instâncias de tudo — incluindo o catálogo e o módulo de relatórios que nem estão sendo muito usados. É desperdício de recurso e tem um teto prático de escala horizontal.

**Motivo da rejeição:** não resolve o problema central. Durante uma Black Friday, o gargalo está no checkout e no pagamento. Escalar o sistema inteiro só por causa de dois módulos é ineficiente e tem limite.

---

### Event-Driven (puro)

**Vantagens:** excelente para desacoplar fluxos assíncronos como envio de e-mail de confirmação, atualização de estoque e geração de nota fiscal. Absorve picos com filas.

**Desvantagens quanto à escalabilidade elástica:** quando aplicado ao fluxo principal de compra (catálogo → carrinho → checkout), consistência eventual é um problema sério. O usuário adiciona um produto ao carrinho, o estoque cai antes de confirmar o pedido, e há uma janela de inconsistência que pode resultar em overselling. Para fluxos assíncronos, Event-Driven é ótimo; para o coração da transação de venda, é arriscado.

**Motivo da rejeição:** não adequado como estilo principal. Será usado como padrão de comunicação *dentro* dos microsserviços para os fluxos assíncronos, mas não como estilo arquitetural central.

---

### Peer-to-Peer

**Vantagens:** elimina o servidor central, custa menos em infraestrutura dedicada.

**Desvantagens quanto à escalabilidade elástica:** completamente inadequado para e-commerce. Não existe modelo coerente de catálogo, gestão de estoque centralizado, processamento de pagamento ou conformidade fiscal sem um servidor autoritativo. P2P é viável para compartilhamento de arquivos ou chat; não para transações financeiras e gestão de inventário.

**Motivo da rejeição:** incompatível com os requisitos do negócio.

---

## Decisão

**Microsserviços** é o estilo arquitetural escolhido para o e-commerce.

A plataforma será organizada em serviços independentes: **catálogo**, **carrinho**, **checkout**, **pagamento**, **estoque** e **notificação**. Cada serviço tem seu próprio banco de dados e pode escalar independentemente. Os fluxos assíncronos (confirmação de pedido, atualização de estoque, geração de NF-e) se comunicam via filas de eventos (mensageria), que funcionam como um buffer natural durante picos.

**Por que isso resolve o problema?** Porque no pico da Black Friday, o gargalo está no checkout e no pagamento — não no catálogo. Com microsserviços, dá para subir 50 instâncias do serviço de checkout sem tocar no catálogo. Quando o pico passa, essas instâncias descem automaticamente. O sistema escala onde precisa, quando precisa.

> **Analogia:** Pensa numa praça de alimentação de shopping. Cada lanchonete (serviço) opera de forma independente, tem sua própria fila, contrata quantos funcionários precisar e não para de funcionar se a pizzaria ao lado tiver problema. Num monolito, seria como um restaurante gigante com um único caixa para todos os pedidos — se o caixa travar, ninguém come.

---

## Status

**Aceito.**

---

## Consequências

### O que ganhamos

- **Escala independente por serviço:** o checkout e o pagamento podem escalar para absorver a Black Friday sem desperdiçar recursos em serviços que não estão sobrecarregados.
- **Tolerância a falha isolada:** se o serviço de notificação cair, o pedido ainda é processado. O e-mail de confirmação pode vir com atraso; o cliente não perde a compra.
- **Times autônomos:** times diferentes podem trabalhar e fazer deploy do catálogo e do checkout sem coordenação, o que acelera o desenvolvimento.
- **Absorção de picos via filas:** os eventos assíncronos criam um buffer que suaviza picos de processamento backend sem impactar a experiência do usuário.

### O que assumimos como custo (a dívida que entra junto)

- **Complexidade de monitoramento:** com vários serviços rodando, rastrear uma falha exige observabilidade distribuída (logs centralizados, tracing, alertas por serviço). Sem isso, um bug é difícil de diagnosticar.
- **Comunicação de rede entre serviços:** uma compra simples envolve chamadas entre catálogo, checkout, pagamento e estoque. Cada chamada é um ponto de falha potencial. É necessário implementar retry, circuit breaker e timeout — o que adiciona complexidade.
- **Consistência eventual entre serviços:** o estoque pode ficar momentaneamente inconsistente com o checkout. Precisa de lógica de compensação (ex: reserva de estoque, saga pattern) para evitar overselling.
- **Custo operacional mais alto:** cada serviço tem seu ambiente, seu banco de dados, sua pipeline de CI/CD. O custo de infraestrutura e de DevOps é significativamente maior que um monolito. Um time pequeno sem maturidade pode se perder nessa complexidade.

**Resumindo o trade-off central:** ganhamos a capacidade de escalar pontualmente e tolerar falhas parciais, mas pagamos com complexidade operacional. Essa troca faz sentido para um e-commerce que precisa sobreviver à Black Friday; não faria sentido para um CRUD interno com 50 usuários.
