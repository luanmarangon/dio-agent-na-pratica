# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

### Configure

**Prompt usado:**
```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

**Resposta do DIO Agent:** Apresentação como mentor de tecnologia, explicação das 6 formas de ajuda (entender conceito, travar desafio, plano de estudos, carreira, portfólio, pesquisa), tabela comparativa, e pergunta inicial sobre momento dos estudos.

![Configure](Screenshot_1.png)

---

### Estudar

**Prompt usado:**
```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

**Resposta do DIO Agent (skill `explain-concept`):**
- **Definição:** Skill = "guia de receita" / manual de procedimento que o agente segue para tarefas específicas
- **Analogia:** Chef de cozinha (agente) + livros de receita (skills) vs. chutar ingredientes
- **Exemplo concreto:** Skill `explain-concept` com 7 passos (ponto de partida, definição, analogia, exemplo, enganos, verificação, conexão DIO)
- **Engano comum:** "Skill = prompt longo" → Na verdade é arquivo estruturado .md com quando/como executar
- **Verificação:** Pergunta se quer ver como criar skill própria ou como harness carrega skills

![Estudar 1](Screenshot_2.png)
![Estudar 2](Screenshot_3.png)
![Estudar 3](Screenshot_4.png)

---

### Praticar

**Prompt usado:**
```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

**Resposta do DIO Agent (skill `unblock-challenge`):**
- **Dica 1:** Adicionar `print` dentro do loop para observar valores de `soma` a cada iteração
- **Pergunta guiadora:** "A linha `soma = i` **acumula** ou **substitui** o valor anterior?"
- **Objetivo:** Estudante descobre sozinho que precisa de `soma += i` ou `soma = soma + i`

![Praticar 1](Screenshot_5.png)
![Praticar 2](Screenshot_6.png)
![Praticar 3](Screenshot_7.png)

---

### Planejar

**Prompt usado:**
```
Quero montar um plano de estudos.
Trilha: https://web.dio.me/track/formacao-inteligencia-artificial-na-pratica
Objetivo: concluir em 1 semana.
Meu nível: avançado.
Tempo: 2h/dia, seg-sex.
```

**Resposta do DIO Agent (skill `study-plan`):**

**Módulos reais da Formação (LP pública):**
1. Entendendo a IA Que Você Já Usa (3 atividades)
2. Prompt e Contexto: Pedindo Bem à IA (3 atividades)
3. Seu Primeiro Assistente e o Próximo Passo (3 atividades)
4. Projeto Final: DIO Agent na Prática

**Cronograma 5 dias (10h total):**

| Dia | Módulo / Atividade | Tempo |
|---|---|---|
| **Seg** | Módulo 1: Entendendo a IA Que Você Já Usa | 2h |
| **Ter** | Módulo 2: Prompt e Contexto | 2h |
| **Qua** | Módulo 3: Seu Primeiro Assistente | 2h |
| **Qui** | Projeto Final: DIO Agent na Prática | 2h |
| **Sex** | Revisão + Entrega no GitHub | 2h |

**Marcos de progresso:**
- M1 (Seg): Explica diferença chatbot/copiloto/agente
- M2 (Ter): Escreve prompts com contexto confiável
- M3 (Qua): Assistente pessoal funcionando + próximo passo carreira
- M4 (Sex): Repo público com 4 prints no README + link entregue

**Dica:** Use **Meta de Estudo** da DIO (2h/dia, seg-sex) para lembretes e acompanhamento visual.

![Planejar 1](Screenshot_8.png)
![Planejar 2](Screenshot_9.png)
![Planejar 3](Screenshot_10.png)
![Planejar 4](Screenshot_11.png)

---

### Como foi para você

Usei o **OpenCode** como harness com o DIO Agent (AGENTS.md + skills). A experiência foi fluida: o agente se apresentou corretamente, usou as skills `explain-concept`, `unblock-challenge` e `study-plan` seguindo os processos definidos (analogias, dicas graduais, base em módulos reais da DIO).

**Ajustes feitos:**
- Não usei Google Antigravity — usei OpenCode direto (já instalado)
- Modelo `marangon-dev` (texto) para conversa; criei config `marangon-vision` para análise de imagem (ainda testando)
- A skill `study-plan` exigiu buscar módulos reais na LP pública da DIO (web search) — funcionou bem

**Aprendizado:** Skills transformam o agente em mentor estruturado, não só chatbot. O processo de "não dar resposta pronta" no desafio de código fez eu pensar no bug (`soma = i` substitui em vez de acumular). Plano baseado em módulos reais dá confiança de que o cronograma é executável.

---

**Repositório:** [sua-cópia-do-template](https://github.com/seu-usuario/seu-repo)

*Entregue o link deste repositório na plataforma da DIO.*
