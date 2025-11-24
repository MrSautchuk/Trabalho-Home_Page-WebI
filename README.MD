## 💻 Projeto de Fundamentos Web: Breaking News Games

Este projeto é um exercício prático desenvolvido para a disciplina de **Web 1** da Fatec, com o objetivo de treinar e consolidar os fundamentos em **HTML5**, **CSS3** e, principalmente, o uso do framework **Bootstrap** (versão 5.3.8) para a construção de um *layout* moderno e responsivo.

---

### 🎯 Contexto e Objetivos

O principal objetivo deste trabalho foi aplicar os seguintes conceitos:

* **Estrutura HTML Semântica**: Utilização correta de tags como `<header>`, `<main>`, `<footer>`, `<nav>`, `<div>` e `<section>` para organizar o conteúdo de forma lógica.
* **Estilização com CSS3**: Aplicação de estilos básicos, como `background-image`, `font-weight`, `display: flex`, e `box-shadow` no arquivo `style.css` e no arquivo `ops.html`.
* **Framework Bootstrap 5.3.8**: O foco principal foi aprender a integrar e utilizar as classes e componentes pré-construídos do Bootstrap, como o **sistema de *grid***, **Navbar**, **Cards**, **Dropdowns** e o **Footer**.

---

### 📁 Estrutura do Projeto

O projeto é composto por três arquivos HTML e um arquivo CSS, além da pasta do framework Bootstrap:

| Arquivo | Descrição | Foco Principal |
| :--- | :--- | :--- |
| **`index.html`** | A página principal (Home Page) do site, com notícias de games. | Layout principal, Navbar, Cards, Grid do Bootstrap. |
| **`ops.html`** | Uma página de erro/redirecionamento simples ("Fora Daqui!"). | Estilização *inline* e com `<style>` interno, e estrutura de layout básica (Flexbox). |
| **`style.css`** | Arquivo de estilos personalizado. | Sobrescrever e complementar estilos do Bootstrap e definir classes próprias (`.titulo`, `#verMais`). |
| `bootstrap-5.3.8/` | Pasta com os arquivos CSS e JS compilados do Bootstrap. | Inclusão do framework via `link` e `script` no `index.html`. |

---

### 🎨 Detalhes do Conteúdo Visualizado

O site, com o tema **"Breaking News Games"**, apresenta a seguinte estrutura:

1.  **Layout Principal (`index.html`)**
    * **Barra de Navegação (`<header>`):** Utiliza o componente **Navbar** do Bootstrap, incluindo links de navegação (`Home`, `Login`, `Downloads`) e um formulário de busca.
    * **Seção de Notícias (Novidades):** Usa o **sistema de *grid* responsivo** do Bootstrap (classes `.row`, `.col-md-7`, `.col-md-5`) para criar um layout de revista com notícias em formato de **Cards**.
        * Um *card* principal maior (GTA 6).
        * Dois *cards* menores empilhados (Game Awards, Among Us/Stardew Valley).
        * Usa classes como `.card-img-overlay` e `.text-bg-dark` para sobrepor textos estilizados em imagens de fundo.
    * **Botão "Ver Mais":** Um *link* estilizado que redireciona para a página `ops.html`.
    * **Seção Mobile e Jogos Grátis:** Continua o uso do *grid* para apresentar mais notícias em *cards*, separadas em categorias.
    * **Barra Lateral (Mais Lidas):** Utiliza classes do Bootstrap para criar uma lista de links de leitura popular (`.list-group`, `.list-group-item`).
    * **Rodapé (`<footer>`):** Estrutura básica com colunas (`.col-md-4`) para **Sobre Nós**, **Links Úteis** e um formulário de **Inscrição** com um botão simples.

2.  **Estilização Personalizada (`style.css`)**
    * Define a imagem de fundo principal (`body { background-image: url(/assets/controle22.png); }`).
    * Estiliza a sobreposição dos *cards* e garante que os links de notícias sejam visíveis e em **negrito**.
    * A classe `.titulo` garante que todos os títulos principais tenham um **`text-shadow`** (sombra de texto) para se destacarem sobre os fundos.

3.  **Página de Erro (`ops.html`)**
    * Uma página minimalista, centralizada na tela (usando `display: flex` e `height: 100vh`), com uma imagem de aviso e um botão de retorno estilizado em vermelho.

Este projeto demonstra a capacidade de combinar a estrutura do HTML com a flexibilidade do CSS e o poder dos componentes do Bootstrap para criar uma página web completa e modular.