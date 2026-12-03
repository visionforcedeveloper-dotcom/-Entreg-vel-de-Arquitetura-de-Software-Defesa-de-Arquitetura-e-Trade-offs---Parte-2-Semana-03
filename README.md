# Estudo de Caso — Defesa de Arquitetura e Trade-offs (Parte 2)

**Disciplina:** Arquitetura de Software · Semana 03
**Entrega:** 100% teórica — documentação e modelagem, sem código de sistema

---

## Visão Geral do Estudo de Caso

Este repositório documenta as decisões arquiteturais para três sistemas fictícios com necessidades radicalmente diferentes. O objetivo não é encontrar "a melhor arquitetura" em abstrato — é entender o que cada sistema não pode errar e fazer a escolha que reduz o risco certo, mesmo que introduza outros.

A metodologia usada é a de **Architecture Decision Records (ADRs)**: para cada sistema, documentamos o contexto do problema, o estilo arquitetural escolhido, as alternativas que foram descartadas e — o mais importante — os trade-offs que a equipe assume ao fazer essa escolha. Uma decisão arquitetural sem o lado ruim não é uma decisão; é um wishlist.

| Sistema | Atributo Dominante (ISO 25010) | Estilo Arquitetural Escolhido | ADR |
|---|---|---|---|
| E-commerce | Confiabilidade — Disponibilidade | Microsserviços | [ADR-001](adr/adr-001-ecommerce.md) |
| App Bancário | Segurança | Monolito Modular | [ADR-002](adr/adr-002-banco.md) |
| Jogo Multiplayer | Desempenho — Eficiência Temporal | Servidor Autoritativo + Event-Driven (apoio) | [ADR-003](adr/adr-003-jogo.md) |

---

## Sumário de Navegação

