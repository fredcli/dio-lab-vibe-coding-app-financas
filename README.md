# 🧭 Prumo — Finanças Pessoais por Conversa (Vibe Coding)

> Desafio **"Criando um App de Organização de Finanças Pessoais com Vibe Coding"** — Digital Innovation One (DIO)
> Autor: **Fred Dallalana**

O **Prumo** é o conceito de um app de finanças pessoais em que **você não preenche formulários: você conversa**. Mande "gastei 42 no mercado", um áudio ou o print de um Pix, e o agente **Pru** registra, classifica e transforma isso em um plano de economia. O foco é quem tem **renda variável** (autônomos, professores com aulas avulsas, freelancers, MEIs) — o público que mais sofre com apps feitos para quem recebe salário fixo no dia 5.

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
| **Problema** | Quem tem renda variável não sabe quanto pode gastar no mês, e os apps tradicionais exigem digitação manual e assumem um salário fixo. Resultado: a pessoa desiste do controle em poucas semanas. |
| **Solução** | Um assistente de conversa que registra gastos e entradas por texto, áudio ou print, classifica tudo sozinho e calcula um **"salário próprio"** mensal a partir da média das entradas, guardando a sobra dos meses bons num **Colchão** para os meses fracos. |
| **Público** | Autônomos, MEIs, professores horistas, freelancers e iniciantes em organização financeira no Brasil. |
| **Diferencial** | Zero formulário + lógica pensada para renda irregular + linguagem brasileira do dia a dia (Pix, boleto, fatura, "vale"). |

### As 5 funcionalidades do MVP

1. **Registro por conversa** — texto livre, áudio ou print de comprovante Pix.
2. **Classificação automática** — categoria sugerida pela IA, confirmada com um toque.
3. **Salário Próprio + Colchão** — a IA calcula quanto você pode "se pagar" por mês e quanto guardar para os meses fracos.
4. **Metas com plano automático** — "quero juntar R$ 3.000 até julho" vira um valor semanal sugerido, ajustado conforme a renda real.
5. **Resumo semanal do Pru** — um relatório curto, em linguagem simples, com uma única dica prática por semana.

---

## 📝 Prompt final (PRD)

Este é o prompt final, depois da revisão feita com o Claude (ver etapa 1 abaixo). Foi colado inteiro no Lovable.

```txt
# Contexto
Quero criar o conceito de um aplicativo de Organização de Finanças Pessoais chamado "Prumo",
que funciona por meio de conversa com um agente de IA chamado "Pru".
O usuário não preenche formulários: ele escreve, fala ou envia o print de um comprovante,
e o app registra, classifica e organiza tudo.

# Problema
Pessoas com renda variável (autônomos, MEIs, professores horistas, freelancers) não sabem
quanto podem gastar no mês. Os apps atuais exigem muita digitação manual e partem do
princípio de que a pessoa recebe um salário fixo, então o orçamento "quebra" no primeiro
mês fraco e o usuário desiste.

# Público-Alvo
Brasileiros de 22 a 45 anos com renda irregular, iniciantes em controle financeiro,
que usam Pix e WhatsApp no dia a dia e não têm paciência para planilhas.

# Funcionalidades-Chave
1. Registro por conversa: texto livre ("gastei 42 no mercado"), áudio ou print de comprovante Pix.
2. Classificação automática das transações, com confirmação em um toque.
3. "Salário Próprio": o app calcula, pela média das entradas dos últimos meses, quanto o
   usuário pode se pagar por mês; a sobra dos meses bons vai para um "Colchão" que cobre os meses fracos.
4. Metas com plano automático: o usuário diz o objetivo e o prazo, e o Pru sugere um valor
   semanal, reajustado conforme a renda real de cada semana.
5. Resumo semanal: relatório curto, com gráfico simples por categoria e UMA dica prática.

# Agente Financeiro (Pru)
Consultor financeiro amigável, direto e sem julgamento. Fala português do Brasil informal,
usa frases curtas, explica termos financeiros quando aparecem e sempre termina com uma
ação concreta. Nunca recomenda investimentos específicos nem dá conselho de crédito arriscado.

# Restrições
- Linguagem acessível, sem jargão.
- Valores em reais (R$), datas no formato brasileiro.
- Interface mobile-first, com o chat como tela principal.
- Dados fictícios para a demonstração.

# Entregável da IA
1. Um plano de MVP com as 5 funcionalidades, os recursos necessários e um plano de validação inicial.
2. O fluxo conceitual de telas, simulando a interação por conversa.
3. Um protótipo navegável das telas principais: Onboarding, Chat, Resumo semanal, Metas e Colchão.
Use tom educativo e escreva tudo em português.
```

---

## 🤖 Processo e interações com a IA

O plano gratuito do Lovable permite **5 interações por dia**, então cada prompt foi planejado para ter um objetivo único. Os prompts usados estão em [`prompts.md`](prompts.md).

### Etapa 1 — Lapidando o PRD com o Claude

O desafio sugere o Copilot para revisar o PRD, mas permite outras ferramentas, então usei o **Claude**. Comecei pelo modelo de PRD do desafio, já com a ideia do Prumo, e pedi que ele o revisasse como um gerente de produto: apontar ambiguidades, sugerir um público mais específico e deixar o "entregável da IA" mensurável. Foi daí que saíram o recorte de **renda variável** e a ideia do **Salário Próprio + Colchão**.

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

### Etapa 2 — Plano de MVP e protótipo no Lovable (interação 1)

Colei o PRD final. O Lovable gerou o protótipo inicial com o chat como tela principal.

