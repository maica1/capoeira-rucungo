# Capoeira Rucungo — Hugo

Site institucional estático do Capoeira Rucungo, construído com Hugo, sem dependências de tema externo.

## Requisitos
- Hugo Extended 0.139.4 ou superior

## Desenvolvimento local
```bash
hugo server -D
```
Abra http://localhost:1313.

## Build
```bash
hugo --minify
```

## GitHub Pages
1. Em Settings → Pages, selecione GitHub Actions como origem.
2. Faça push na branch main.
3. O workflow em .github/workflows/deploy.yml fará build e publicação.

## Conteúdo
- content/: páginas editáveis em Markdown.
- layouts/: templates HTML do Hugo.
- assets/css/main.css: identidade visual e responsividade.
- static/images/: fotografias oficiais.

Revise os textos históricos e adicione os dados oficiais do grupo antes da divulgação.
