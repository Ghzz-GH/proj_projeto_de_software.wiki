## 📊 Diagrama de Classes de Domínio

O diagrama foi construído seguindo o método sistemático de identificação de classes, associações e responsabilidades.

---

## 🖼️ Visualização do Diagrama (Passível de zoom)

<p align="center">
  <img src="https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/dominio/diagrama_de_classe_v2.svg?v=2" width="700"/>
</p>

---

## 🔗 Acessar arquivo diretamente

- 📌 [Abrir imagem (SVG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/dominio/diagrama_de_classe_v2.svg)
- 📌 [Abrir imagem (PNG)](https://raw.githubusercontent.com/Ghzz-GH/proj_projeto_de_software/main/diagrama_classes/dominio/diagrama_de_classe_v2.png)

---

## 📌 Observação

Caso o preview não carregue corretamente, utilize os links acima para visualizar o arquivo diretamente.

---

## 🔹 Identificação de Classes

As classes foram extraídas a partir dos principais substantivos do domínio:

- Cliente, Produtor, Assinatura, Pedido, Produto, Entrega, Pagamento

---

## 🔹 Generalização / Especialização

A classe `Usuario` foi especializada em:

- `Cliente`
- `Produtor`

Isso promove reutilização e organização do modelo.

---

## 🔹 Composição

Foram utilizadas relações de composição nos seguintes casos:

- `Assinatura` → `Pedido`
- `Pedido` → `ItemPedido`

Essas relações indicam dependência forte de ciclo de vida.

---

## 🔹 Classe Associativa

A classe `ItemPedido` representa a associação entre:

- Pedido
- Produto

Permitindo armazenar atributos específicos da relação, como quantidade e preço unitário.

---

## 🔹 Objeto de Valor

A classe `Endereco` foi modelada separadamente para representar dados reutilizáveis.

---

## 🔹 Qualificadores

Foram utilizados qualificadores como:

- `[idPagamento]`
- `[idEntrega]`

Para indicar identificação única em associações.

---

## 🔹 Enumerações

Estados do sistema foram modelados com enums:

- StatusPedido
- StatusPagamento
- StatusEntrega
- StatusAssinatura

---

## 🔹 Coerência do Domínio

O modelo representa fielmente o fluxo do sistema:

1. Cliente assina um plano
2. A assinatura gera pedidos recorrentes
3. Pedidos possuem itens (produtos)
4. Cada pedido possui pagamento e entrega

---

## 👨‍💻 Projeto Acadêmico

Desenvolvido para a disciplina **Projeto de Software** pelos estudantes Gustavo Santos e João Honorato.