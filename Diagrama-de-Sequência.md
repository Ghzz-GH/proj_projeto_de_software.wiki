# 🔄 Diagrama de Sequência — FeiraFlix

---

## 📌 Visão Geral

O diagrama de sequência do **FeiraFlix** representa a interação entre o assinante e o sistema ao longo de todo o processo de assinatura semanal.

Ele foi estruturado em **três fluxos principais**, refletindo fielmente o comportamento do sistema:

- **Fluxo 1 — Criação de conta e validação de e-mail**
- **Fluxo 2 — Assinatura de plano e pagamento**
- **Fluxo 3 — Definição da cesta semanal**

---

## 🧠 Objetivo do Diagrama

Este diagrama tem como objetivo:

- Demonstrar a **ordem das interações**
- Evidenciar a **troca de mensagens entre os objetos**
- Representar cenários completos com:
  - Fluxos alternativos (`alt`)
  - Repetições (`loop`)
- Aplicar o padrão:
  - Boundary (interface)
  - Control (controladores)
  - Entity (objetos de domínio)

---

## 🏗️ Padrão Arquitetural Aplicado

O modelo segue o padrão **BCE (Boundary-Control-Entity)**:

- **Boundary** → Interfaces do sistema (ex: CadastroPagina, AssinaturaPagina, CestaPagina)
- **Control** → Orquestração das regras de negócio (Controllers)
- **Entity** → Objetos de domínio (Assinatura, Cesta, Produto, etc.)

---

## 📊 Diagrama (passível de zoom)

<p align="center">
  <img src="https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia_v2.svg" width="900"/>
</p>

---

## 📥 Download

Caso necessário, o diagrama também pode ser acessado diretamente:

- 📌 [Abrir imagem (SVG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia_v2.svg)
- 📌 [Abrir imagem (PNG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia_v2.png)
- 📌 [Fazer Download (PDF)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia_v2.pdf)

---

## 🔍 Observações Importantes

- O fluxo contempla **validações críticas do sistema**, como:
  - Validação de dados no cadastro
  - Validação de token de e-mail (incluindo expiração e reenvio)
  - Validação de pagamento com múltiplas tentativas
  - Validação de limites da cesta conforme o plano

- Foram modelados **cenários alternativos importantes**, como:
  - E-mail já cadastrado
  - Token inválido ou expirado
  - Pagamento recusado
  - Produto indisponível
  - Limite de cesta excedido
  - Assinatura inativa

- O diagrama foi organizado em blocos para:
  - Melhor **legibilidade**
  - Correspondência direta com os **casos de uso**
  - Alinhamento com o **protótipo de telas**

---

## 🔗 Relacionamentos

Este diagrama está diretamente relacionado com:

- 📦 Diagrama de Classes de Domínio
- 🧩 Diagrama de Classes de Projeto
- 🎨 Protótipo de Telas
- 📄 Casos de Uso do Sistema

---

## 👨‍💻 Projeto Acadêmico

Desenvolvido para a disciplina **Projeto de Software** pelos estudantes Gustavo Santos e João Honorato.