![Primeira geração no Lovable](assets/02-lovable-mvp.png)

### Etapa 3 — Agente Financeiro (interação 2)

![Persona do Pru](assets/03-lovable-agente-pru.png)

### Etapa 4 — Fluxo de telas (interação 3)

![Fluxo de telas](assets/04-lovable-fluxo-telas.png)

### Etapa 5 — Ajustes do protótipo (interações 4 e 5)

![Tela de Resumo semanal](assets/05-lovable-resumo-semanal.png)
![Tela de Metas e Colchão](assets/06-lovable-metas-colchao.png)

> 🔗 **Protótipo publicado no Lovable:** [COLE AQUI O LINK DO SEU PROJETO NO LOVABLE]

---

## 🧑‍💼 Agente Financeiro — Pru

| Aspecto | Definição |
|---|---|
| **Papel** | Consultor financeiro pessoal para quem tem renda variável |
| **Tom de voz** | Amigável, direto, sem julgamento; português do Brasil informal |
| **Estilo** | Frases curtas, explica qualquer termo técnico, termina sempre com uma ação concreta |
| **Faz** | Registra e classifica transações, calcula o Salário Próprio, sugere valores para metas, comemora pequenas vitórias |
| **Não faz** | Não indica investimentos específicos, não recomenda empréstimos, não dá bronca |

**Exemplo de conversa**

> **Usuário:** recebi 1.800 de uma aula extra hoje
> **Pru:** Boa! Registrei R$ 1.800 em **Entradas › Serviços**. Com isso, esse mês já passou do seu Salário Próprio (R$ 3.200). Quer mandar os R$ 600 que sobraram para o Colchão? 🛟
>
> **Usuário:** manda
> **Pru:** Feito. Seu Colchão agora cobre **1,4 mês** de gastos. A meta é chegar a 3. Bora!

---

## 🗺️ Fluxo de telas

```mermaid
flowchart TD
    A[Onboarding<br/>3 perguntas no chat] --> B[Chat com o Pru<br/>tela principal]
    B -->|texto, áudio ou print| C[Confirmação da transação<br/>categoria sugerida]
    C --> B
    B --> D[Resumo semanal<br/>gráfico + 1 dica]
    B --> E[Metas<br/>valor semanal sugerido]
    B --> F[Salário Próprio & Colchão]
    D --> B
    E --> B
    F --> B
```

| Tela | O que acontece |
|---|---|
| **Onboarding** | O Pru faz 3 perguntas: como você recebe, quanto entrou nos últimos 3 meses (aproximado) e qual é o seu primeiro objetivo. |
| **Chat** | Tela principal. Todo registro, dúvida ou pedido acontece aqui. |
| **Confirmação** | Cartão com valor, data e categoria sugerida; um toque confirma ou corrige. |
| **Resumo semanal** | Gastos por categoria, comparação com a semana anterior e uma única dica. |
| **Metas** | Lista de objetivos com barra de progresso e valor semanal sugerido. |
| **Salário Próprio & Colchão** | Quanto você pode se pagar no mês e quantos meses o Colchão cobre. |

---

## 🚀 Plano de MVP e validação

### Recursos necessários

- **IA de linguagem** para interpretar mensagens, classificar transações e gerar dicas.
- **Transcrição de áudio** e **leitura de imagem (OCR)** para comprovantes Pix.
- **Banco de dados** simples para transações, metas e histórico de entradas.
- **Front-end mobile-first** (PWA) com o chat como tela principal.

### Validação inicial (4 semanas, 20 usuários com renda variável)

| Hipótese | Métrica | Meta de sucesso |
|---|---|---|
| Registrar por conversa reduz a desistência | Usuários que registram algo em pelo menos 3 semanas de 4 | ≥ 60% |
| A classificação automática é confiável | Transações aceitas sem correção | ≥ 80% |
| O Salário Próprio faz sentido para o público | Usuários que ativam o Colchão | ≥ 50% |
| O tom do Pru agrada | Nota média do resumo semanal (1 a 5) | ≥ 4 |

---

## 🪞 Reflexão sobre o processo

> ✏️ *Rascunho: revisar depois de concluir as interações, trocando pelo que de fato aconteceu.*

**O que funcionou bem**
- Escrever o PRD antes de abrir o Lovable foi o que mais fez diferença: a primeira geração já veio muito próxima do que eu imaginava, porque o contexto, o público e as restrições estavam explícitos.
- Pedir ao Claude uma revisão "como gerente de produto" trouxe um recorte de público que eu não tinha pensado e deixou a proposta mais original.
- Usar duas IAs com papéis diferentes (o Claude para pensar o produto e o Lovable para gerar as telas) funcionou melhor do que pedir tudo a uma só.
- Planejar cada uma das 5 interações com um objetivo único evitou desperdiçar o limite diário.

**O que não funcionou como o esperado**
- Pedidos com várias mudanças ao mesmo tempo geraram alterações em telas que eu não queria mexer; funcionou melhor pedir uma coisa por vez.
- A IA às vezes inventa funcionalidades além do escopo do MVP, então foi preciso reforçar "apenas as 5 funcionalidades".

**O que aprendi sobre conversar com IAs**
- A IA é tão boa quanto o briefing: contexto + problema + público + restrições + entregável é uma estrutura que vou levar para outros projetos.
- Restrições ("não recomendar investimentos", "valores em R$", "mobile-first") são tão importantes quanto as funcionalidades.
- Vibe Coding não elimina o raciocínio de produto; ele desloca o esforço do código para a clareza da intenção.

---

<p align="center">Feito com ☕ e boas conversas com IA • Desafio DIO</p>
