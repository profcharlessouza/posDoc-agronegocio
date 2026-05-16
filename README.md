# Redes Políticas do Agronegócio Brasileiro

**Pós-Doutorado FAPESP** · IEA-USP · Charles Araujo de Souza  
Supervisora: Prof.ª Dr.ª Lourdes Sola  
Proc. vinculado: 2019/15841-7 · 30 meses · 2026–2028

🌐 **Site:** https://SEU_USUARIO.github.io/posDoc-agronegocio

---

## Estrutura do projeto

```
posDoc-agronegocio/
├── _quarto.yml              # configuração do site
├── index.qmd                # página inicial com progresso
├── references.bib           # referências em ABNT
├── assets/
│   └── custom.scss          # tema visual
├── projeto/
│   ├── resumo.qmd
│   ├── hipoteses.qmd        # ← atualizar status H1–H5
│   └── metodologia.qmd
├── progresso/
│   ├── cronograma.qmd       # ← atualizar status dos trimestres
│   ├── diario.qmd
│   ├── dados.qmd            # ← adicionar redes quando prontas
│   └── entradas/            # ← adicionar entradas do diário
│       └── 2026-05-16-inicio.qmd
├── publicacoes/
│   └── index.qmd            # ← atualizar status dos artigos
├── grupo.qmd
└── .github/workflows/
    └── publish.yml          # deploy automático no GitHub Pages
```

## Instalação e uso local

### Pré-requisitos

- [R ≥ 4.4](https://cran.r-project.org/)
- [Quarto ≥ 1.5](https://quarto.org/docs/get-started/)
- RStudio (recomendado) ou VS Code com extensão Quarto

### Pacotes R necessários

```r
install.packages(c(
  "knitr", "rmarkdown", "kableExtra",
  "dplyr", "ggplot2",
  "igraph", "multinet", "btergm", "sna", "wnominate",
  "electionsBR", "congressbr", "sidrar"
))
```

### Renderizar localmente

```bash
# No terminal, na raiz do projeto:
quarto preview   # servidor local com hot-reload
quarto render    # gerar o site completo em docs/
```

## Publicação no GitHub Pages

### Primeiro deploy (fazer uma vez)

1. Crie um repositório público no GitHub chamado `posDoc-agronegocio`
2. Em **Settings → Pages**, defina:
   - Source: **GitHub Actions**
3. Substitua `SEU_USUARIO` pelo seu usuário do GitHub em:
   - `_quarto.yml` (linha `repo-url`)
   - `grupo.qmd` (links GitHub e Lattes)
   - Este `README.md`
4. Faça commit e push — o GitHub Actions publica automaticamente

### Deploys subsequentes

Qualquer `git push` na branch `main` dispara o deploy automaticamente.

## Rotina de atualização

| Frequência | O que atualizar |
|------------|----------------|
| **Semanal** | Adicionar entrada em `progresso/entradas/YYYY-MM-DD-titulo.qmd` |
| **Mensal** | Atualizar `concluidas` em `index.qmd` · Status trimestres em `cronograma.qmd` |
| **Por fase** | Status das hipóteses em `hipoteses.qmd` · Status das bases em `dados.qmd` |
| **Por artigo** | Status em `publicacoes/index.qmd` |

## Licença

O código deste site está sob licença MIT.  
Os dados de pesquisa serão publicados sob CC-BY no OSF/Zenodo (mês 24).
