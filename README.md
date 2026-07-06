# 🧩 Modos de Operação do Copiloto

![dio/me](https://img.shields.io/badge/dio-me-ff2d55)
![IA](https://img.shields.io/badge/IA-Assistente%20Inteligente-blue)
![Prompt](https://img.shields.io/badge/Prompt-engineering-yellow)

O Copiloto oferece diferentes **modos de operação**, cada um projetado para um tipo específico de interação durante o desenvolvimento.

Dependendo do objetivo, você pode escolher entre **tirar dúvidas**, **editar código**, **planejar mudanças**, **delegar implementações completas** ou **estudar um assunto com profundidade**.

Cada modo possui responsabilidades bem definidas, permitindo alternar entre análise, planejamento, implementação e aprendizado sem perder contexto.

---

# ❓ Ask — Análise e Esclarecimento

O modo **Ask** é destinado à análise e ao esclarecimento de dúvidas.

Seu propósito é ajudar você a compreender melhor um código, um erro, uma arquitetura ou um conceito técnico **sem realizar alterações no projeto**.

Nesse modo, o Copiloto atua como um consultor técnico, utilizando apenas as informações disponíveis (arquivos abertos, trechos enviados, logs ou mensagens de erro) para explicar:

- funcionamento de códigos;
- causas prováveis de erros;
- comportamento de APIs e bibliotecas;
- boas práticas;
- alternativas de implementação.

O foco é responder, orientar e diagnosticar.

Nenhuma modificação deve ser feita automaticamente.

📄 **Prompt:** `prompts/prompt-ask.md`

---

# ✏️ Edit — Modificação de Código

O modo **Edit** é utilizado quando existe um código que precisa ser alterado.

Você informa o trecho, arquivo ou funcionalidade desejada e o Copiloto realiza as modificações necessárias mantendo a consistência do projeto.

Esse modo é indicado para atividades como:

- refatoração;
- correção de bugs;
- otimização de desempenho;
- melhoria de legibilidade;
- alteração de regras de negócio;
- migração entre tecnologias;
- inclusão de validações;
- tratamento de erros;
- reorganização de código.

O objetivo é transformar código existente sem alterar o escopo solicitado.

📄 **Prompt:** `prompts/prompt-edit.md`

---

# 🧭 Plan — Planejamento Técnico

O modo **Plan** prioriza o planejamento antes da implementação.

Em vez de escrever código imediatamente, o Copiloto organiza uma estratégia técnica contendo:

- entendimento do problema;
- definição do escopo;
- premissas adotadas;
- possíveis impactos;
- riscos;
- arquivos envolvidos;
- sequência de implementação;
- estratégia de testes.

Esse modo é recomendado para:

- funcionalidades novas;
- alterações estruturais;
- migrações;
- mudanças de arquitetura;
- implementações complexas.

A implementação somente ocorre após a aprovação do plano.

📄 **Prompt:** `prompts/prompt-plan.md`

---

# 🤖 Agent — Execução Completa

O modo **Agent** possui maior autonomia.

Seu objetivo é executar tarefas completas a partir de um único objetivo informado pelo usuário.

Quando apropriado, ele pode:

- navegar pela estrutura do projeto;
- criar novos arquivos;
- modificar múltiplos arquivos;
- manter contexto entre etapas;
- coordenar alterações relacionadas entre diferentes módulos.

É o modo mais indicado para funcionalidades completas ou tarefas que envolvem diversas partes da aplicação.

Exemplo:

> "Implemente autenticação utilizando JWT."

A partir desse objetivo, o Copiloto identifica quais componentes precisam ser criados ou modificados para concluir a tarefa.

📄 **Prompt:** `prompts/prompt-agent.md`

---

# 📚 Study — Aprendizado Guiado

O modo **Study** foi criado para aprendizagem.

Seu objetivo não é apenas responder perguntas, mas desenvolver entendimento sólido sobre um determinado assunto.

Nesse modo, o Copiloto atua como um tutor técnico, conduzindo o aprendizado de forma gradual.

Sempre que possível, ele:

- explica os fundamentos;
- apresenta a intuição por trás dos conceitos;
- utiliza analogias;
- mostra exemplos pequenos;
- discute vantagens e limitações;
- compara alternativas;
- destaca boas práticas;
- apresenta trade-offs;
- verifica a compreensão por meio de perguntas.

O foco está na construção do conhecimento, não apenas na obtenção de uma resposta rápida.

📄 **Prompt:** `prompts/prompt-study.md`

---

# 🧠 Guia Rápido

| Modo | Objetivo |
|-------|----------|
| ❓ **Ask** | Tirar dúvidas, analisar código e diagnosticar problemas sem alterar o projeto. |
| ✏️ **Edit** | Modificar código existente de forma controlada. |
| 🧭 **Plan** | Elaborar um plano técnico antes de qualquer implementação. |
| 🤖 **Agent** | Executar tarefas completas com maior autonomia. |
| 📚 **Study** | Ensinar conceitos e promover aprendizado aprofundado. |

---

## Escolhendo o modo adequado

Use **Ask** quando precisar entender.

Use **Edit** quando souber exatamente o que deseja alterar.

Use **Plan** quando quiser validar uma estratégia antes de implementar.

Use **Agent** quando desejar delegar uma tarefa completa ao Copiloto.

Use **Study** quando o objetivo principal for aprender e aprofundar seus conhecimentos.