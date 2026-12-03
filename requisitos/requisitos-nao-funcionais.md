[← Voltar ao README](../README.md)

# Requisitos Não-Funcionais — Os Três Sistemas

Antes de qualquer decisão arquitetural, precisamos saber o que cada sistema realmente não pode abrir mão. É fácil falar "precisa ser rápido e seguro", mas isso não ajuda ninguém a tomar uma decisão. Por isso, aqui a gente detalha os RNFs com métricas reais, classificação de prioridade e o porquê de cada um.

---

## 1. E-commerce

**Atributo de qualidade dominante (ISO/IEC 25010): Confiabilidade — Disponibilidade**

A escolha por Disponibilidade como atributo principal não é arbitrária. Um e-commerce que cai durante a Black Friday não só perde venda naquele momento — perde o cliente para sempre. Desempenho é importante, mas o sistema consegue tolerar um checkout 20% mais lento se precisar; o que ele não tolera é uma página de erro 503 quando 10x do tráfego normal chega ao mesmo tempo. Segurança é fundamental, mas já está coberta por RNFs específicos. O que define a sobrevivência do negócio numa Black Friday é a plataforma estar de pé e aceitando pedidos.

| ID | RNF | Atributo ISO/IEC 25010 | Métrica e valor-alvo | Prioridade | Justificativa |
|----|-----|------------------------|----------------------|------------|---------------|
| EC-01 | O sistema deve aguentar picos de tráfego de até 10x o volume médio sem degradação crítica | Confiabilidade — Disponibilidade | Taxa de disponibilidade ≥ 99,9% durante janelas de pico (Black Friday); RTO ≤ 15 min | **Crítica** | Na Black Friday, o tráfego sobe do zero ao máximo em horas. Um sistema que cai nesse momento compromete milhões em receita e a reputação da marca. |
| EC-02 | O serviço de checkout deve conseguir escalar horizontalmente de forma automática em resposta ao aumento de requisições | Confiabilidade — Tolerância a falhas | Tempo de autoscaling ativo ≤ 5 minutos após detecção de pico; ≥ 500 requisições/segundo sustentadas | **Crítica** | O checkout é o ponto mais crítico: se ele engasgar, ninguém compra. Escalar manualmente é inviável num pico súbito. |
| EC-03 | O tempo de resposta do catálogo de produtos deve ser baixo mesmo com alto volume de acessos simultâneos | Desempenho — Comportamento temporal | p99 de latência do catálogo ≤ 500 ms; p95 ≤ 300 ms | **Alta** | Usuário que espera mais de 1 segundo para ver um produto abandona a página. CDN e cache ajudam, mas o sistema precisa entregar isso como requisito. |
| EC-04 | O sistema deve ter RPO baixo para evitar perda de pedidos confirmados em caso de falha | Confiabilidade — Recuperabilidade | RPO ≤ 15 minutos para o banco de pedidos | **Alta** | Perder um pedido já confirmado é um desastre operacional e jurídico. O cliente pagou; o sistema precisa garantir que o registro sobreviveu. |
| EC-05 | As transações de pagamento devem seguir padrões mínimos de segurança (PCI-DSS) | Segurança — Integridade | 100% das transações processadas via gateway certificado PCI-DSS; zero armazenamento de dados de cartão no sistema próprio | **Alta** | Vazamento de dados de cartão gera multa, processo e fim da operação. Mesmo que não seja o atributo dominante, segurança de pagamento não é negociável. |
| EC-06 | O sistema deve suportar rollback de deploy sem downtime | Manutenibilidade — Modificabilidade | Rollback de qualquer serviço em ≤ 10 minutos sem interrupção do fluxo de pedidos | **Média** | Bugs chegam a produção. A capacidade de voltar atrás rápido reduz o impacto de um release problemático, especialmente no período de pico. |

---

## 2. App Bancário

**Atributo de qualidade dominante (ISO/IEC 25010): Segurança**

No banco, a discussão nem começa em desempenho ou escalabilidade. Um sistema bancário que tem uma falha de consistência — alguém paga e o dinheiro some, ou o saldo aparece dobrado — destrói a confiança do cliente instantaneamente e gera responsabilidade legal. E um sistema bancário com brecha de segurança pode resultar em fraude em escala. Disponibilidade é importante, mas o banco prefere estar indisponível por 2 horas a processar uma transação incorreta. Essa é a hierarquia que guia tudo aqui.

