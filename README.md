# Corrida do Legislativo — 2ª Edição

Landing page oficial do evento (site estático, sem build).

- **Data:** 22 de agosto
- **Categorias:** 3km ou 5km
- **Inscrição:** gratuita
- **Realização:** Câmara Municipal de Goianésia + Sistema OCB/GO

## Estrutura

```
index.html      página (mobile-first)
support.js      runtime de renderização
assets/         logos e ilustrações oficiais
22ago.png       arte da data
vercel.json     cache e headers
```

## Rodar localmente

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Subir no GitHub

```bash
git init
git add .
git commit -m "Landing page Corrida do Legislativo 2a edicao"
git branch -M main
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```

## Deploy no Vercel

1. vercel.com → **Add New… → Project** → importe o repositório.
2. **Framework Preset:** Other · **Build Command:** vazio · **Output Directory:** `./`
3. **Deploy.** Cada push na branch `main` publica automaticamente.

## Editar conteúdo

Textos, datas e links ficam direto no `index.html`. O botão "Inscreva-se grátis"
aponta hoje para `#inscricoes` — troque pelo link do formulário oficial quando estiver pronto
(3 ocorrências: menu, hero e barra fixa).
