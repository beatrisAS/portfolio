# Portfólio · Beatris Antunes Silva

Portfólio pessoal de **Beatris Antunes Silva**, com foco em **Análise de Dados e IA**. Reúne os projetos do GitHub, organizados por área, e liga cada um às experiências do currículo.

**Site:** https://beatrisantunes.vercel.app

## O que tem no site

- **Topo com foto e apresentação**, com botões para ver os projetos e baixar o currículo em PDF.
- **Métricas e gráfico** dos repositórios públicos por tema (Python, C# e .NET, SQL, Java, Web e PHP).
- **Projetos em destaque**, com descrição, resultados, tecnologias e link para o repositório:
  - Retentiva (previsão de churn com Python, Streamlit e CI)
  - Compre+ (modelagem dimensional em MySQL)
  - Análise de Vendas Regionais com SQL
  - Streaming de Filmes (4 desafios de análise de dados)
  - Laboratórios SQL
  - Contador de Acessos Serverless (AWS CDK e GitHub Actions)
  - ML3 Peças Automotivas (Projeto Integrador III da Univesp)
  - CogniVerse (plataforma infantil com acessibilidade)
- **Demais repositórios** agrupados por tema.
- **Currículo na página**, com experiências, formação, competências, cursos e certificados.
- **Ligação entre currículo e projetos:** cada experiência e cada competência filtra os projetos relacionados.
- **Visual moderno** em tons pastel, com cartões de vidro, fundo animado, efeitos ao rolar e modo claro e escuro automático.
- Layout responsivo, para celular e computador.

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo, sem frameworks nem etapa de build. Usa as fontes Bricolage Grotesque e IBM Plex Sans, do Google Fonts. A foto fica embutida no próprio `index.html`.

## Estrutura

```text
.
├── index.html                              # o portfólio completo
├── Curriculo_Beatris_Antunes_Silva.pdf     # currículo para download
└── README.md
```

## Como rodar localmente

Não precisa instalar nada. Baixe o repositório e abra o `index.html` no navegador.

Se preferir um servidor local:

```bash
python3 -m http.server 8000
```

Depois acesse http://localhost:8000.

## Como personalizar

Quase tudo fica no início do bloco `<script>` do `index.html`:

| O que mudar | Onde |
|---|---|
| Link do currículo em PDF | constante `RESUME_URL` |
| Projetos em destaque | lista `P` |
| Demais repositórios | lista `MORE` |
| Experiências profissionais | lista `JOBS` |
| Competências | lista `SK` |
| Gráfico de temas | lista `BARS` |
| Foto | atributo `src` da imagem dentro de `<div class="portrait">` |
| Cores | variáveis CSS no início de `<style>` (`--blue`, `--coral`, `--teal`, `--bg`) |

Para ligar um projeto a uma experiência, use a mesma chave (`gen`, `dataprev`, `fitec`, `central`, `aws`, `ml`, `univesp`, `etec`) no campo `k` do projeto e no campo `k` da experiência.

## Publicação

O site está publicado na **Vercel**, ligado a este repositório. Para atualizar:

1. Edite o `index.html` (ou troque o PDF do currículo).
2. Faça o commit e o push para a branch `main`.
3. A Vercel publica a nova versão sozinha, em cerca de um minuto.

### Outras formas de publicar

**GitHub Pages**

1. Crie o repositório público `beatrisAS.github.io`.
2. Envie o `index.html` e o PDF do currículo.
3. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.

**Vercel, do zero**

1. Entre na Vercel com a conta do GitHub.
2. Clique em **Add New → Project** e escolha este repositório.
3. Clique em **Deploy**. Não precisa configurar nada.

## Contato

- E-mail: beatrisantunes2012@gmail.com
- LinkedIn: https://www.linkedin.com/in/beatrisantunessilva
- GitHub: https://github.com/beatrisAS
