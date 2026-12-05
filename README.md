# Ford Enter | Desafio 05: Projeto Portal Ford com JavaScript Interativo

Portal completo da Ford com navegação dinâmica, interatividade e comparação de veículos, simulando uma vitrine digital automotiva.

> **Contexto:** Ford <Enter> — curso de Programação Front-end da Ford em parceria com o SENAI CIMATEC
> **Demo / site:** https://erickrochanascimento.github.io/JAVASCRIPT-SPRINT5/

## Sobre

Este projeto foi desenvolvido como parte do Ford <Enter> (curso de Programação Front-end da Ford em parceria com o SENAI CIMATEC).

O site apresenta um portal completo da Ford, com foco em navegação dinâmica, interatividade e comparação de veículos — simulando um ambiente real de vitrine digital automotiva.

O projeto é composto por três páginas principais, integradas entre si e complementadas por scripts que adicionam funcionalidades dinâmicas, como carrossel automático de imagens, comparador de veículos e formulário validado por JavaScript.

## Funcionalidades

| Funcionalidade | Descrição | Status | Arquivo(s) |
| :--- | :--- | :--- | :--- |
| Página Inicial (Home) | Exibe o carrossel de imagens com botões de navegação e títulos clicáveis. | Completa | `index.html`, `carousel.js` |
| Página Lançamento | Mostra os modelos da Ford com vídeo promocional e opção de comparar dois veículos simultaneamente. | Completa | `lancamento.html`, `compare.js` |
| Página de Contato | Contém formulário com validação de campos e mensagem de confirmação após envio. | Completa | `contato.html`, `form.js` |
| Design Responsivo | Layout ajustável a diferentes resoluções de tela (desktop, tablet e mobile). | Completo | `style.css`, `form.css`, `lancamento.css` |
| Interatividade com JavaScript | Carrossel automático, botões de navegação e comparação dinâmica de veículos. | Completo | `carousel.js`, `compare.js`, `form.js` |
| Rodapé Social | Ícones e links para redes sociais (Facebook, YouTube, Instagram). | Completo | Todos |

## Tecnologias

- HTML5: estruturação semântica das páginas
- CSS3: estilização, layout e responsividade
- JavaScript: funcionalidades dinâmicas e interativas
- Google Fonts e Material Icons: ícones e tipografia moderna
- YouTube Embed: integração de vídeo promocional

## Pré-requisitos

- Nenhum — basta abrir no navegador

## Como rodar / visualizar

Acesse a demo online em https://erickrochanascimento.github.io/JAVASCRIPT-SPRINT5/ ou abra o arquivo `index.html` no navegador.

## Estrutura

```
projeto-ford
│
├── index.html              # Página inicial (carrossel interativo)
├── lancamento.html         # Página de modelos e comparação de veículos
├── contato.html            # Página de formulário de contato
│
├── js/
│   ├── carousel.js         # Lógica do carrossel de imagens
│   ├── compare.js          # Comparador de veículos
│   └── form.js             # Processamento e validação do formulário
│
├── css/
│   ├── style.css
│   ├── lancamento.css
│   └── form.css
│
└── img/
    ├── logo-ford-256.png
    ├── ford-96.png
    ├── imagem_1.jpg
    ├── imagem_2.jpg
    ├── imagem_3.jpg
    ├── XL Cabine.jpg
    ├── xls 2.2 diesel.jpg
    ├── storm.jpg
    ├── info.png
    ├── facebook-50.png
    ├── youtube-squared-50.png
    └── instagram-logo-50.png
```

## Aprendizados / Contexto acadêmico

Durante o desenvolvimento deste projeto foram aplicados e aprimorados conceitos fundamentais de Front-End:

- Estruturação semântica com HTML5.
- Organização modular de CSS e JavaScript.
- Manipulação de DOM e eventos em JavaScript.
- Criação de classes e métodos para controle dinâmico de conteúdo.
- Uso de `setInterval`, `addEventListener` e métodos estáticos de classe.
- Comparação de objetos e atualização de conteúdo dinâmico via DOM.
- Integração de mídia externa (vídeos, ícones e imagens).

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
