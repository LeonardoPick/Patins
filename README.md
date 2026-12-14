# Patins — Landing Page (Estrutura Inicial)

Repositório com a estrutura inicial e os ativos visuais de uma landing page temática de patins. Atualmente o projeto contém a configuração base de fontes, estilos globais e biblioteca de imagens e ícones, com o corpo da página (`<body>`) em fase inicial de desenvolvimento.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Documento HTML base com metadados, importação de `styles/index.css` e carregamento das fontes Google Fonts (`Inter`, `Montserrat` e `Syne`). O `<body>` ainda não possui marcação implementada. |
| `styles/index.css` | Ponto de entrada CSS que importa a folha de estilos global. |
| `styles/global.css` | Reset CSS inicial e variáveis de paleta de cores e tipografia do projeto. |
| `assets/hero/` | Elementos visuais da seção principal (`patins-image.png`, `Ellipse.svg`, `stars-1.svg` e `stars-2.svg`). |
| `assets/icons/` | Ícones vetoriais de ações e redes sociais (`shopping-bag.svg`, `play.svg`, `facebook.svg`, `instagram.svg`, `tiktok.svg` e `youtube.svg`). |
| `assets/images/` | Galeria de imagens preparadas para o layout (`image 01.png` a `image 04.png`). |

## Tecnologias Utilizadas

- HTML5
- CSS3
- Google Fonts (`Inter`, `Montserrat`, `Syne`)

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/Patins.git
```

2. Abra o arquivo `index.html` no navegador ou utilize um servidor HTTP local após implementar o conteúdo no `<body>`:

```bash
python -m http.server 8080
```
