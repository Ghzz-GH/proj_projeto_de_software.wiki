# 🧩 Diagrama de Classes de Projeto — FeiraFlix

---

## 📌 Visão Geral

O diagrama de classes de projeto do **FeiraFlix** representa a estrutura detalhada do sistema a partir da perspectiva de implementação.

Diferente do diagrama de domínio, este modelo inclui:

- Objetos de interface (Boundary)
- Controladores (Control)
- Entidades do sistema (Entity)

---

## 🎯 Objetivo do Diagrama

Este diagrama tem como objetivo:

- Definir a **estrutura do sistema orientado a objetos**
- Representar as **responsabilidades de cada classe**
- Evidenciar os **relacionamentos entre os componentes**
- Garantir alinhamento com o **diagrama de sequência**

---

## 🏗️ Arquitetura Utilizada

O sistema segue o padrão **BCE (Boundary-Control-Entity)**:

- **Boundary** → Interface com o usuário (ex: TelaApp)
- **Control** → Coordenação da lógica do sistema (Controllers)
- **Entity** → Representação do domínio (Assinatura, Cesta, Produto, etc.)

---

## 📊 Diagrama

<p align="center">
  <img src="https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto.svg" width="900"/>
</p>

---

## 📥 Download

- 📌 [Abrir imagem (SVG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto.svg)
- 📌 [Abrir imagem (PNG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto.png)
- 📌 [Abrir imagem (PDF)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto.pdf)


---

## 🔍 Principais Componentes

### 🔹 Boundary
- **TelaApp**
  - Responsável pela interação com o usuário
  - Recebe entradas e exibe informações

---

### 🔹 Control
- **AuthController**
- **AssinaturaController**
- **CestaController**
- **PagamentoController**
- **EntregaController**
- **SMSService**

👉 Responsáveis por orquestrar o fluxo do sistema e aplicar regras de negócio

---

### 🔹 Entity
- **Assinante**
- **Assinatura**
- **Plano**
- **OpcaoPlano**
- **CestaSemanal**
- **ItemCesta**
- **Produto**
- **Endereco**
- **Pagamento**
- **CartaoCredito**
- **Protocolo**
- **Entrega**

👉 Representam os dados e comportamentos centrais do sistema

---

## 🔗 Relacionamento com Outros Artefatos

Este diagrama está diretamente relacionado com:

- 🔄 Diagrama de Sequência
- 📦 Diagrama de Classes de Domínio
- 🎨 Protótipo de Telas
- 📄 Casos de Uso

---

## 📎 Navegação

- [Página Inicial](Home)
- [Protótipo de Telas](Prototipo-de-Telas)
- [Diagrama de Sequência](Diagrama-de-Sequência)
- [Diagrama de Classes de Domínio](Diagrama-de-Classes)

---

## 👨‍💻 Projeto Acadêmico

Desenvolvido para a disciplina **Projeto de Software** pelos estudantes Gustavo Santos e João Honorato.