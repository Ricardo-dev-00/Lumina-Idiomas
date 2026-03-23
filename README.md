# E-learn

Landing page responsiva de uma plataforma de ensino online, desenvolvida com HTML5 e CSS3 puros, sem JavaScript.

## Visão Geral

Este projeto apresenta uma interface moderna, minimalista e colorida para uma plataforma de e-learning com foco em UI/UX. A página foi construída em abordagem mobile first e inclui navegação responsiva, hero section, blocos institucionais, cards de programas, newsletter e rodapé.

## Recursos

- Layout responsivo com Flexbox e Grid
- Menu hambúrguer em CSS puro para telas menores
- Estados visuais de foco mais fortes para acessibilidade por teclado
- Seções com cards e fotos reais
- Tipografia com Google Fonts
- Paleta pastel com roxo, amarelo e laranja
- Sombras suaves e cantos arredondados

## Estrutura

```text
page01/
├── index.html
├── styles.css
└── README.md
```

## Seções da Página

- Header com navegação e botão de cadastro
- Hero section com chamada principal e métricas
- Seção institucional com visão, missão e blocos de conteúdo
- Seção de programas educacionais
- Newsletter
- Footer com links sociais

## Tecnologias

- HTML5
- CSS3

## Como Executar

Como o projeto é estático, basta abrir o arquivo [index.html](index.html) no navegador.

Se preferir rodar com um servidor local simples no VS Code, você pode usar uma extensão como Live Server.

## Personalização

Os principais pontos de personalização estão em [styles.css](styles.css):

- cores e tokens visuais no seletor `:root`
- espaçamentos e larguras globais
- estilos de botões, cards e grids
- breakpoints para responsividade

Os conteúdos e textos da página estão em [index.html](index.html).

## Acessibilidade

O projeto inclui:

- navegação por teclado com foco visível
- imagens com texto alternativo
- formulário com rótulo acessível
- estrutura semântica com header, main, section e footer

## Observações

- As imagens da página são carregadas a partir do Unsplash
- A fonte Poppins é carregada via Google Fonts
- Para uso totalmente offline, recomenda-se baixar as imagens e hospedar a fonte localmente ou usar uma alternativa do sistema

## Próximos Passos Sugeridos

- mover imagens externas para uma pasta local do projeto
- adicionar favicon
- conectar o formulário da newsletter a um backend ou serviço de captura
- publicar a página em um host estático, como GitHub Pages, Netlify ou Vercel