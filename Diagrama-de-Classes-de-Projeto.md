# 🧩 Diagrama de Classes de Projeto — FeiraFlix_v2

---

## 📌 Visão Geral

O diagrama de classes de projeto do **FeiraFlix** representa a estrutura detalhada do sistema sob a perspectiva de implementação, seguindo rigorosamente o fluxo definido no diagrama de sequência.

Diferente do diagrama de domínio, este modelo inclui explicitamente:

- Interfaces do sistema (Boundary)
- Controladores de aplicação (Control)
- Entidades do domínio (Entity)
- Serviços auxiliares (ex: envio de e-mail)

---

## 🎯 Objetivo do Diagrama

Este diagrama tem como objetivo:

- Definir a **estrutura orientada a objetos do sistema**
- Representar as **responsabilidades de cada classe**
- Evidenciar os **relacionamentos entre os componentes**
- Garantir alinhamento direto com o **diagrama de sequência (v2)**

---

## 🏗️ Arquitetura Utilizada

O sistema segue o padrão **BCE (Boundary-Control-Entity)**:

- **Boundary** → Interfaces específicas por fluxo
- **Control** → Orquestração dos casos de uso
- **Entity** → Núcleo do domínio
- **Service** → Integrações externas (ex: e-mail)

---

## 📊 Diagrama (Passível de zoom)

<p align="center">
  <img src="https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto_v2.svg" width="900"/>
</p>

---

## 📥 Download

- 📌 [Abrir imagem (SVG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto_v2.svg)
- 📌 [Abrir imagem (PNG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto_v2.png)
- 📌 [Fazer Download (PDF)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/de_projeto/diagrama_classe_projeto_v2.pdf)

---

## 🔍 Principais Componentes

### 🔹 Boundary (Interfaces)

Diferente da versão anterior, o sistema agora utiliza **múltiplas telas especializadas**, refletindo o fluxo real do usuário:

- **CadastroPagina**
- **ValidacaoEmailPagina**
- **AssinaturaPagina**
- **CestaPagina**
- **CatalogoPagina**

👉 Cada uma representa um ponto específico da jornada do usuário no sistema.

---

### 🔹 Control (Controladores)

Os controladores foram refinados para refletir os **casos de uso reais**:

- **CadastroController**
  - Criação de conta
  - Validação de e-mail
  - Reenvio de token

- **AssinaturaController**
  - Listagem de planos
  - Seleção de opções
  - Criação e ativação de assinatura
  - Processamento de pagamento

- **CestaController**
  - Abertura da cesta semanal
  - Adição de produtos
  - Validação de limites
  - Confirmação da cesta

- **CatalogoController**
  - Consulta de produtos por categoria
  - Verificação de disponibilidade

👉 Esses controllers seguem exatamente os fluxos definidos no diagrama de sequência.

---

### 🔹 Entity (Domínio)

As entidades representam o núcleo do sistema:

- **Usuario (abstrato)**
- **Assinante**
- **Assinatura**
- **Plano**
- **OpcaoPlano**
- **CestaSemanal**
- **ItemCesta**
- **Produto**
- **CatalogoProduto**
- **Endereco**
- **Pagamento**
- **CartaoCredito**
- **Protocolo**
- **Entrega**
- **TokenValidacao**

👉 Agora inclui explicitamente:
- **Token de validação**
- **Status do usuário (PENDENTE_VALIDACAO / ATIVO)**

---

### 🔹 Services

- **ServicoEmail**
  - Envio de e-mail de validação
  - Envio de confirmação de assinatura

👉 Representa integração externa (fora do domínio principal)

---

## 🔄 Correspondência com o Diagrama de Sequência (v2)

O diagrama de classes está diretamente alinhado com os **3 grandes fluxos do sistema**:

### 1️⃣ Criação de Conta
- CadastroPagina → CadastroController → Assinante + TokenValidacao + ServicoEmail

### 2️⃣ Assinatura de Plano
- AssinaturaPagina → AssinaturaController → Plano → OpcaoPlano → Assinatura → Pagamento → Protocolo

### 3️⃣ Montagem da Cesta
- CestaPagina → CestaController → CestaSemanal → ItemCesta → Produto → Entrega

👉 Essa divisão garante rastreabilidade completa entre:
- Caso de uso
- Protótipo
- Sequência
- Classes

---

## 🔗 Relacionamento com Outros Artefatos

Este diagrama está diretamente relacionado com:

- 🔄 Diagrama de Sequência (v2)
- 📦 Diagrama de Classes de Domínio
- 🎨 Protótipo de Telas
- 📄 Casos de Uso

---

## 🔍 Observações Importantes

- O modelo evoluiu de uma abordagem genérica (**TelaApp única**) para uma abordagem **orientada a fluxo real**
- A separação entre responsabilidades está mais clara:
  - Interface ≠ Regra de negócio ≠ Domínio
- O sistema agora contempla explicitamente:
  - Criação de conta
  - Validação de e-mail
  - Tentativas de pagamento
  - Controle de status da assinatura
  - Definição semanal da cesta

---

## 👨‍💻 Projeto Acadêmico

Desenvolvido para a disciplina **Projeto de Software** pelos estudantes Gustavo Santos e João Honorato.