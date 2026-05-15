# 🔄 Diagrama de Sequência — FeiraFlix

## 📌 Visão Geral

O diagrama de sequência do **FeiraFlix** representa a interação entre o assinante e o sistema ao longo de todo o processo de assinatura semanal.

Diferente da versão anterior, este diagrama foi refinado para refletir corretamente o padrão arquitetural **BCE (Boundary-Control-Entity)** e a separação clara de responsabilidades.

Ele está estruturado em três grandes momentos do fluxo:

- **Fluxo 1 — Cadastro e validação do assinante**
- **Fluxo 2 — Seleção e assinatura de plano**
- **Fluxo 3 — Montagem da cesta e configuração da entrega**

---

## 🧠 Objetivo do Diagrama

Este diagrama tem como objetivo:

- Demonstrar a **sequência real das interações**
- Evidenciar a **responsabilidade de cada camada (BCE)**
- Representar o comportamento completo do sistema com:
  - **Fluxos alternativos (`alt`)**
  - **Validações de regras de negócio**
- Garantir aderência ao **caso de uso** e ao **protótipo**

---

## 🏗️ Padrão Arquitetural Aplicado

O modelo segue o padrão **BCE (Boundary-Control-Entity)**:

- **Boundary (Fronteira)**  
  Responsável pela interação com o usuário  
  Ex: `guiaAssinatura`

- **Control (Controller)**  
  Responsável por orquestrar o fluxo e aplicar regras de negócio  
  Ex: `ControleAssinaturas`

- **Entity (Entidade)**  
  Representa os objetos do domínio do sistema  
  Ex: `Assinante`, `Plano`, `Assinatura`, `Cesta`, `Produto`, etc.

---

## 📊 Diagrama (passível de zoom)

<p align="center">
  <img src="https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/DiagramaDeSequenciaFinalv3.svg" width="900"/>
</p>

---

## 📥 Download

Caso necessário, o diagrama também pode ser acessado diretamente:

- 📌 [Abrir imagem (SVG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/DiagramaDeSequenciaFinalv3.svg)  
- 📌 [Abrir imagem (PNG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/diagrama_sequencia_v2.png)  
- 📌 [Fazer Download (PDF)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_sequencia/DiagramaDeSequenciaFinalv3..pdf)

---

## 🔍 Observações Importantes

- O fluxo contempla **todo o ciclo de vida da assinatura**, incluindo:

  - Criação de conta com verificação de duplicidade (e-mail já cadastrado)
  - Validação de código de confirmação (com cenário de erro)
  - Consulta e seleção de planos disponíveis
  - Criação da assinatura vinculada ao assinante
  - Criação automática da cesta e estrutura inicial de entrega

- Foram modeladas **regras de negócio importantes**, como:

  - Validação de existência do assinante
  - Validação de código de verificação
  - Validação de disponibilidade do plano
  - Validação de limites do plano (quantidade/peso)

- A montagem da cesta ocorre de forma **controlada pelo domínio**, garantindo:

  - Inclusão de itens conforme regras do plano
  - Atualização incremental da cesta
  - Feedback imediato ao usuário

- O diagrama evidencia corretamente a:

  - Separação entre interface, controle e domínio
  - Centralização da lógica no **Controller**
  - Responsabilidade das entidades na validação e consistência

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