- 📋 [Requisitos Não-Funcionais dos 3 sistemas](requisitos/requisitos-nao-funcionais.md) — RNFs detalhados com métricas, prioridades e atributos ISO 25010
- 🏗️ [ADR-001 — E-commerce: Microsserviços](adr/adr-001-ecommerce.md)
- 🏗️ [ADR-002 — App Bancário: Monolito Modular](adr/adr-002-banco.md)
- 🏗️ [ADR-003 — Jogo Multiplayer: Servidor Autoritativo](adr/adr-003-jogo.md)
- 📊 [Slides da Apresentação](apresentacao/slides.md) — diagrama C4, simulações de crise, analogias
- 💬 [Reflexão Crítica](#reflexão-crítica-parte-4) — por que ADR importa e como defender para a diretoria

---

## Reflexão Crítica (Parte 4)

### Por que o ADR é tão importante quanto o diagrama?

Um diagrama mostra como o sistema está estruturado. Um ADR explica por que ele está assim — e é exatamente esse "porquê" que desaparece com o tempo se não for escrito.

Seis meses depois de uma decisão arquitetural, ninguém lembra por que o sistema foi construído de determinada forma. O desenvolvedor novo olha para o monolito do banco e pensa: "isso aqui é legado, vamos migrar para microsserviços". Sem o ADR, ele não sabe que a escolha pelo monolito foi deliberada, que microsserviços foram considerados e rejeitados por risco de inconsistência transacional, e que a decisão levou duas semanas de discussão. Com o ADR, ele lê o contexto, entende os trade-offs e faz uma escolha informada — seja manter, seja revisitar com novos argumentos.

O ADR também funciona como prestação de contas técnica. Quando a decisão deu certo, está registrado o raciocínio. Quando deu errado, está registrado o que foi assumido que não se confirmou. Isso é aprendizado organizacional de verdade — não "a culpa foi de alguém", mas "assumimos que X e X não aconteceu, então precisamos reavaliar".

Além disso, um ADR força clareza no momento da decisão. É impossível escrever "contexto: qual o problema de negócio" sem de fato entender o problema de negócio. Times que documentam ADRs tendem a tomar decisões melhores não porque o documento em si seja mágico, mas porque o processo de escrever exige que o raciocínio seja explícito. Você não consegue escrever as consequências sem pensar honestamente no lado ruim — e pensar no lado ruim antes de implementar é exatamente o que separa engenharia de software de tentativa e erro.

Por fim, o ADR é uma ferramenta de comunicação entre pessoas com agendas diferentes. O arquiteto quer fazer a coisa certa tecnicamente. O gerente quer entregar no prazo. O CTO quer reduzir risco. Um bom ADR fala com todos eles ao mesmo tempo, porque conecta a decisão técnica ao impacto de negócio. Os três ADRs deste estudo fazem isso: o [ADR-001](adr/adr-001-ecommerce.md) conecta microsserviços à sobrevivência da Black Friday, o [ADR-002](adr/adr-002-banco.md) conecta o monolito à conformidade regulatória, e o [ADR-003](adr/adr-003-jogo.md) conecta o servidor autoritativo à experiência que define se o jogador vai ficar ou abandonar o jogo.

---

### Como defender uma escolha técnica para quem só se importa com dinheiro e prazo?

A resposta curta é: traduz o argumento técnico em risco de negócio. Ninguém do lado de negócio está errado em se importar com dinheiro e prazo — esses são os critérios que mantêm a empresa funcionando. O erro é achar que o argumento técnico e o argumento de negócio são incompatíveis. Eles são a mesma coisa, dita de formas diferentes.

Quando você diz "precisamos de Microsserviços para escalabilidade elástica", o gestor ouve "querem fazer algo complexo e caro". Quando você diz "sem isso, a Black Friday derruba o sistema e perdemos R$ 2 milhões em vendas num final de semana — mais o custo de reputação", ele ouve o problema real. A decisão técnica é a mesma; a linguagem mudou.

O [ADR-002 do banco](adr/adr-002-banco.md) é um bom exemplo disso. Tecnicamente, a escolha pelo Monolito Modular simplifica consistência transacional. Para a diretoria, a tradução é: "se fôssemos com microsserviços e houvesse uma janela de inconsistência em produção, teríamos uma transação errada, uma notícia ruim, multa do BACEN e clientes migrando para a concorrência. O custo de fazer certo agora é menor que o custo de corrigir um incidente de integridade de dados depois". Isso é uma defesa técnica — dita em dinheiro e risco.

Para o prazo, a lógica é parecida: a complexidade de uma arquitetura que não foi pensada para o problema cria retrabalho. Escalar um monolito que foi projetado para poucos usuários e agora tem milhões é mais caro e demorado do que ter pensado em escalabilidade desde o início. O argumento não é "fazer certo leva mais tempo agora" — é "fazer errado vai custar mais tempo depois, no pior momento possível". Black Friday não é quando você quer descobrir que a arquitetura não aguenta. Pico de lançamento de jogo não é quando você quer debugar latência.

A parte mais importante é ser honesto sobre os trade-offs. Se você vai defender Microsserviços para o e-commerce, precisa também explicar que a complexidade operacional vai exigir investimento em observabilidade e DevOps. Se você esconde o custo, perde credibilidade quando ele aparecer. Se você apresenta o custo junto com o benefício e o risco que está mitigando, a diretoria pode fazer uma escolha informada — e esse é o papel do arquiteto: dar informação de qualidade, não esconder complexidade.

---

### Lições Aprendidas

**1. O problema de negócio define a arquitetura — não o contrário.**
No e-commerce, o problema é sobreviver ao pico. No banco, o problema é nunca errar uma transação. No jogo, o problema é parecer responsivo em milissegundos. Três problemas completamente diferentes levaram a três arquiteturas completamente diferentes. Se você começa pela arquitetura ("vamos usar microsserviços") sem entender o problema, corre o risco de resolver o problema errado com excelência.

**2. Todo trade-off que você não menciona vai aparecer em produção.**
O [ADR-001](adr/adr-001-ecommerce.md) menciona que microsserviços criam complexidade de monitoramento. Isso não é fraqueza do documento — é honestidade que permite que o time se prepare. Um time que entra em microsserviços achando que é só "serviços separados" vai levar um susto quando precisar rastrear um bug em produção que atravessa 4 serviços. Um time que leu o ADR sabe que vai precisar de tracing distribuído antes de ir a produção.

**3. Documentar a decisão é parte do trabalho, não uma burocracia extra.**
É tentador pular o ADR e "documentar depois". O problema é que "depois" nunca chega, e quando chega, o contexto original já foi esquecido. Os três ADRs deste estudo representam o tipo de registro que um time novo deveria poder ler e entender as decisões fundamentais do sistema sem precisar entrevistar quem estava lá no começo. Isso tem valor econômico direto: reduz o tempo de onboarding, reduz o risco de decisões mal-informadas e reduz o custo de mudanças futuras.
