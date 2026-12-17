# 🧾 Prompts usados no projeto Prumo

## Claude — revisão do PRD (antes do Lovable)

Colado inteiro numa conversa nova com o Claude:

```txt
Atue como um gerente de produto experiente. Vou colar abaixo o PRD de um app de finanças
pessoais que será usado como prompt em uma ferramenta de geração de apps com IA (Lovable).
Revise o texto e me devolva:
1. Ambiguidades ou pontos vagos que a IA pode interpretar errado;
2. Uma sugestão de público-alvo mais específico e um diferencial claro;
3. A versão final do PRD, reescrita, mantendo as seções Contexto, Problema, Público-Alvo,
   Funcionalidades-Chave, Agente Financeiro, Restrições e Entregável da IA.
Responda em português.

# Contexto
Quero criar um aplicativo de Organização de Finanças Pessoais chamado "Prumo", que funcione
por meio de conversas com o usuário, com um agente de IA chamado "Pru".
A ideia é facilitar o controle financeiro de forma simples e natural, sem formulários manuais
ou planilhas complexas.

# Problema
Muitas pessoas desistem de controlar seus gastos porque os apps atuais exigem muita entrada
manual e pouca personalização. Quem não tem salário fixo sofre ainda mais, porque o orçamento
não funciona nos meses em que entra menos dinheiro.

# Público-Alvo
Pessoas que querem começar a organizar suas finanças de forma prática, principalmente
iniciantes e quem trabalha por conta própria.

# Funcionalidades-Chave
1. Registrar gastos via chat em linguagem natural.
2. Classificar automaticamente as transações.
3. Definir e acompanhar metas financeiras.
4. Receber dicas de economia do agente Pru.
5. Visualizar relatórios simples e personalizados.

# Agente Financeiro
Um consultor amigável que ajuda o usuário a economizar.

# Restrições
Linguagem simples, em português, valores em reais.

# Entregável da IA
Gerar um plano de MVP com as principais telas, recursos necessários e um esboço de validação inicial.
Usar tom educativo e linguagem acessível, em português.
```

## Lovable — 5 interações planejadas

**Interação 1 — MVP funcional**
Colar o PRD final completo (está no README, na seção "Prompt final").

**Interação 2 — Agente Financeiro (Pru)**
```txt
Revise o comportamento do Pru no chat para seguir exatamente a seção "Agente Financeiro" do PRD:
respostas de no máximo 3 frases, confirmação de cada registro com opção de desfazer, pergunta
antes de salvar quando faltar o valor, aceitar mais de uma transação por mensagem e nunca
recomendar investimentos, bancos, empréstimos ou cartões. Na conta de demonstração, deixe no
histórico do chat 3 conversas de exemplo: registrar um gasto, registrar uma receita variável e
responder "quanto posso gastar hoje?".
```

**Interação 3 — Fluxo de telas**
```txt
Garanta que todas as 8 telas do PRD existam e estejam conectadas: Login/Cadastro → Onboarding
(chat) → Início, com uma barra de navegação inferior para Início, Chat, Transações, Metas e
Relatórios, e acesso ao Perfil pelo Início. Na sua resposta, descreva em texto o fluxo de
navegação entre as telas.
```

**Interação 4 — Salário Prumo e tela Início**
```txt
Ajuste apenas a tela Início e os cálculos: use os dados da conta de demonstração para mostrar o
card "Disponível hoje", o saldo da Caixa de Equilíbrio e o progresso da meta principal, seguindo
exatamente as fórmulas do PRD (Salário Prumo = 80% da média das receitas dos últimos 3 meses).
Quando o mês passar do Salário Prumo, mostre a sugestão do Pru para mover o excedente para a Caixa.
Não altere outras telas.
```

**Interação 5 — Relatórios + plano de validação**
```txt
Ajuste apenas a tela de Relatórios: gráfico de pizza de despesas por categoria no mês e gráfico
de barras de receitas × despesas dos últimos 6 meses, com filtro por mês e uma frase explicativa
simples ao lado de cada número. Depois, me entregue em texto um plano de validação do MVP para
2 semanas com 5 a 10 autônomos reais: hipóteses, métricas (ativação e retenção) e metas de sucesso.
```
