# 🔄 Diagrama de Sequência — FeiraFlix

---

## 📌 Visão Geral

O diagrama de sequência do **FeiraFlix** representa a interação entre o assinante e o sistema ao longo de todo o processo de assinatura semanal.

Ele cobre, de forma integrada, os principais cenários do sistema:

- Criação de conta
- Autenticação via SMS
- Seleção de plano
- Montagem da cesta semanal
- Informar endereço
- Processamento de pagamento
- Geração de protocolo
- Agendamento e acompanhamento da entrega

---

## 🧠 Objetivo do Diagrama

Este diagrama tem como objetivo:

- Demonstrar a **ordem das interações**
- Evidenciar a **troca de mensagens entre os objetos**
- Aplicar os conceitos de:
  - Boundary (interface)
  - Control (controladores)
  - Entity (objetos de domínio)

---

## 🏗️ Padrão Arquitetural Aplicado

O modelo segue a separação:

- **Boundary** → Interface com o usuário (TelaApp)
- **Control** → Regras de negócio (Controllers)
- **Entity** → Domínio do sistema (Assinatura, Cesta, Produto, etc.)

---

## 📊 Diagrama (passível de zoom)

<p align="center">
  <img src="https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia.svg" width="900"/>
</p>

---

## 📥 Download

Caso necessário, o diagrama também pode ser acessado diretamente:

- 📌 [Abrir imagem (SVG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia.svg)
- 📌 [Abrir imagem (PNG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia.png)
- 📌 [Fazer Download (PDF)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia.pdf)


---

## 🔍 Observações Importantes

- O fluxo contempla **validações e decisões importantes**, como:
  - Autenticação do usuário
  - Validação de pagamento
  - Aprovação ou recusa da transação

- As mensagens de retorno foram utilizadas **apenas quando agregam valor semântico**, evitando poluição visual.

- O diagrama foi estruturado para manter correspondência direta com:
  - O **caso de uso**
  - O **protótipo de telas**
  - O **diagrama de classes de domínio**

---

## 🔗 Relacionamentos

Este diagrama está diretamente relacionado com:

- 📦 Diagrama de Classes de Domínio
- 🎨 Protótipo de Telas
- 📄 Casos de Uso do Sistema

---

## 👨‍💻 Projeto Acadêmico

Desenvolvido para a disciplina **Projeto de Software** pelos estudantes Gustavo Santos e João Honorato.