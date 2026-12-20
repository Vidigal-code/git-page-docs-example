# Visão geral e primeiros passos

O Git Page Docs cria um site de documentação a partir dos arquivos de um repositório Git. Você mantém as páginas em Markdown, dentro do próprio projeto. A ferramenta organiza essas páginas por versão e idioma e publica o resultado com GitHub Pages.

O projeto tem duas partes principais:

- **O CLI `gitpagedocs`**, publicado no npm como `@gitpagedocs/cli`. Ele escreve a pasta `gitpagedocs/` do projeto, pode documentar o projeto com IA, publica o site com GitHub Pages e inicia o servidor MCP.
- **O visualizador**, um site Next.js que lê a pasta `gitpagedocs/` e a apresenta. Ele oferece documentação versionada e multilíngue, 254 temas, busca, chat de IA e outros recursos.

Esta página explica o que é gerado, o que você precisa instalar e como escrever e publicar o primeiro site.

## O que o CLI gera

O CLI escreve **apenas dados**: `config.json`, `langs/`, `docs/` e `icon.svg`, dentro da pasta `gitpagedocs/`. Ele **nunca** gera `index.html` nem `index.js`. Quem transforma esses dados em páginas é o visualizador. Ele é montado pelo workflow do GitHub Pages ou servido pelo site oficial.

Os arquivos de um site têm esta estrutura:

```text
gitpagedocs/
├── config.json                      # o site: nome, idiomas, layouts, versões
├── icon.svg
├── langs/                           # textos da interface em cada idioma (en.json, pt.json, es.json)
└── docs/versions/<version>/
    ├── config.json                  # rotas e menu da versão
    └── <idioma>/...                 # as páginas Markdown (e outros arquivos) de cada idioma
```

O `config.json` da raiz também pode ser escrito em outros formatos. O visualizador lê o primeiro arquivo que encontra, nesta ordem: `config.json`, `config.js`, `config.ts`, `config.xml`, `config.txt`, `config.ini`.

Com a opção `--layoutconfig`, o CLI também cria os layouts locais na raiz do repositório, ao lado de `gitpagedocs/`:

```text
gitpagelayouts/
  config.json
  templates/*.json
```

## Como as partes se encaixam

```mermaid
flowchart LR
    accTitle: Fluxo do Git Page Docs
    accDescr: O CLI escreve a pasta gitpagedocs, o push dispara o workflow de Pages, que monta o visualizador e publica o site.
    A[gitpagedocs CLI] -->|escreve| B[pasta gitpagedocs/<br/>config.json, langs/, docs/, icon.svg]
    A -.->|opcional: IA escreve as páginas| B
    B -->|commit e push| C[repositório no GitHub]
    C -->|dispara| D[.github/workflows/gitpagedocs-pages.yml]
    D -->|clona o runtime git-page-docs,<br/>injeta gitpagedocs/ e faz o build| E[site no GitHub Pages]
    C -->|lido pelo endereço| F[visualizador oficial<br/>vidigal-code.github.io/git-page-docs]
```

O site pode ser visto de duas formas:

1. **No visualizador oficial**, em `https://vidigal-code.github.io/git-page-docs/`. Ele busca repositórios e mostra a documentação em `/{owner}/{repo}/`.
2. **No seu próprio GitHub Pages**, montado pelo workflow que o CLI escreve no repositório. A documentação passa a funcionar sem depender do domínio oficial.

## Pré-requisitos

| Ferramenta | Para quê |
| --- | --- |
| **Node.js 22.12 ou mais novo** | Executar o CLI publicado e desenvolver o monorepo. O servidor MCP e o pacote `@gitpagedocs/tools` funcionam com Node.js 20+. |
| **npm / npx** | Instalar ou executar o CLI publicado. |
| **pnpm 10** (`packageManager: pnpm@10.33.2`) | Necessário apenas para desenvolver o monorepo. |
| **git** | Fazer commit e push durante a publicação. |
| **GitHub CLI (`gh`)**, opcional | Configurar o GitHub Pages para ser construído pelo GitHub Actions logo após o push. |

Para quem só quer documentar um projeto, Node.js e npm bastam.

## Instalação

Instale o CLI globalmente. O comando instalado é `gitpagedocs`:

```bash
npm install -g @gitpagedocs/cli   # instala o comando `gitpagedocs`
gitpagedocs                       # escreve o site do projeto atual, perguntando o que falta
```

Também é possível usar o CLI sem instalá-lo:

```bash
npx @gitpagedocs/cli
```

O npm esconde o que os scripts de instalação imprimem. Por isso, `npm install -g` não consegue fazer as perguntas da primeira execução. Você tem duas saídas:

- instalar com `--foreground-scripts`, para receber as perguntas logo na instalação;
- simplesmente executar `gitpagedocs` depois, e as perguntas aparecem nesse momento.

Para conferir o que o CLI precisa nesta máquina e neste projeto, use:

```bash
gitpagedocs doctor
```

## Escrever o primeiro site

Execute o comando dentro da pasta do projeto:

```bash
cd meu-projeto
gitpagedocs
```

Em um terminal, o comando pergunta em inglês tudo o que a linha de comando não informou:

```text
  Git Page Docs
  by Vidigal-code
  https://github.com/Vidigal-code/git-page-docs

◇  Layout source
│  Official layouts (remote)
◇  GitHub owner (optional):
│  Vidigal-code
◇  GitHub repo (optional):
│  git-page-docs-example
◇  GitHub IA (optional):
│  Anthropic (Claude)
◇  GitHub IA API-KEY (optional):
│  ▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪
◇  GitHub Publish Path (optional):
│  docs
◇  GitHub Publish (optional):
│  Yes
```

