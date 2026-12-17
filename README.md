# 🧭 Prumo — Finanças Pessoais por Conversa (Vibe Coding)

> Desafio **"Criando um App de Organização de Finanças Pessoais com Vibe Coding"** — Digital Innovation One (DIO)
> Autor: **Fred Dallalana**

O **Prumo** é o conceito de um app de finanças pessoais em que **você não preenche formulários: você conversa**. Mande "gastei 45 no mercado" ou "recebi 300 de uma corrida" para o agente **Pru**, e ele registra, classifica e responde a única pergunta que importa no dia a dia: **"Quanto posso gastar hoje?"**

O foco é quem tem **renda variável** (autônomos e MEIs, como motoristas de aplicativo, freelancers, manicures e personal trainers). É o público que mais sofre com apps feitos para quem recebe salário fixo no dia 5.

Este projeto foi desenvolvido **sem escrever código**, usando o jeito *Vibe* de programar: um PRD bem escrito, lapidado com o **Claude** (Anthropic) e executado no **Lovable**.

---

## 📑 Sumário

1. [Resumo do conceito](#-resumo-do-conceito)
2. [Prompt final (PRD)](#-prompt-final-prd)
3. [Processo e interações com a IA](#-processo-e-interações-com-a-ia)
4. [Agente Financeiro — Pru](#-agente-financeiro--pru)
5. [Fluxo de telas](#-fluxo-de-telas)
6. [Plano de MVP e validação](#-plano-de-mvp-e-validação)
7. [Reflexão sobre o processo](#-reflexão-sobre-o-processo)

---

## 💡 Resumo do conceito

| | |
|---|---|
| **Problema** | Os apps de finanças exigem muita digitação e usam orçamento mensal fixo. Para quem tem renda variável, esse modelo quebra: nos meses bons a pessoa gasta demais, nos fracos o orçamento estoura, e ela abandona o controle. |
| **Solução** | Registro de entradas e saídas por conversa, como no WhatsApp, e um **Salário Prumo**: um "salário" pessoal estável calculado a partir da renda média. O que sobra nos meses bons vai para a **Caixa de Equilíbrio**, que cobre os meses fracos. |
| **Público** | Autônomos e MEIs de 22 a 40 anos, com renda irregular (geralmente via Pix), iniciantes em organização financeira e que usam principalmente o celular. |
| **Diferencial** | Transforma renda irregular em salário fixo. A tela inicial mostra um número só: **Disponível hoje**. |

### Funcionalidades do MVP

1. **Onboarding conversacional** — no máximo 4 perguntas no chat para configurar o Salário Prumo.
2. **Registro por chat** — receitas e despesas em linguagem natural ("50 conto de gasolina ontem"), com confirmação e opção de desfazer.
3. **Classificação automática** — categorias pré-definidas; o app aprende com as correções do usuário.
4. **Salário Prumo e Caixa de Equilíbrio** — Salário Prumo = 80% da média das receitas dos últimos 3 meses; o Pru sugere guardar ou retirar da Caixa conforme o mês.
5. **Metas** — valor-alvo e prazo, com barra de progresso e quanto falta por mês.
6. **Dicas do Pru** — no máximo uma por dia, baseadas só nos dados do usuário, e um resumo semanal toda segunda-feira.
7. **Relatórios simples** — despesas por categoria e receitas × despesas dos últimos 6 meses.

---

## 📝 Prompt final (PRD)

Esta é a versão final do PRD, reescrita pelo Claude depois da revisão (ver [Etapa 1](#etapa-1--lapidando-o-prd-com-o-claude)). Foi colada inteira no Lovable.

<details>
<summary><b>📄 Ver o PRD final completo</b></summary>

```markdown
# Contexto
Crie um aplicativo web responsivo (mobile-first) de organização de finanças pessoais chamado **Prumo**. A interação principal acontece por conversa com um agente de IA chamado **Pru**: o usuário registra entradas e saídas de dinheiro escrevendo em linguagem natural, como faria no WhatsApp. Telas complementares servem para consultar, corrigir e acompanhar os dados — mas registrar nunca deve exigir preencher formulário.

# Problema
Muita gente desiste de controlar as finanças porque os apps exigem muita digitação e usam orçamento mensal fixo. Para quem tem renda variável, esse modelo quebra: nos meses bons a pessoa gasta demais, nos meses fracos o orçamento estoura e ela abandona o controle.

# Público-Alvo
Trabalhadores autônomos e MEIs com renda variável, de 22 a 40 anos, iniciantes em organização financeira (ex.: motoristas de aplicativo, freelancers, manicures, personal trainers, pequenos vendedores). Recebem em valores e datas irregulares, geralmente via Pix, e usam principalmente o celular.

**Diferencial — Salário Prumo:** o app transforma renda irregular em um "salário" pessoal estável. Excedentes de meses bons vão para uma reserva chamada **Caixa de Equilíbrio**, que cobre os meses fracos. A tela inicial responde uma pergunta: **"Quanto posso gastar hoje?"**

# Funcionalidades Chave

## 1. Onboarding conversacional
O Pru faz no máximo 4 perguntas pelo chat: nome, quanto a pessoa costuma ganhar por mês (aproximado), gastos fixos mensais (aluguel, contas, etc.) e uma primeira meta (opcional). Esses dados inicializam o Salário Prumo.

## 2. Registro por chat (receitas e despesas)
- Interpretar mensagens como "gastei 45 no mercado", "recebi 300 de uma corrida", "50 conto de gasolina ontem", "paguei luz 180,50".
- Extrair: tipo (receita/despesa), valor, categoria, descrição e data (padrão: hoje; entender "ontem", "sexta").
- Aceitar mais de uma transação na mesma mensagem.
- Sempre confirmar com um resumo curto (ex.: "Anotado: R$ 45,00 em Mercado, hoje ✅") com opção de desfazer.
- Se faltar o valor ou a mensagem for ambígua, perguntar antes de salvar. Nunca inventar valores.
- Permitir corrigir ou apagar pelo chat ("na verdade foram 55") e pela tela de transações.

## 3. Classificação automática
- Categorias de despesa: Moradia, Contas da casa, Mercado, Alimentação fora, Transporte, Saúde, Educação, Lazer, Assinaturas, Compras, Custos do trabalho, Outros.
- Categorias de receita: Trabalho/Serviços, Vendas, Outros.
- O usuário pode trocar a categoria de qualquer transação; o app passa a usar a correção em descrições parecidas daquele usuário.

## 4. Salário Prumo e Caixa de Equilíbrio
- **Salário Prumo** = 80% da média das receitas dos últimos 3 meses. Enquanto não houver 3 meses de histórico, usar a renda informada no onboarding × 0,8.
- Quando a receita do mês passar do Salário Prumo, o Pru sugere mover o excedente para a Caixa de Equilíbrio (o usuário confirma).
- Quando a receita do mês ficar abaixo, o Pru sugere quanto retirar da Caixa para completar.
- **Disponível hoje** = (Salário Prumo − gastos fixos − despesas variáveis já feitas no mês) ÷ dias restantes do mês. Se negativo, mostrar R$ 0,00 e um aviso amigável.

## 5. Metas
- Cada meta tem nome, valor-alvo e prazo opcional (ex.: "Reserva de emergência — R$ 3.000 até dezembro").
- O usuário cria e aporta pelo chat ("guarda 100 pra viagem") ou pela tela de metas.
- Mostrar barra de progresso e quanto falta por mês para cumprir o prazo.

## 6. Dicas do Pru
- Baseadas apenas nos dados do próprio usuário (ex.: "Seus gastos com Alimentação fora já estão 30% acima do mês passado").
- No máximo 1 dica não solicitada por dia, exibida no chat.
- Resumo semanal automático no chat (toda segunda-feira): quanto entrou, quanto saiu, maior categoria, situação da Caixa.

## 7. Relatórios simples
- Gráfico de pizza: despesas por categoria no mês.
- Gráfico de barras: receitas × despesas dos últimos 6 meses.
- Filtro por mês. Cada número com uma frase explicativa simples ao lado.

## Telas do MVP
1. **Login/Cadastro** (e-mail e senha).
2. **Onboarding** (chat).
3. **Início**: card grande "Disponível hoje", saldo da Caixa de Equilíbrio, progresso da meta principal e atalho para o chat.
4. **Chat com o Pru** (tela principal de uso).
5. **Transações**: lista por data, com busca, edição e exclusão.
6. **Metas**.
7. **Relatórios**.
8. **Perfil**: dados do onboarding, gastos fixos, exportar dados (CSV) e excluir conta.

# Agente Financeiro (Pru)
- **Personalidade:** amigável, encorajador e direto, como um amigo que entende de dinheiro. Nunca julga nem dá bronca.
- **Linguagem:** português do Brasil, frases curtas, sem jargão financeiro. Quando precisar de um termo técnico, explica em uma frase.
- **Respostas:** no máximo 3 frases, salvo quando o usuário pedir mais detalhes.
- **Limites:** não recomenda investimentos, ações, fundos, bancos, empréstimos ou cartões específicos. Se perguntado, explica conceitos de forma educativa e sugere procurar um profissional certificado. Não promete resultados.
- **Foco:** se o assunto sair de finanças pessoais, responde com gentileza e traz a conversa de volta.
- **Contexto:** responde com base nos dados reais do usuário (transações, metas, Caixa).

# Restrições
- Interface e textos 100% em português do Brasil.
- Valores em reais no formato R$ 1.234,56; datas em dd/mm/aaaa.
- Mobile-first; deve funcionar bem em telas a partir de 360px.
- Autenticação e banco de dados com Supabase; cada usuário acessa somente os próprios dados (Row Level Security).
- Usar a integração de IA disponível na plataforma para o Pru; nenhuma chave de API exposta no front-end.
- Privacidade (LGPD): permitir exportar e excluir todos os dados da conta.
- **Fora do escopo do MVP:** integração com bancos/Open Finance, leitura de comprovantes por foto, notificações push, investimentos, múltiplas moedas, contas compartilhadas e separação contábil PF/PJ.

# Entregável da IA
Construir o **MVP funcional** do Prumo com todas as telas e funcionalidades acima, com dados persistidos e o Pru operando de verdade no chat.

Além disso:
- Popular uma conta de demonstração com 3 meses de transações fictícias de um autônomo com renda variável, para testar o Salário Prumo e os relatórios.
- Registrar em uma tabela de eventos: cadastro concluído, onboarding concluído, transação registrada (via chat ou tela), meta criada e sessão iniciada — para medir ativação (1º registro em até 24h) e retenção (registros na 2ª semana).
- Visual limpo, acolhedor e confiável: cores calmas, botões grandes, ícones simples, tom educativo em toda a interface.
```

</details>

---

## 🤖 Processo e interações com a IA

Usei duas IAs com papéis diferentes: o **Claude** para pensar o produto e revisar o PRD, e o **Lovable** para transformar o PRD em telas. Como o plano gratuito do Lovable tem poucos créditos por dia, os prompts foram planejados para ter um objetivo único cada. Todos estão em [`prompts.md`](prompts.md).

### Etapa 1 — Lapidando o PRD com o Claude

O desafio sugere o Copilot para revisar o PRD, mas permite outras ferramentas, então usei o **Claude**. Comecei pelo modelo de PRD do desafio, já com a ideia do Prumo, e pedi que ele o revisasse como um gerente de produto: apontar ambiguidades, sugerir um público mais específico e um diferencial, e reescrever o PRD.

O que a revisão apontou de mais importante:

- **O entregável pedia um plano, mas o Lovable constrói apps.** Pedir "um plano de MVP" poderia gerar só uma página de texto. O PRD final pede o MVP funcionando.
- **O problema não aparecia nas funcionalidades.** O rascunho citava a renda variável, mas nenhuma funcionalidade resolvia isso. Daí nasceram o **Salário Prumo** e a **Caixa de Equilíbrio**.
- **As receitas ficavam de fora.** Só falava em "registrar gastos", o que impede calcular saldo.
- **Faltavam limites para o agente e para o escopo.** Sem eles, a IA poderia recomendar investimentos ou tentar integrar bancos.

<details>
<summary><b>📋 Prompt de revisão usado no Claude (com o PRD inicial)</b></summary>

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

</details>

![Prompt de revisão do PRD enviado ao Claude](assets/01-claude-revisao-prd.png)

<details>
<summary><b>🖼️ Resposta completa do Claude (5 prints)</b></summary>

![Resposta do Claude, parte 1](assets/01-claude-revisao-prd-resposta01.png)
![Resposta do Claude, parte 2](assets/01-claude-revisao-prd-resposta02.png)
![Resposta do Claude, parte 3](assets/01-claude-revisao-prd-resposta03.png)
![Resposta do Claude, parte 4](assets/01-claude-revisao-prd-resposta04.png)
![Resposta do Claude, parte 5](assets/01-claude-revisao-prd-resposta05.png)

</details>

### Etapa 2 — Primeira geração no Lovable

Colei o PRD final completo e o Lovable gerou o app inteiro. A página inicial já veio com a proposta certa: a pergunta **"Quanto posso gastar hoje?"**, o card **Disponível hoje** e as três ideias centrais (anotar conversando, Salário Prumo e Caixa de Equilíbrio), além dos botões de criar conta e ver a conta de demonstração.

![Página inicial do Prumo gerada pelo Lovable](assets/02-lovable-mvp.png)

### Etapa 3 — Onboarding conversacional com o Pru

O onboarding acontece no próprio chat, como pedido no PRD: o Pru pergunta o nome, a renda mensal aproximada, os gastos fixos e a primeira meta, sempre oferecendo a opção de pular a meta. As perguntas são curtas e no tom amigável definido para o agente.

![Onboarding com o Pru no chat](assets/03-lovable-agente-pru.png)

### Etapa 4 — Tela Início e navegação

Depois do onboarding, o app leva para a tela **Início**, com a barra de navegação inferior ligando Início, Transações, Chat, Metas e Relatórios. O cálculo seguiu as fórmulas do PRD: com renda informada de R$ 3.000, o **Salário Prumo** é R$ 2.400,00 (80%), e com R$ 1.500 de gastos fixos e 15 dias restantes no mês, o **Disponível hoje** fica em R$ 60,00, ou seja, (2.400 − 1.500) ÷ 15. A meta "Comprar um carro" aparece com a barra de progresso.

![Tela Início com Disponível hoje, Salário Prumo, Caixa de Equilíbrio e meta](assets/04-lovable-fluxo-telas.png)

### Etapa 5 — Perfil e Relatórios

O **Perfil** permite corrigir renda e gastos fixos, recalcula o Salário Prumo na hora e traz a exportação dos dados em CSV, atendendo ao requisito de LGPD do PRD. A tela de **Relatórios** tem filtro por mês, os cards Entrou, Saiu e Sobrou, cada um com uma frase explicativa, e as áreas dos gráficos por categoria e dos últimos 6 meses.

![Tela de Perfil](assets/05-lovable-inicio-salario-prumo.png)
![Tela de Relatórios](assets/06-lovable-relatorios.png)

> 🔗 **Protótipo publicado no Lovable:** https://screenshot-to-interface-4164.lovable.app

---

## 🧑‍💼 Agente Financeiro — Pru

| Aspecto | Definição |
|---|---|
| **Papel** | Consultor financeiro pessoal para quem tem renda variável, "como um amigo que entende de dinheiro" |
| **Tom de voz** | Amigável, encorajador e direto; nunca julga nem dá bronca |
| **Estilo** | Português do Brasil, frases curtas, no máximo 3 por resposta, sem jargão (e, quando usa um termo técnico, explica) |
| **Faz** | Registra e classifica transações, confirma cada registro, pergunta quando falta informação, sugere movimentações na Caixa, dá dicas com base nos dados do usuário |
| **Não faz** | Não inventa valores, não recomenda investimentos, bancos, empréstimos ou cartões, não promete resultados |

**Exemplo de conversa**

> **Usuário:** recebi 300 de uma corrida e gastei 50 conto de gasolina
> **Pru:** Anotado: **+R$ 300,00** em Trabalho/Serviços e **−R$ 50,00** em Transporte, hoje ✅ Quer desfazer algum?
>
> **Usuário:** quanto posso gastar hoje?
> **Pru:** Hoje você tem **R$ 74,00** disponíveis. Esse mês já passou do seu Salário Prumo, então dá para mandar R$ 220,00 para a Caixa de Equilíbrio. Quer que eu guarde? 🛟

---

## 🔀 Fluxo de telas

```mermaid
flowchart TD
    L[Login / Cadastro] --> O[Onboarding no chat<br/>até 4 perguntas]
    O --> I[Início<br/>Disponível hoje + Caixa + meta]
    I <--> C[Chat com o Pru<br/>tela principal de uso]
    C -->|registro, correção, aporte| C
    I --> T[Transações<br/>busca, edição, exclusão]
    I --> M[Metas]
    I --> R[Relatórios]
    I --> P[Perfil<br/>gastos fixos, exportar CSV, excluir conta]
```

| Tela | O que acontece |
|---|---|
| **Login/Cadastro** | Acesso com e-mail e senha. |
| **Onboarding** | O Pru pergunta nome, renda média, gastos fixos e uma primeira meta, e calcula o Salário Prumo inicial. |
| **Início** | Card grande com o **Disponível hoje**, saldo da Caixa de Equilíbrio, progresso da meta principal e atalho para o chat. |
| **Chat com o Pru** | Onde tudo acontece: registrar, corrigir, aportar em metas, perguntar. |
| **Transações** | Lista por data para consultar e corrigir. |
| **Metas** | Objetivos com barra de progresso e quanto falta por mês. |
| **Relatórios** | Despesas por categoria e receitas × despesas dos últimos 6 meses, cada número com uma frase explicativa. |
| **Perfil** | Dados do onboarding, gastos fixos, exportação dos dados e exclusão da conta (LGPD). |

---

## 🚀 Plano de MVP e validação

### Recursos necessários

- **IA de linguagem** para interpretar mensagens, classificar transações e gerar dicas (integração de IA do próprio Lovable, sem chave exposta no front-end).
- **Supabase** para autenticação e banco de dados, com cada usuário vendo só os próprios dados.
- **Front-end web mobile-first**, funcionando bem a partir de 360px de largura.
- **Tabela de eventos** para medir uso: cadastro, onboarding, transações registradas, metas criadas e sessões.

### Validação inicial (2 semanas, 5 a 10 autônomos reais)

| Hipótese | Métrica | Meta de sucesso |
|---|---|---|
| Registrar por conversa é fácil o bastante para começar | **Ativação:** usuários que fazem o 1º registro em até 24h | ≥ 70% |
| O hábito se mantém | **Retenção:** usuários que registram algo na 2ª semana | ≥ 50% |
| A classificação automática é confiável | Transações aceitas sem troca de categoria | ≥ 80% |
| O Salário Prumo faz sentido para o público | Usuários que movem dinheiro para a Caixa de Equilíbrio | ≥ 40% |

Ao fim das 2 semanas, uma conversa curta com cada participante para entender se o **Disponível hoje** mudou alguma decisão de gasto.

---

## 🪞 Reflexão sobre o processo

**O que funcionou bem**
- Pedir uma revisão "como gerente de produto" antes de abrir o Lovable foi o passo mais valioso. O Claude mostrou que meu PRD citava o problema da renda variável, mas nenhuma funcionalidade resolvia isso. Foi daí que nasceu o Salário Prumo, que virou o diferencial do app.
- A revisão também pegou um erro que eu não tinha visto: eu pedia "um plano", mas o Lovable constrói apps. Trocar o entregável para "MVP funcional" fez a primeira geração já vir como um app de verdade, com login, onboarding e navegação.
- Escrever as fórmulas no PRD valeu a pena: o Lovable calculou o Salário Prumo (80% da renda) e o Disponível hoje exatamente como especificado. Quando a regra está escrita, a IA não precisa adivinhar.
- Os nomes e o tom definidos no PRD (Pru, Salário Prumo, Caixa de Equilíbrio, frases curtas e amigáveis) apareceram em todas as telas.
- Usar duas IAs com papéis diferentes (uma para pensar o produto, outra para gerar as telas) funcionou melhor do que pedir tudo a uma só.

**O que não funcionou como o esperado**
- Os créditos gratuitos do Lovable acabaram duas vezes no meio do processo, e tive de esperar a renovação para continuar. Na prática, um projeto com PRD grande não cabe em um dia no plano gratuito: cada interação precisa valer a pena.
- Minha conta começou sem nenhuma transação, então os relatórios ficaram vazios nos prints. A conta de demonstração com 3 meses de dados, pedida no PRD, é o que deixa os gráficos visíveis.
- Achei um detalhe de lógica: com R$ 0,00 de entrada e de saída, o card "Sobrou" diz "Entrou mais do que saiu. Bom sinal!". A IA gera rápido, mas o resultado precisa ser testado com casos reais, inclusive os de borda.
- O "fluxo de telas" saiu como navegação dentro do próprio app, não como um diagrama. O diagrama deste README eu montei à parte, em Mermaid.

**O que aprendi sobre conversar com IAs**
- A IA é tão boa quanto o briefing: contexto, problema, público, restrições e entregável é uma estrutura que vou levar para outros projetos.
- O que fica vago, a IA preenche com escolhas genéricas. Fórmulas, categorias, limites e o que está **fora do escopo** precisam estar escritos.
- Vibe Coding não elimina o raciocínio de produto nem o teste; ele desloca o esforço do código para a clareza da intenção e para a revisão do que a IA entregou.

---

<p align="center">Feito com ☕ e boas conversas com IA • Desafio DIO</p>
