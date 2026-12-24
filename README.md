# 📦 Catálogo de Produtos

Aplicação desktop em **C#** com **Windows Forms** para cadastrar e pesquisar produtos, com controle de estoque, imagem e preço promocional.

O foco do projeto é a **programação orientada a eventos** e a montagem da interface por código. O repositório guarda duas etapas do desenvolvimento, para mostrar a evolução da tela.

---

## ✨ Funcionalidades

* **Cadastro de produtos:** Incluir, editar e excluir, com código único, nome, categoria, preço, estoque, data e situação.
* **Pesquisa em tempo real:** A lista é filtrada a cada tecla, por nome ou código, categoria e disponibilidade em estoque.
* **Alerta de estoque por cor:** A linha fica amarela com até 5 unidades e vermelha com estoque zerado.
* **Imagem do produto:** Escolha de um arquivo PNG ou JPG, exibido sem distorção.
* **Preço promocional:** Desconto de 1% a 70%, com o preço final calculado durante a digitação.
* **Validação dos campos:** O sistema recusa nome curto, código vazio ou repetido e preço negativo ou com ponto no lugar da vírgula.

---

## 🪜 Etapas do projeto

| Pasta | O que tem |
|---|---|
| `Parte 1` | Cadastro completo e pesquisa pelos botões de pesquisar e de limpar filtros |
| `Parte 3` | Versão final, com pesquisa em tempo real, cores por estoque, imagem e promoção |

---

## 🧱 Conceitos aplicados

* **Eventos:** `TextChanged` e `SelectedIndexChanged` disparam a pesquisa, `CellFormatting` pinta as linhas da grade e `CheckedChanged` liga o campo de desconto.
* **Layout que acompanha a janela:** `TableLayoutPanel` e `FlowLayoutPanel`, com `Dock` e `Anchor`, substituem as posições fixas.
* **Classe parcial:** `CadastroForm.Layout.cs` monta a tela, e `CadastroForm.cs` cuida dos eventos e das regras.
* **Propriedade calculada:** `PrecoFinal`, na classe `Produto`, calcula o desconto na hora, sem guardar um valor repetido.
* **Lista ligada à tela:** A `BindingList<Produto>` alimenta a grade de produtos.

---

## 🛠️ Tecnologias

* **C#** com **.NET 8** (`net8.0-windows`)
* **Windows Forms**

---

## 🚀 Como executar

Pré-requisitos: Windows e [SDK do .NET 8](https://dotnet.microsoft.com/pt-br/download) ou superior.

1. Clone o repositório:
   ```bash
   git clone https://github.com/valdirneto34/CatalogoProdutos-WinForms.git
   cd CatalogoProdutos-WinForms
   ```
2. Entre na pasta da versão final:
   ```bash
   cd "Parte 3"
   ```
3. Execute a aplicação:
   ```bash
   dotnet run
   ```

> ⚠️ **Atenção:** os produtos ficam apenas em memória. Ao fechar o programa, os cadastros são perdidos.

---

## 📁 Estrutura do projeto

As duas pastas têm os mesmos arquivos:

* `Program.cs`: Ponto de entrada, que abre o formulário principal.
* `Produto.cs`: Dados do produto e, na `Parte 3`, o cálculo do preço final.
* `CadastroForm.Layout.cs`: Criação e posição dos controles da tela.
* `CadastroForm.cs`: Eventos, pesquisa, validações e cadastro.

---

## 👨‍💻 Autores

**[Valdir Neto](https://github.com/valdirneto34)** & **[Patrícia Silva](https://github.com/Silv-Patricia)**

Estudantes de Sistemas de Informação no IFMG-SJE.