| ID | RNF | Atributo ISO/IEC 25010 | Métrica e valor-alvo | Prioridade | Justificativa |
|----|-----|------------------------|----------------------|------------|---------------|
| BK-01 | Toda transação financeira (débito, crédito, transferência) deve ser processada de forma atômica e consistente, sem possibilidade de saldo negativo não autorizado | Segurança — Integridade / Confiabilidade — Consistência | 100% das transações com propriedades ACID; RPO = 0 para o núcleo transacional (nenhuma transação confirmada pode ser perdida) | **Crítica** | Saldo errado é fraude na visão do cliente e do regulador. Uma transação que débita sem creditar destrói a confiança e gera obrigação legal de restituição. |
| BK-02 | O sistema deve resistir a tentativas de acesso não autorizado, incluindo ataques de força bruta e credential stuffing | Segurança — Confidencialidade / Autenticidade | ≤ 5 tentativas de autenticação com senha antes de bloqueio temporário; MFA obrigatório para transações acima de R$ 500; zero tolerância a sessões sequestradas | **Crítica** | Ataques de credential stuffing usam listas de senhas vazadas de outros serviços. Sem limitação de tentativas e MFA, uma senha reutilizada abre a conta do cliente. |
| BK-03 | Toda ação do usuário sobre sua conta deve gerar um registro de auditoria imutável | Segurança — Responsabilização (Accountability) | 100% das operações de conta registradas em log imutável; logs retidos por no mínimo 5 anos conforme regulação do BACEN | **Alta** | O BACEN exige rastreabilidade completa das operações. Sem isso, o banco não consegue defender contestações de fraude nem atender a auditorias regulatórias. |
| BK-04 | O sistema deve continuar processando transações essenciais mesmo sob ataque DDoS | Confiabilidade — Disponibilidade | Disponibilidade do núcleo transacional ≥ 99,95% ao mês; degradação graciosa: consulta de saldo disponível mesmo se transferências estiverem temporariamente suspensas | **Alta** | Um DDoS pode deixar o app inacessível, mas o banco não pode deixar de processar débitos automáticos de contas correntes ou pagamentos de salários em curso. |
| BK-05 | A autenticação deve ser concluída em tempo aceitável mesmo com múltiplas camadas de verificação | Desempenho — Comportamento temporal | p99 de autenticação completa (incluindo MFA) ≤ 1,5 segundos | **Média** | Segurança exige múltiplas camadas, mas o usuário não pode esperar 10 segundos para entrar no app. O desafio é implementar MFA eficiente — OTP por push é mais rápido que SMS. |
| BK-06 | O sistema deve garantir conformidade com a LGPD no armazenamento e acesso a dados pessoais | Segurança — Confidencialidade | Zero acesso não autorizado a dados pessoais; direito de portabilidade e exclusão implementados com resposta em ≤ 15 dias úteis | **Alta** | A LGPD impõe multas de até 2% do faturamento. Mais do que isso, vazamento de dados bancários afeta diretamente a vida financeira dos clientes. |

---

## 3. Jogo Multiplayer

**Atributo de qualidade dominante (ISO/IEC 25010): Desempenho — Eficiência Temporal**

Em jogos online em tempo real, latência não é um detalhe técnico — é o próprio produto. Um jogo que responde com 300 ms de atraso parece "quebrado" para o jogador, mesmo que tecnicamente funcione. Consistência forte (tipo ACID) é deliberadamente sacrificada aqui: o cliente prevê o movimento localmente e o servidor reconcilia depois. Isso é aceito porque o contrário — esperar confirmação do servidor antes de exibir o movimento — seria injogável. Segurança (anti-cheat) e escalabilidade existem, mas subordinados à latência.

| ID | RNF | Atributo ISO/IEC 25010 | Métrica e valor-alvo | Prioridade | Justificativa |
|----|-----|------------------------|----------------------|------------|---------------|
| JG-01 | O servidor de jogo deve processar e distribuir o estado do mundo em frequência suficiente para uma experiência fluida | Desempenho — Eficiência Temporal | Tick rate do servidor ≥ 20 Hz (atualização de estado a cada ≤ 50 ms) | **Crítica** | Tick rate abaixo de 20 Hz faz o jogo parecer "em câmera lenta" ou com movimentos travados. É o mínimo para que a predição do cliente funcione de forma coerente. |
| JG-02 | O tempo de ida e volta de uma ação do jogador ao servidor e de volta ao cliente deve ser baixo | Desempenho — Eficiência Temporal | p99 de round-trip ≤ 100 ms em condição nominal; p99 ≤ 250 ms durante pico de lançamento | **Crítica** | Acima de 100 ms, o jogador começa a perceber o atraso nas ações. Acima de 250 ms em pico, o jogo se torna frustrante mas ainda tolerável temporariamente no lançamento. |
| JG-03 | O sistema deve conseguir alocar capacidade para sessões de jogo adicionais quando o número de jogadores simultâneos cresce | Confiabilidade — Escalabilidade | Suporte a 10x o número de sessões simultâneas em ≤ 10 minutos após detecção de pico; RPO das sessões ativas = 0 (sessão em andamento não pode ser perdida sem notificação) | **Alta** | No dia do lançamento, o tráfego sobe de zero para o máximo em horas. O sistema precisa criar novos shards de partida dinamicamente sem derrubar sessões em andamento. |
| JG-04 | O sistema deve permitir que jogadores se reconectem a uma partida em andamento após desconexão | Confiabilidade — Recuperabilidade | Reconexão com estado da partida restaurado em ≤ 3 segundos; estado sincronizado com ≤ 500 ms de divergência no momento da reconexão | **Alta** | Perder a partida por uma queda de internet momentânea é uma das principais causas de abandono de jogos online. A reconexão rápida é diferencial de retenção. |
| JG-05 | O servidor deve ser a autoridade do estado do jogo para detectar e rejeitar ações inválidas (anti-cheat básico) | Segurança — Integridade | 100% das ações de jogador validadas pelo servidor antes de aplicadas ao estado oficial; velocidade/posição impossível rejeitada em ≤ 1 tick | **Média** | Sem autoridade do servidor, qualquer cliente pode enviar posições impossíveis (speedhack, teleporte). Isso destrói a experiência dos jogadores honestos e a reputação do jogo. |
| JG-06 | A comunicação entre cliente e servidor deve usar protocolo otimizado para tempo real | Desempenho — Utilização de Recursos | UDP com lógica de recuperação própria (ou WebRTC); overhead de protocolo ≤ 5% do payload útil | **Alta** | TCP garante entrega mas reordena pacotes e aguarda retransmissão — isso adiciona latência variável inaceitável para jogos. UDP com controle de estado próprio entrega o pacote mais recente sem bloquear por pacotes perdidos. |
