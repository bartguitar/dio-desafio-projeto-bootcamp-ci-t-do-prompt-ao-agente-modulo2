# 🤖 IA Mentor de Carreira em Tecnologia

Projeto desenvolvido como parte do **Desafio de Projeto – IA Mentor de Carreira: Descubra Seu Futuro em Tech**, do **Bootcamp CI&T – Do Prompt ao Agente (DIO)**.

O objetivo do projeto é criar um **sistema de agentes de Inteligência Artificial** capaz de entrevistar usuários interessados em tecnologia, analisar seu perfil e gerar um **plano de carreira personalizado**.

O sistema foi estruturado com **dois agentes especializados**, cada um responsável por uma etapa do processo.

---

# 🎯 Objetivo do Projeto

Criar um **mentor de carreira baseado em IA** que possa:

- entrevistar o usuário
- identificar interesses e objetivos profissionais
- sugerir carreiras em tecnologia
- gerar um plano estruturado de estudos
- orientar os primeiros passos na área escolhida

---

# 🧠 Arquitetura do Sistema

O fluxo do sistema é dividido em dois agentes:

```
Usuário
│
▼
Agente 1 — Entrevistador de Carreira
│
▼
Análise do Perfil
│
▼
Sugestão de Carreiras
│
▼
Escolha do Usuário
│
▼
Agente 2 — Planejador de Carreira
│
▼
Roadmap Personalizado
```

---

# 👨‍💼 Agente 1 — Entrevistador de Carreira

O **Agente 1** é responsável por conduzir uma entrevista estruturada com o usuário para entender seu perfil profissional.

Ele realiza **7 perguntas sequenciais**, coletando informações importantes para análise de carreira.

## Informações coletadas

- interesses em tecnologia
- experiência prévia
- disponibilidade de estudo
- preferências de trabalho
- objetivos profissionais
- tecnologias de interesse
- experiências anteriores relevantes

---

# 💬 Simulação da Entrevista

### Pergunta 1
**O que mais te atrai em tecnologia?**

Resposta:

> Resolver problemas e entender como os sistemas funcionam.

---

### Pergunta 2

**Você já tem experiência em tecnologia ou está começando do zero?**

Resposta:

> Tenho alguma experiência com programação e estou cursando engenharia de software.

---

### Pergunta 3

**Quantas horas por semana você consegue dedicar aos estudos?**

Resposta:

> Entre 10 e 15 horas por semana.

---

### Pergunta 4

**Você prefere lidar mais com pessoas, dados ou código?**

Resposta:

> Prefiro trabalhar com código.

---

### Pergunta 5

**Qual é seu objetivo principal?**

Resposta:

> Fazer transição de carreira para tecnologia.

---

### Pergunta 6

**Quais tecnologias mais despertam seu interesse?**

Resposta:

> Backend, Java, APIs e Inteligência Artificial.

---

### Pergunta 7

**Você tem alguma experiência prévia que possa ajudar nessa jornada?**

Resposta:

> Tenho experiência em contabilidade e análise de dados financeiros.

---

# 📊 Análise Realizada pelo Agente 1

Com base nas respostas fornecidas, o Agente 1 analisou o perfil do usuário e sugeriu **três possíveis carreiras em tecnologia**.

---

## 🥇 1º Lugar — Engenheiro Backend

### Por que combina com o perfil

- preferência por trabalhar com código
- interesse em sistemas e APIs
- interesse em Java
- perfil analítico

### Vantagens

- grande demanda no mercado
- muitas oportunidades remotas
- diversas stacks tecnológicas

### Desafios

- necessidade de conhecimento técnico aprofundado
- aprendizado constante de frameworks e arquitetura

---

## 🥈 2º Lugar — Engenheiro de Dados

### Por que combina

- experiência prévia com análise de dados
- perfil analítico
- interesse em sistemas complexos

### Vantagens

- área em forte crescimento
- alto impacto nos negócios

### Desafios

- ferramentas especializadas
- conhecimento em pipelines e processamento de dados

---

## 🥉 3º Lugar — Cientista de Dados

### Por que combina

