# Sistema de Cadastro de Livros

Este repositório contém um sistema web simples para **cadastro de livros**, permitindo o preenchimento de informações básicas de uma obra e a exibição dos dados cadastrados através de uma mensagem de confirmação. O projeto foi desenvolvido utilizando HTML5, CSS3 e JavaScript (Vanilla JS).

## 🚀 Funcionalidades

### 📚 Cadastro de Livros

* Cadastro do nome do livro.
* Registro do nome do autor.
* Registro da editora responsável pela publicação.
* Cadastro do ano de publicação da obra.
* Exibição de uma mensagem de confirmação após o envio do formulário.

### ⚙️ Validação e Manipulação

* Captura dos dados inseridos pelo usuário através do DOM.
* Utilização do método `preventDefault()` para impedir o recarregamento automático da página.
* Exibição dos dados cadastrados utilizando uma janela de alerta (`alert`).

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica do formulário de cadastro.
* **CSS3:** Estilização visual da interface.
* **JavaScript (ES6):** Manipulação do DOM, captura de eventos e exibição das informações cadastradas.

## 📂 Estrutura do Projeto

```text
├── index.html      # Estrutura da página e formulário de cadastro
├── style.css       # Estilos visuais da aplicação
└── script.js       # Lógica de captura e exibição dos dados
```

## 🔧 Como Executar o Projeto

1. Baixe ou clone este repositório.
2. Certifique-se de manter todos os arquivos na mesma pasta.
3. Abra o arquivo `index.html` em seu navegador.
4. Preencha os campos do formulário e clique em **Cadastrar Livro**.
5. Uma mensagem de confirmação será exibida com os dados informados.

## 📐 Campos Disponíveis

* **Nome do Livro:** Título da obra.
* **Nome do Autor:** Autor responsável pela criação da obra.
* **Nome da Editora:** Editora responsável pela publicação.
* **Ano de Publicação:** Ano em que o livro foi publicado.

## 📋 Funcionamento

Ao clicar no botão **Cadastrar Livro**, o JavaScript captura os valores preenchidos no formulário e exibe uma mensagem contendo:

* Nome do livro.
* Nome do autor.
* Nome da editora.
* Ano de publicação.

Esse comportamento é realizado sem recarregar a página, proporcionando uma interação mais dinâmica com o usuário.