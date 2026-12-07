# Formulário de Cadastro

A responsive registration form and confirmation page built with HTML, CSS and Bootstrap 5, using floating labels and native browser validation.

**English** · [Português](#português)

## Overview

The project contains a complete registration form and a success screen. The form collects personal details, preferences and multiple-choice answers, uses Bootstrap's floating-label inputs in a responsive two-column layout, and ends on a confirmation page that returns to the form automatically after five seconds. It is a front-end exercise: data is not submitted to or stored on a server.

## Form fields

- **Name**, **birth date**, **nationality**, **phone** and **address**.
- **Sex** select: Masculine, Feminine, Prefer not to answer.
- **Favorite team** select with 20 Brazilian football clubs.
- **Marital status** radio group: single, married, divorced, widowed.
- **Movie genres** checkboxes: action, adventure, horror, comedy, romance, drama, science fiction, fantasy and thriller.

## Features

- Bootstrap 5.3.8 floating labels and responsive grid (`col-md-6`, `col-md-12`).
- Native browser validation through `required` on text, date, tel and select fields.
- Separate **Enviar** (submit) and **Deletar** (reset) actions; submit uses `formaction="enviou.html"` with the GET method.
- **Confirmation page** (`enviou.html`) with an "Enviado com sucesso" message.
- Automatic return to the form after five seconds, implemented twice: a `<meta http-equiv="refresh">` and a `setTimeout` calling `history.back()`.
- Custom theme: Poppins font, cream background `#F2EDDC` and a light rounded container.
- Bootstrap and Google Fonts loaded from CDNs, so the intended look requires an internet connection.

## Tech stack

HTML5, CSS3, Bootstrap 5.3.8 (CDN, with SRI), Google Fonts Poppins and a small inline JavaScript snippet on the confirmation page.

## Project structure

```text
formulario-cadastro/
├── index.html       # Registration form
├── enviou.html      # Success / confirmation page
└── css/
    ├── estilo.css   # Form page styles
    └── enviou.css   # Confirmation page styles
```

## Getting started

No build or server is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/Wendelljca/formulario-cadastro.git
   ```

2. Open `index.html` in a browser, fill in the fields and submit the form.

## Notes and limitations

- There is no backend: the GET request only navigates to `enviou.html`; the values are not persisted, e-mailed or validated on a server.
- The `required` attribute is repeated on every radio in the marital-status group; in HTML it is enough to mark one radio per group.
- The movie checkboxes use the class `required`, but not the actual `required` attribute, so they are optional.
- The confirmation page tries to go back automatically (meta refresh plus script); depending on the browser history, one of the two mechanisms may win.
- Because the method is GET and the submit button overrides the action with `formaction`, the field values appear in the URL of the confirmation page.

## Course context

Course project (October 2025) with a simulated client brief, focused on Bootstrap forms, floating labels and native validation.

---

## Português

### Visão geral

O projeto contém um formulário completo de cadastro e uma tela de sucesso. O formulário coleta dados pessoais, preferências e respostas de múltipla escolha, usa os campos com rótulo flutuante do Bootstrap em um layout responsivo de duas colunas e termina em uma página de confirmação que volta automaticamente ao formulário após cinco segundos. É um exercício de front-end: os dados não são enviados nem armazenados em um servidor.

### Campos do formulário

- **Nome**, **data de nascimento**, **nacionalidade**, **telefone** e **endereço**.
- **Sexo**: masculino, feminino ou prefiro não responder.
- **Time preferido**: seleção com 20 clubes do futebol brasileiro.
- **Estado civil**: solteiro, casado, divorciado ou viúvo.
- **Tipos de filmes**: ação, aventura, terror, comédia, romance, drama, ficção científica, fantasia e suspense.

### Funcionalidades

- Rótulos flutuantes e grade responsiva do Bootstrap 5.3.8 (`col-md-6`, `col-md-12`).
- Validação nativa do navegador com `required` nos campos de texto, data, telefone e selects.
- Ações separadas de **Enviar** e **Deletar** (reset); o envio usa `formaction="enviou.html"` com o método GET.
- **Página de confirmação** (`enviou.html`) com a mensagem "Enviado com sucesso".
- Retorno automático ao formulário após cinco segundos, implementado de duas formas: `<meta http-equiv="refresh">` e `setTimeout` com `history.back()`.
- Tema próprio: fonte Poppins, fundo creme `#F2EDDC` e container claro com cantos arredondados.
- Bootstrap e Google Fonts vêm de CDN, então o visual previsto exige conexão com a internet.

### Tecnologias

HTML5, CSS3, Bootstrap 5.3.8 (CDN, com SRI), Google Fonts Poppins e um pequeno trecho de JavaScript embutido na página de confirmação.

### Estrutura

```text
formulario-cadastro/
├── index.html       # Formulário de cadastro
├── enviou.html      # Página de confirmação
└── css/
    ├── estilo.css   # Estilos da página do formulário
    └── enviou.css   # Estilos da página de confirmação
```

### Como executar

Não precisa de build nem de servidor.

1. Clone o repositório:

   ```bash
   git clone https://github.com/Wendelljca/formulario-cadastro.git
   ```

2. Abra `index.html` no navegador, preencha os campos e envie o formulário.

### Observações e limitações

- Não há backend: a requisição GET apenas navega para `enviou.html`; os valores não são persistidos, enviados por e-mail nem validados no servidor.
- O atributo `required` está repetido em todos os radios do estado civil; em HTML basta marcar um radio por grupo.
- Os checkboxes de filmes usam a classe `required`, mas não o atributo `required`, então são opcionais.
- A página de confirmação tenta voltar automaticamente (meta refresh e script); dependendo do histórico do navegador, um dos dois mecanismos pode prevalecer.
- Como o método é GET e o botão de envio sobrescreve a ação com `formaction`, os valores dos campos aparecem na URL da página de confirmação.

### Contexto do projeto

Projeto de curso (outubro de 2025) com brief de cliente simulado, com foco em formulários Bootstrap, rótulos flutuantes e validação nativa.
