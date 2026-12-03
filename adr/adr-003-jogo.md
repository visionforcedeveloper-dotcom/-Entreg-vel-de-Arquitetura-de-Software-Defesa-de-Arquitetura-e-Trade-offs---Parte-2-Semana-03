[← Voltar ao README](../README.md)

# ADR-003 — Jogo Multiplayer: Servidor Autoritativo com Event-Driven nos serviços de apoio

**Status:** Aceito
**Relacionados:** [Requisitos Não-Funcionais do Jogo Multiplayer](../requisitos/requisitos-nao-funcionais.md#3-jogo-multiplayer) · [ADR-001](adr-001-ecommerce.md) · [ADR-002](adr-002-banco.md)

---

## Contexto

O jogo é um título multiplayer online em tempo real — pensa em algo como um shooter ou RPG de ação com partidas competitivas. O que define a qualidade desse produto não é uma lista de funcionalidades; é a **sensação de responsividade**. O jogador pressiona um botão e precisa ver o resultado imediatamente. Se houver qualquer atraso perceptível, a experiência quebra.

Os RNFs dominantes são [tick rate ≥ 20 Hz (JG-01)](../requisitos/requisitos-nao-funcionais.md#3-jogo-multiplayer) e [latência de round-trip com p99 ≤ 100 ms em condição nominal / ≤ 250 ms em pico (JG-02)](../requisitos/requisitos-nao-funcionais.md#3-jogo-multiplayer). O atributo de qualidade dominante, segundo a [ISO/IEC 25010](../requisitos/requisitos-nao-funcionais.md#3-jogo-multiplayer), é **Desempenho — Eficiência Temporal**.

Aqui, consistência forte é deliberadamente sacrificada. O cliente prevê o próprio movimento localmente (client-side prediction) e o servidor reconcilia o estado depois. Essa é uma escolha de engenharia consciente, não um descuido — é exatamente o que permite que o jogo pareça responsivo mesmo com 80 ms de latência de rede.

---

## Alternativas Consideradas

### Monolito Modular

**Vantagens:** mais simples de desenvolver. Um único processo com estado do mundo compartilhado em memória, sem latência de rede interna.

**Desvantagens quanto à latência:** quando o jogo tem milhares de partidas simultâneas num único processo, qualquer operação pesada (salvamento de ranking, matchmaking) bloqueia o loop principal de jogo. Não há como isolar shards de partidas independentes sem travar umas nas outras. Escala vertical tem teto físico, e o gargalo aparece exatamente no pico de lançamento.

**Motivo da rejeição:** não isola partidas; um evento de matchmaking intenso pode degradar o tick rate de partidas em andamento. Escala ruim para o pico de lançamento.

---

### Microsserviços (para o loop de gameplay)

**Vantagens:** isolamento de falhas, escalabilidade independente por função.

**Desvantagens quanto à latência:** o problema é físico: se o loop de jogo precisa chamar um microsserviço de colisão, um de inventário e um de posição a cada tick (50 ms), os saltos de rede consomem grande parte do budget de latência antes de qualquer processamento. Microsserviços fazem sentido para serviços de apoio (matchmaking, chat, ranking) — não para o coração do gameplay que precisa responder em dezenas de milissegundos.

**Motivo da rejeição:** latência de rede entre serviços no loop de jogo é incompatível com os requisitos de round-trip. Será usado apenas para serviços de apoio assíncronos.

---

### Peer-to-Peer (puro)

**Vantagens:** sem servidor central, latência direta entre jogadores pode ser menor, custo de infraestrutura reduzido.

**Desvantagens quanto à latência e segurança:** sem um árbitro central, qualquer cliente pode enviar posições impossíveis (speedhack, teleporte) e os outros clientes precisariam decidir quem acreditar — o que cria conflito de estado. Além disso, NAT traversal e firewall tornam P2P pouco confiável em redes domésticas. P2P funciona bem para voz e chat; para gameplay competitivo autoritativo, é uma abertura para trapaça em escala.

**Motivo da rejeição:** sem autoridade central, anti-cheat básico ([JG-05](../requisitos/requisitos-nao-funcionais.md#3-jogo-multiplayer)) é inviável. O modelo P2P pode ser usado como complemento para voz/chat onde latência direta importa, mas não como estilo principal.

---

## Decisão

**Servidor Autoritativo com Event-Driven nos serviços de apoio** é o estilo escolhido.

O loop de gameplay roda num servidor dedicado por shard de partidas: o servidor processa o estado do mundo em tick fixo (≥ 20 Hz), recebe as ações dos clientes, valida e aplica ao estado oficial, e distribui o estado atualizado de volta. Os clientes executam client-side prediction localmente para parecer responsivos e reconciliam com o estado do servidor quando o pacote chega.

Os serviços de apoio — matchmaking, ranking, chat, persistência de progresso — são desacoplados via mensageria (Event-Driven). Eles não precisam responder em milissegundos, então assincronicidade é bem-vinda aqui.

**Consistência eventual é uma escolha, não uma limitação:** quando dois jogadores têm percepções ligeiramente diferentes do mesmo momento (ex.: um vê o outro numa posição e o servidor tem outra), o servidor reconcilia e o cliente aplica uma correção suave. O jogador pode ver um pequeno "salto" de posição — isso é aceitável e esperado. O que não é aceitável é o jogo esperar confirmação do servidor antes de exibir o movimento local.

> **Analogia:** Pensa num árbitro de futebol. Os jogadores (clientes) antecipam as jogadas, discutem, comemoraram — mas a decisão final que vale é a do árbitro (servidor). Se um jogador acha que fez gol e o árbitro não apita, o gol não conta. A autoridade está no árbitro. Os jogadores podem discordar por um segundo, mas o estado oficial é o que o árbitro diz.

---

## Status

**Aceito.**

---

## Consequências

### O que ganhamos

- **Latência percebida baixa:** client-side prediction faz o jogo parecer responsivo localmente, enquanto o servidor reconcilia em background. O jogador não espera o servidor; ele antecipa.
- **Autoridade anti-cheat:** como o servidor valida todas as ações antes de aplicar ao estado oficial ([JG-05](../requisitos/requisitos-nao-funcionais.md#3-jogo-multiplayer)), movimentos impossíveis são rejeitados em até 1 tick. Isso não elimina trapaça, mas elimina as formas mais grosseiras.
- **Escalabilidade horizontal por sharding:** cada servidor gerencia um conjunto de partidas independentes. No pico de lançamento, novas instâncias de servidor são criadas para novos shards — as partidas existentes não são afetadas. Isso atende ao requisito de [10x de jogadores simultâneos (JG-03)](../requisitos/requisitos-nao-funcionais.md#3-jogo-multiplayer).
- **Isolamento de falha por shard:** se um servidor de jogo travar, apenas as partidas daquele shard são afetadas. O resto do sistema continua funcionando.

### O que assumimos como custo (a dívida que entra junto)

- **Complexidade de sincronização de estado:** implementar client-side prediction + server reconciliation corretamente é difícil. Erros aqui aparecem como "rubber banding" (o personagem volta para uma posição anterior) ou "teleporte" visível para o jogador. O impacto observável é direto na experiência. A mitigação é uma camada de interpolação suave no cliente e uma tolerância de divergência configurável antes de aplicar correção brusca.

- **Tolerância a trapaça tem limite:** o servidor autoritativo bloqueia speedhack e teleporte, mas trapaças no nível de aimbot (que rodam localmente e imitam input humano) exigem um sistema de anti-cheat separado no cliente. A arquitetura não resolve isso sozinha; ela apenas cria a base para que a detecção faça sentido. A mitigação é aceitar que o servidor cuida da validação de estado, e um serviço adicional de anti-cheat cuida de comportamento anômalo ao longo do tempo.

- **Consistência eventual causa artefatos visíveis:** como mencionado, dois jogadores podem ver momentaneamente estados diferentes. Exemplo: o Jogador A atira no Jogador B no momento exato em que o B se move. Do lado do A, o tiro acertou; do lado do servidor, o B já tinha saído. O servidor aplica a lógica de lag compensation para ser justo, mas artefatos existem. A mitigação é uma janela de lag compensation (tipicamente 100–200 ms) e comunicação clara de que o jogo usa servidor autoritativo, o que define expectativas.

- **Custo de servidores dedicados:** diferente de hospedar uma API stateless, servidores de jogo são stateful e rodam com tick fixo — consomem CPU mesmo em partidas com poucos jogadores. O custo de infraestrutura por jogador simultâneo é mais alto. A mitigação é alocar servidores por shard dinamicamente e desalocar quando a partida termina.

**O trade-off central:** consistência forte é trocada por responsividade. Precisão perfeita de estado é trocada por uma experiência que parece viva. Para um jogo competitivo, esse é o trade-off obrigatório — o contrário seria injogável.