- **Respostas sugeridas.** Cada pergunta já começa com o que o CLI sabe, e Enter mantém esse valor. Ele aproveita o `origin` do clone, os layouts que o site já tem, e o provedor e o caminho da última execução.
- **Layout source.** O padrão recomendado são os layouts oficiais, carregados remotamente. A alternativa é gerar layouts locais no projeto.
- **Provedor de IA.** Se você escolher um provedor e informar a chave, o modelo escreve a documentação do projeto. Se escolher "No AI" ou deixar a chave vazia, o CLI escreve o **site inicial**: uma documentação de exemplo que mostra todos os tipos de página que o site renderiza. A chave é pedida com a digitação mascarada e **nunca é salva**.
- **Projeto que já tem documentação.** Se o site já consegue mostrar essa documentação, ela é mantida. A execução altera apenas os links e os layouts.
- **Publish Path.** É a pasta do endereço publicado. Com `docs`, o site fica em `https://<owner>.github.io/<repo>/docs/`. Com o campo vazio, fica em `https://<owner>.github.io/<repo>/`. O endereço aparece antes da pergunta sobre publicar.

Na primeira execução, o CLI também pergunta onde guardar o arquivo de configuração `.gitpagedocsconfig` e se você quer definir os padrões agora ou depois. Por padrão, o arquivo fica em `~/.gitpagedocs/.gitpagedocsconfig`. Para refazer essas perguntas, use:

```bash
gitpagedocs setup
```

### Sem perguntas

Use `-y` (ou `--yes` / `--no-interactive`) para que nada seja perguntado. O mesmo acontece sem um terminal, por exemplo em CI ou em um pipe. Nesse modo, o CLI usa as opções, a configuração e os valores padrão, e escreve o site inicial:

```bash
gitpagedocs -y --owner seu-usuario --repo seu-repositorio
```

### Com layouts locais

Por padrão, os layouts vêm do repositório oficial. Esse é o melhor caminho se você só quer escrever documentação. Para criar e manter templates próprios no seu repositório, use:

```bash
npx @gitpagedocs/cli --layoutconfig
```

## Escrever as páginas

Há duas formas de preencher o site com o conteúdo do seu projeto.

**1. Com IA.** O modelo planeja as páginas a partir das fontes do projeto, escreve cada página no primeiro idioma e a traduz para os outros:

```bash
gitpagedocs ai                 # pergunta o provedor, os idiomas, o que ler e onde escrever
gitpagedocs document           # escreve de novo com as configurações salvas
gitpagedocs provider           # lista os 14 provedores suportados
```

Para usar a IA sem terminal, o CLI lê a chave da variável de ambiente do provedor, como `OPENAI_API_KEY` ou `ANTHROPIC_API_KEY`.

**2. À mão.** Edite os arquivos Markdown em `gitpagedocs/docs/versions/<version>/` e as rotas e menus no `config.json` dessa versão.

Ao escrever o site de novo, o CLI preserva o que é seu: as configurações de `config.json`, os arquivos `langs/*.json`, o `icon.svg` e a pasta de layouts. Antes de substituir uma documentação existente, ele pergunta.

## Publicar com GitHub Pages

Com o repositório já no GitHub, um único comando escreve o site, cria o workflow, faz commit e push e configura o Pages:

```bash
npx @gitpagedocs/cli --push --owner seu-usuario --repo seu-repositorio
```

O site fica em `https://seu-usuario.github.io/seu-repositorio/`. Cada versão também ganha um endereço próprio, por exemplo `https://seu-usuario.github.io/seu-repositorio/v/0.0.22/?lang=en`.

Para servir o site em uma subpasta, acrescente `--path`:

```bash
npx @gitpagedocs/cli --push --owner seu-usuario --repo seu-repositorio --path docs
```

Nesse caso, o site fica em `https://seu-usuario.github.io/seu-repositorio/docs/`, e a raiz do site redireciona para lá.

Durante a publicação, o CLI faz o seguinte:

1. Escreve `.github/workflows/gitpagedocs-pages.yml`. O workflow é acionado pela branch atual.
2. Faz o commit da pasta de documentação com a mensagem `docs: publish the documentation site`. Nada mais que você tenha alterado ou preparado para commit entra nesse commit.
3. Faz push para `origin`.
4. Configura o GitHub Pages para ser construído pelo GitHub Actions, usando o GitHub CLI (`gh`).

A cada push, o workflow clona o runtime oficial do `git-page-docs`, injeta a sua pasta `gitpagedocs/`, faz o build e publica o resultado.

**Sem o `gh` instalado**, o comando informa onde escolher "GitHub Actions" nas configurações de Pages do repositório. Faça essa escolha e execute o workflow de novo, porque a execução disparada pelo push falha enquanto essa opção não está definida.

Para publicar de novo uma documentação que já existe, use:

```bash
gitpagedocs deploy
```

## Próximos passos

- **Linha de comando: comandos, opções e perguntas**: todos os comandos, as opções e os códigos de saída.
- **O arquivo .gitpagedocsconfig, chave por chave**: as configurações salvas do CLI.
- **Documentar um projeto com IA**: provedores, chaves, fontes lidas e limites.
- **Publicação com GitHub Pages**: detalhes do workflow e o que fazer quando a publicação falha.
- **A pasta gitpagedocs/: config.json, idiomas, versões e páginas**: o contrato completo da pasta gerada.
- **Conteúdo das páginas: Markdown, HTML, vídeo, áudio e outros contêineres**: tudo o que uma página pode mostrar.
