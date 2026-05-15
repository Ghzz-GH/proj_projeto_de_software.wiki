# 🧩 Diagrama de Classes de Projeto — FeiraFlix

---

## 📌 Visão Geral

O diagrama de classes de projeto do **FeiraFlix** representa a estrutura detalhada do sistema sob a perspectiva de implementação, seguindo diretamente o fluxo definido no diagrama de sequência.

Diferente da versão anterior (mais distribuída em múltiplos controllers e telas), este modelo adota uma abordagem mais centralizada, com:

- Uma interface principal de interação (**Boundary**)
- Um controlador central (**Controller**)
- Entidades de domínio responsáveis pelas regras de negócio (**Entity**)

---

## 🎯 Objetivo do Diagrama

Este diagrama tem como objetivo:

- Definir a **estrutura orientada a objetos do sistema**
- Representar as **responsabilidades de cada classe**
- Evidenciar os **relacionamentos entre os componentes**
- Garantir alinhamento direto com o **diagrama de sequência correspondente**

---

## 🏗️ Arquitetura Utilizada

O sistema segue o padrão **BCE (Boundary-Control-Entity)**:

- **Boundary (Fronteira)**  
  Responsável pela interação com o usuário  
  Ex: `guiaAssinatura`

- **Control (Controller)**  
  Responsável por coordenar o fluxo do sistema  
  Ex: `ControleAssinaturas`

- **Entity (Entidade)**  
  Representa os objetos do domínio e suas regras  
  Ex: `Assinante`, `Plano`, `Cesta`, `Produto`, etc.

---

## 📊 Diagrama (Passível de zoom)

<p align="center">
  <img src="https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto_v3.svg" width="900"/>
</p>

---

## 📥 Download

- 📌 [Abrir imagem (SVG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto_v3.svg)
- 📌 [Fazer Download (PDF)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto_v3.pdf)

---

## 🔍 Principais Componentes

### 🔹 Boundary (Interface)

O sistema possui uma interface principal:

- **guiaAssinatura**

Responsável por:

- Exibir formulários de cadastro
- Apresentar planos disponíveis
- Exibir e atualizar a cesta do assinante

👉 Atua como ponto único de interação entre usuário e sistema.

---

### 🔹 Control (Controlador)

O sistema utiliza um controlador central:

- **ControleAssinaturas**

Responsável por:

- Criar assinantes
- Validar códigos de confirmação
- Gerenciar seleção de planos
- Controlar adição de itens na cesta
- Orquestrar todo o fluxo da assinatura

👉 Centraliza a lógica de aplicação e coordena as entidades.

---

### 🔹 Entity (Domínio)

As entidades representam o núcleo do sistema:

- **Assinante**
  - Dados do usuário
  - Geração e validação de código

- **ColecaoAssinantes**
  - Armazena e gerencia os assinantes cadastrados

- **Plano**
  - Define regras e itens permitidos

- **Assinatura**
  - Vincula assinante ao plano
  - Controla regras (ex: limites)

- **Cesta**
  - Representa a seleção semanal de produtos

- **ItemCesta**
  - Representa cada item escolhido

- **Produto**
  - Contém informações dos produtos disponíveis

- **Entrega**
  - Representa a preparação e vínculo da entrega com a cesta

👉 As entidades são responsáveis pela consistência e regras do domínio.

---

## 🔄 Correspondência com o Diagrama de Sequência

O diagrama está alinhado com os principais fluxos:

### 1️⃣ Cadastro do Assinante

- guiaAssinatura → ControleAssinaturas → ColecaoAssinantes → Assinante

Inclui:

- Verificação de duplicidade
- Criação do assinante
- Geração e validação de código

---

### 2️⃣ Seleção de Plano e Criação da Assinatura

- ControleAssinaturas → Plano → Assinatura

Inclui:

- Consulta de planos
- Validação de disponibilidade
- Vinculação do plano à assinatura

---

### 3️⃣ Montagem da Cesta e Entrega

- ControleAssinaturas → Cesta → ItemCesta → Produto → Entrega

Inclui:

- Criação da cesta
- Adição de itens
- Validação de limites do plano
- Preparação da entrega

---

## 🔗 Relacionamento com Outros Artefatos

Este diagrama está diretamente relacionado com:

- 🔄 Diagrama de Sequência  
- 📦 Diagrama de Classes de Domínio  
- 🎨 Protótipo de Telas  
- 📄 Casos de Uso  

---

## 🔍 Observações Importantes

- O modelo adota uma abordagem **mais enxuta e centralizada**, facilitando o entendimento
- A separação de responsabilidades segue claramente o padrão BCE:
  - Interface → interação
  - Controller → fluxo
  - Entidade → regras de negócio
- O sistema contempla:
  - Cadastro com validação
  - Seleção de plano
  - Controle de limites da assinatura
  - Montagem da cesta
  - Preparação da entrega

---

## 👨‍💻 Projeto Acadêmico

Desenvolvido para a disciplina **Projeto de Software** pelos estudantes Gustavo Santos e João Honorato.