- interesse em inteligência artificial
- experiência com análise de dados

### Vantagens

- aplicações de IA e Machine Learning
- projetos inovadores

### Desafios

- forte base matemática
- estatística avançada

---

# 🧭 Carreira Escolhida

Após a análise das sugestões apresentadas pelo Agente 1, foi escolhida a carreira de:

**Engenheiro Backend**

As informações coletadas foram então transferidas para o **Agente 2**, responsável por criar um plano de desenvolvimento profissional.

---

# 🧭 Agente 2 — Planejador de Carreira

O **Agente 2** recebe as informações do Agente 1 e gera um **plano completo de aprendizado personalizado**.

## Dados recebidos

Carreira escolhida: **Engenheiro Backend**  
Horas semanais disponíveis: **10–15 horas**  
Nível de experiência: **iniciante**  
Objetivo: **transição de carreira**  
Preferência: **código**  
Interesses técnicos: **Java, APIs, Backend**

---

# 🧩 Visão do Dia a Dia

Como é o trabalho de um Engenheiro Backend:

- desenvolver APIs e serviços
- integrar sistemas e bancos de dados
- otimizar performance de aplicações
- corrigir bugs
- colaborar com times de frontend e produto

---

# 🧠 Mapa de Skills

## Core Skills

- Lógica de programação
- Java
- Orientação a Objetos
- APIs REST
- Banco de dados SQL

## Nice-to-have

- Docker
- Cloud (AWS ou GCP)

## Ferramentas

- Java
- Spring Boot
- PostgreSQL
- Git
- Docker

---

# 📅 Roadmap de Estudos (90 dias)

## Mês 1 — Fundamentos

Semana 1–2

- revisão de lógica de programação
- estruturas de dados básicas

Semana 3–4

- Java avançado
- orientação a objetos

---

## Mês 2 — Prática

Semana 5–6

- desenvolvimento de API REST com Spring Boot

Semana 7–8

- integração com banco de dados
- implementação de CRUD completo

---

## Mês 3 — Portfólio

Semana 9–10

- desenvolvimento de projeto backend completo

Semana 11–12

- documentação do projeto
- preparação para entrevistas

---

# 🚀 Projeto de Portfólio

## API de Controle Financeiro

Sistema backend para gerenciamento financeiro.

### Funcionalidades

- cadastro de usuários
- registro de receitas e despesas
- geração de relatórios financeiros
- autenticação de usuários

### Tecnologias sugeridas

- Java
- Spring Boot
- PostgreSQL
- Docker

---

# 💬 Preparação para Entrevistas

### Pergunta comum

**O que é uma API REST?**

Resposta esperada:

Uma API REST é uma interface que permite comunicação entre sistemas utilizando o protocolo HTTP, seguindo princípios como arquitetura stateless, uso de métodos HTTP e recursos identificados por URLs.

---

# 🎓 Trilha Recomendada

Trilha sugerida:

**Java Backend Developer**

Motivo:

Essa trilha aborda fundamentos essenciais de desenvolvimento backend com Java, criação de APIs REST, banco de dados e projetos práticos.

---

# 📚 Aprendizados do Projeto

Durante este desafio foram praticados conceitos importantes como:

- Engenharia de Prompt
- Criação de agentes de IA
- Estruturação de fluxos conversacionais
- Arquitetura de sistemas baseados em IA
- Documentação técnica em Markdown

---

# 🎓 Bootcamp

Projeto desenvolvido no:

**Bootcamp CI&T – Do Prompt ao Agente**  
Plataforma **Digital Innovation One (DIO)**

---

# ✨ Conclusão

Este projeto demonstra como **agentes de Inteligência Artificial podem ser utilizados para orientar carreiras em tecnologia**, criando uma experiência personalizada de descoberta profissional e planejamento de aprendizado.

A separação entre **Agente 1 (entrevista e análise)** e **Agente 2 (planejamento de carreira)** permite construir um sistema organizado e escalável para orientação profissional com IA.

---

⭐ Se este projeto foi útil ou interessante, considere deixar uma estrela no repositório.
