# Publicação com GitHub Pages

O Git Page Docs só escreve dados: `config.json`, `langs/`, `docs/` e `icon.svg`. O site que mostra esses dados é montado pelo GitHub Actions a partir do código do visualizador e servido pelo GitHub Pages.

Publicar com o CLI faz quatro coisas:

1. escreve o workflow `.github/workflows/gitpagedocs-pages.yml`;
2. faz commit desse workflow junto com a pasta de documentação;
3. envia o branch (push);
4. configura o GitHub Pages do repositório para ser construído pelo GitHub Actions.

A partir daí, cada push no branch publicado reconstrói o site.

Esta página também descreve a outra forma de distribuir o site: a pasta estática autônoma gerada com `--home`.

## Comandos que publicam

| Comando | O que faz |
| --- | --- |
| `gitpagedocs --push --owner <o> --repo <r> [--path <pasta>]` | Escreve o site e o publica sem perguntar se deve publicar. |
| `gitpagedocs` (num terminal) | Antes de escrever o site, e só com o repositório conhecido, pergunta `GitHub Publish Path (optional):` e `GitHub Publish (optional):`. A resposta padrão é não publicar. |
| `gitpagedocs deploy` · `gitpagedocs pages` · `gitpagedocs pages deploy` | Publica a documentação que já existe. Se o projeto não tiver nenhuma, escreve antes o site inicial. |
| `gitpagedocs document --push` | Escreve a documentação com IA e depois a publica. |
| `gitpagedocs ai` | Configura e escreve a documentação com IA. Antes de escrever, oferece a publicação. |
| `gitpagedocs pages actions` | Só configura o GitHub Pages para ser construído pelo GitHub Actions. Não escreve nem envia nada. |

Exemplos:

```bash
gitpagedocs deploy                                              # publica o que existe, pedindo confirmação
gitpagedocs --push --owner vidigal-code --repo energy-bill-ai-parser --path git-docs
npx @gitpagedocs/cli --push --owner your-user --repo your-repository --path docs
```

As opções `--owner`, `--repo`, `--path`, `--push` e `--output` são aceitas antes ou depois do comando. O comando termina com o código `0` quando fez o que foi pedido, `1` quando não conseguiu e `130` quando a pessoa cancelou uma pergunta.

## Visão geral do fluxo

```mermaid
flowchart TD
    A[Comando de publicação] --> B{Repositório conhecido?<br/>--owner/--repo ou origin}
    B -- não --> X1[Para: pede --owner e --repo]
    B -- sim --> C[Escolhe o caminho do site<br/>--path, publishPath ou pergunta]
    C --> D{Verificações prévias}
    D -- pasta dentro de outro repositório<br/>HEAD destacado<br/>origin diferente --> X2[Para antes de escrever qualquer coisa]
    D -- ok --> E[Escreve ou mantém a documentação]
    E --> F{Pasta tem .git?}
    F -- não --> G[Pergunta: git init?]
    F -- sim --> H[Escreve gitpagedocs-pages.yml]
    G --> H
    H --> I[git add + commit só dos caminhos publicados]
    I --> J[git push -u origin branch]
    J -- falha --> K[git pull --rebase --autostash<br/>e novo push]
    J -- ok --> L[gh api: Pages com build_type=workflow]
    K --> L
    L --> M[Mostra o endereço do site e o link de Actions]
    M --> N[GitHub Actions constrói e publica]
```

## Como o repositório é escolhido

A publicação precisa saber o dono (`owner`) e o nome (`repo`) do repositório no GitHub. A escolha segue esta ordem:

1. **Linha de comando.** `--owner` e `--repo` têm prioridade.
2. **Perguntas no terminal.** Se faltar algum dos dois, o CLI pergunta primeiro o dono e depois o repositório. Em `deploy` e `pages actions`, as perguntas são `GitHub owner:` e `GitHub repository:`. A resposta proposta vem do `origin` do clone, e Enter a aceita. Como a publicação não funciona sem repositório, uma resposta vazia é recusada com `A name is needed.` Já `ai` e `document --push` não perguntam: usam o `origin`.
3. **Sem terminal.** Isso vale em CI, em pipes, com `--no-interactive`/`--yes`/`-y` ou com `config.interactive: false`. Nesses casos, `--push`, `deploy` e `pages` completam o que faltar a partir do `origin` do clone. Já o `gitpagedocs` sem `--push` não lê o clone: o site só fica ligado a um repositório se `--owner` e `--repo` forem informados.

O `origin` só é aproveitado quando aponta para o GitHub. Os hosts aceitos são `github.com`, `www.github.com` e `ssh.github.com`, nas formas `https://github.com/dono/repo(.git)`, `ssh://git@github.com/dono/repo.git` e `git@github.com:dono/repo.git`.

Os nomes aceitos têm apenas letras, números, `.`, `_` e `-`. Qualquer outro valor é recusado:

```text
--owner "two words" is not a name GitHub accepts. Use letters, numbers, ".", "_" and "-".
```

Se nenhum repositório for encontrado, o comando para com esta mensagem:

```text
Publishing needs the GitHub owner and repository: pass "--owner <owner> --repo <repo>", or run it in a clone whose origin is on GitHub.
```

## O caminho do site e o endereço final

O caminho é a pasta do endereço sob a qual a documentação é servida. Ele vem, nesta ordem:

1. de `--path`;
2. num terminal, de uma pergunta, cuja resposta proposta é o valor configurado:
   - no `gitpagedocs`, a pergunta é `GitHub Publish Path (optional):`;
   - em `deploy`, a pergunta é `Folder of the site to publish under ("/" is its root):`;
3. sem terminal, da chave `publishPath` do `.gitpagedocsconfig`.

Regras do caminho:

- Barras no início e no fim são descartadas, e `\` vira `/`. Assim, ` /docs/ ` e `\docs` resultam em `docs`.
- Vazio ou `/` significa a raiz do site.
- O caminho é **uma única pasta**, feita de letras, números, `.`, `_` e `-`. `.` e `..` não são aceitos. `docs/api` e `my docs` são recusados com:

```text
Use one folder name of letters, numbers, ".", "_" and "-", such as "docs"; leave it empty for the root of the site.
```

O endereço do site é calculado a partir do dono (sempre em minúsculas), do repositório e do caminho:

| Repositório | Caminho | Endereço |
| --- | --- | --- |
| `Vidigal-code/git-page-docs-example` | vazio | `https://vidigal-code.github.io/git-page-docs-example/` |
| `Vidigal-code/git-page-docs-example` | `docs` | `https://vidigal-code.github.io/git-page-docs-example/docs/` |
| `Ada/ada.github.io` (repositório com o nome do dono) | vazio | `https://ada.github.io/` |
| `ada/Ada.GitHub.io` | `docs` | `https://ada.github.io/docs/` |
| `Ada/someone.github.io` (o `.github.io` de outro dono) | vazio | `https://ada.github.io/someone.github.io/` |

Num terminal, o endereço é mostrado como `Site address` antes da pergunta sobre publicar. O `deploy` pede confirmação com `Publish <pasta>/ to <endereço>?`. Cada versão da documentação também tem um endereço próprio, `/v/<versão>/`. Por exemplo:

```text
https://your-user.github.io/your-repository/docs/v/0.0.22/?lang=en
```

## Verificações antes de escrever

A publicação é verificada **antes** de qualquer arquivo ser escrito. A verificação é repetida logo antes do push, porque o clone pode ter mudado enquanto a documentação era escrita. O comando para, explicando o que fazer, nestes casos:

- **A pasta fica dentro de outro repositório git.** O GitHub só executa o workflow na raiz do repositório. A solução é publicar a partir da raiz e usar `--output <pasta>` para manter a documentação numa subpasta.
- **O clone não está em nenhum branch (HEAD destacado).** A solução é mudar para o branch de onde o site é publicado com `git switch <branch>`.
- **O `origin` não aponta para o GitHub.** O CLI sugere apontá-lo para o repositório indicado:
  ```bash
  git remote set-url origin https://github.com/<owner>/<repo>.git
  ```
- **O `origin` é outro repositório do GitHub.** A solução é publicar com o `--owner`/`--repo` do `origin` ou apontar o `origin` para o repositório indicado. A comparação ignora maiúsculas e minúsculas, como o próprio GitHub.

Outros comportamentos:

- Um clone **sem** `origin` recebe `https://github.com/<owner>/<repo>.git` como `origin` no momento do push.
- O `deploy` também para quando a pasta de documentação está no formato de uma versão anterior ou tem arquivos faltando. Nesse caso, o site deve ser escrito novamente com `gitpagedocs` antes de publicar.
- Se a pasta não for um repositório git, o CLI pergunta no terminal `This folder is not a git repository. Create one here (git init)?`, com "sim" como resposta padrão. Sem terminal, ou com a resposta "não", o comando para com: `run "git init" here, then publish again.`

## O workflow `gitpagedocs-pages.yml`

O CLI escreve `.github/workflows/gitpagedocs-pages.yml` com o nome `Deploy GitPageDocs`. O workflow:

- roda a cada push no **branch atual do clone**, além de poder ser disparado manualmente (`workflow_dispatch`);
- clona o código do visualizador (`Vidigal-code/git-page-docs`) em `.gitpagedocs-runtime`;
- copia para dentro desse clone a pasta de documentação e a de layouts do projeto;
- constrói o site estático com Next.js e o publica no Pages.

Os passos do job `build`, que roda em `ubuntu-latest`, são:

| Passo | Ação |
| --- | --- |
| `Checkout target repository` | `actions/checkout@v4` |
| `Setup Node` | `actions/setup-node@v4` com `node-version: "24"` |
| `Setup Pages` | `actions/configure-pages@v5` com `enablement: true` |
| `Prepare runtime source` | `git clone --depth 1` do visualizador. Copia a pasta de layouts e a de documentação sobre `gitpagelayouts` e `gitpagedocs` do clone e escolhe o ícone. |
| `Setup pnpm` | `pnpm/action-setup@v4`, lendo `.gitpagedocs-runtime/package.json` |
| `Install runtime dependencies` | `pnpm install --frozen-lockfile` |
| `Build static site with target repository path` | `pnpm exec next build frontend && mv frontend/out out` |
| `Add .nojekyll` | cria `out/.nojekyll` |
| `Upload artifact` | `actions/upload-pages-artifact@v3` com `./.gitpagedocs-runtime/out` |

Em seguida, o job `deploy` usa `actions/deploy-pages@v4`, com `timeout: 900000`, `error_count: 30` e `reporting_interval: 10000`. Ele roda no ambiente `github-pages`.

Configurações globais do workflow:

- **Permissões:** `contents: read`, `pages: write` e `id-token: write`.
- **Concorrência:** grupo `pages`, sem cancelar execuções em andamento.
- **Variáveis do job:** `GITHUB_ACTIONS: "true"` e `GITHUB_REPOSITORY`. A variável `GITPAGEDOCS_REPOSITORY_SEARCH` só é verdadeira no próprio repositório `Vidigal-code/git-page-docs`. Em qualquer outro projeto, a página inicial do site é a documentação desse projeto, e não a busca de repositórios.

### Com um caminho (`--path`)

Quando há caminho, a construção recebe `GITPAGEDOCS_PATH`. Depois, dois passos movem o resultado para a subpasta e redirecionam a raiz. Trecho gerado para `--path docs`:

```yaml
      - name: Build static site with target repository path
        run: pnpm exec next build frontend && mv frontend/out out
        working-directory: .gitpagedocs-runtime
        env:
          GITPAGEDOCS_PATH: "docs"

      - name: Relocate output to custom docs path
        run: |
          mkdir -p .gitpagedocs-runtime/out_new/docs
          mv .gitpagedocs-runtime/out/* .gitpagedocs-runtime/out_new/docs/
          rm -rf .gitpagedocs-runtime/out
          mv .gitpagedocs-runtime/out_new .gitpagedocs-runtime/out
          # GitHub Pages only looks for the page of an unknown address at the root of the site.
          cp .gitpagedocs-runtime/out/docs/404.html .gitpagedocs-runtime/out/404.html

      - name: Redirect site root to custom docs path
        run: printf '%s' '<!doctype html><meta http-equiv="refresh" content="0; url=./docs/"><title>Redirecting</title><a href="./docs/">Documentation</a>' > .gitpagedocs-runtime/out/index.html
```

O resultado é este:

- a raiz do site redireciona para `./docs/`;
- um endereço desconhecido mostra a página 404 do site.

Na construção, o caminho base do Next.js é `/<repo>` seguido de `/<caminho>`. No repositório `<owner>.github.io`, o caminho base é só `/<caminho>`, porque o Pages serve esse repositório na raiz do domínio.

### Pastas com outros nomes e ícone

- Se a documentação estiver numa pasta diferente de `gitpagedocs` e essa pasta não existir no push, o workflow falha com esta mensagem:
  ```text
  ::error::The documentation folder <pasta> was not found. Generate the documentation again if it was renamed.
  ```
- Se a pasta de layouts tiver nome diferente de `gitpagelayouts` e não existir, o workflow apenas avisa (`::warning::`) e usa os layouts oficiais.
- O ícone do site é procurado nesta ordem:
  1. `icon.svg` na raiz do projeto;
  2. `<pasta de documentação>/icon.svg`;
  3. o ícone padrão do visualizador.

### Quando já existe um workflow com esse nome

O arquivo é sempre reescrito. Se o conteúdo anterior era diferente, o CLI avisa e indica como recuperá-lo:

```text
  Replaced .github/workflows/gitpagedocs-pages.yml: "git log -p -- .github/workflows/gitpagedocs-pages.yml" shows what it said before.
```

Diferenças apenas de fim de linha (`\r\n` contra `\n`) não contam como substituição.

## Commit e push

O commit inclui **apenas** estes caminhos:

- a pasta de documentação (por padrão, `gitpagedocs`, ou a de `--output`);
- `.github/workflows/gitpagedocs-pages.yml`;
- `gitpagedocsconfig.json` e as outras formas desse arquivo, quando existem;
- a pasta de layouts (`gitpagelayouts`), quando existe.

Nada mais que a pessoa tenha alterado ou preparado com `git add` entra no commit. A sequência executada é esta:

```bash
git branch --show-current
git remote get-url origin            # se falhar: git remote add origin https://github.com/<owner>/<repo>.git
git -c core.safecrlf=false add -- gitpagedocs .github/workflows/gitpagedocs-pages.yml gitpagedocsconfig.json gitpagelayouts
git diff --cached --quiet -- <os mesmos caminhos>
git -c core.safecrlf=false commit --quiet -m "docs: publish the documentation site" -- <os mesmos caminhos>
git push -u origin main
```

Detalhes da sequência:

- `core.safecrlf=false` evita um aviso de conversão de fim de linha para cada um dos milhares de arquivos publicados.
- Se nada mudou, não há commit, mas o branch é enviado mesmo assim. A mensagem nesse caso é `Nothing new to commit: <branch> was pushed as it is.`
- Se o push for recusado, o que costuma significar que o remoto tem commits que o clone não tem, o CLI executa `git pull --rebase --autostash origin <branch>` e tenta o push uma segunda vez. O `--autostash` guarda e devolve alterações não commitadas de outros arquivos.
- Os programas recebem os argumentos como uma lista, nunca como uma linha de shell. `git` e `gh` são localizados no `PATH` antes da execução.

## Configuração do GitHub Pages

Depois do push, o CLI usa o GitHub CLI (`gh`) para que o Pages seja construído pelo GitHub Actions. O formato da requisição muda conforme o repositório já tenha ou não o Pages ativado, por isso o CLI tenta cada forma até uma ser aceita:

```bash
gh api -X PUT  repos/<owner>/<repo>/pages -f build_type=workflow
gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow
gh api -X POST repos/<owner>/<repo>/pages -f "source[branch]=<branch>" -f "source[path]=/"
gh api -X PUT  repos/<owner>/<repo>/pages -f "source[branch]=<branch>" -f "source[path]=/" -f build_type=workflow
```

Para isso, o `gh` precisa estar instalado e autenticado. Se faltar, a publicação **não** para: o CLI mostra um aviso com o que fazer manualmente.

Para refazer só essa etapa, use:

```bash
gitpagedocs pages actions
```

Esse comando pergunta `Set GitHub Pages of <owner>/<repo> to be built by GitHub Actions?` e usa o branch atual. Se der certo, mostra `GitHub Pages is set to be built by GitHub Actions.` Se não der, termina com erro e a orientação correspondente.

## O que o comando mostra

Exemplo de saída de uma publicação:

```text
  Publishing gitpagedocs/ to vidigal-code/energy-bill-ai-parser.
  Committed and pushed to main.
  Site: https://vidigal-code.github.io/energy-bill-ai-parser/git-docs/
  GitHub builds it in a few minutes: https://github.com/vidigal-code/energy-bill-ai-parser/actions
```

Com `config.logging` ativo, o log do dia registra `site published` com o repositório, o branch, o endereço e se houve commit.

## Quando a publicação falha

Antes de publicar, `gitpagedocs doctor` confere os pré-requisitos:

- `git` é obrigatório, e a sua falta reprova a verificação;
- `gh` é opcional e só é necessário para configurar o Pages.

| Sintoma | Causa | O que fazer |
| --- | --- | --- |
| `Publishing needs the GitHub owner and repository...` | O repositório não foi informado e o `origin` não está no GitHub. | Passar `--owner` e `--repo`, ou rodar num clone cujo `origin` está no GitHub. |
| `This folder is inside the git repository ...` | O comando foi rodado numa subpasta de um repositório. | Rodar na raiz do repositório e usar `--output <pasta>`. |
| `This clone is on no branch (detached HEAD)...` | HEAD destacado. | `git switch <branch>` e publicar de novo. |
| `The origin of this clone is ...` | O `origin` aponta para outro lugar. | Usar o `--owner`/`--repo` do `origin` ou `git remote set-url origin https://github.com/<owner>/<repo>.git`. |
| `This folder is not a git repository...` | Não há `.git` e ninguém autorizou o `git init`. | `git init` e publicar de novo. |
| `The documentation was committed, but "<branch>" could not be pushed...` | O push falhou também depois do `pull --rebase`. | Ler o que o git imprimiu, corrigir (conflito, credenciais, permissão) e rodar `git push -u origin <branch>`. O commit já está feito. |
| `GitHub Pages was not set up, because the GitHub CLI (gh) is not installed...` | O `gh` não está instalado. | Abrir `https://github.com/<owner>/<repo>/settings/pages` e escolher **GitHub Actions** como fonte. Depois, executar o workflow de novo em `https://github.com/<owner>/<repo>/actions`. |
| `GitHub refused to set up GitHub Pages for this account...` | A conta não tem permissão para a API do Pages. | A mesma correção manual da linha anterior. |
| Primeira execução do workflow com falha | O Pages ainda não estava configurado para Actions quando o push disparou o workflow. | Depois de configurar o Pages, executar o workflow de novo pela aba Actions (`workflow_dispatch`). |
| `::error::The documentation folder ... was not found` no Actions | A pasta de documentação foi renomeada ou não foi enviada. | Gerar a documentação de novo e publicar. |
| `deploy` diz que o site não consegue mostrar o que a pasta contém | A documentação está num formato antigo ou tem arquivos faltando. | Rodar `gitpagedocs` para reescrever o site e então publicar. |

## Distribuição autônoma com `--home`

`gitpagedocs --home` constrói **o próprio site**, já com sua página inicial, como arquivos estáticos que qualquer servidor pode servir. Junto com o site, gera um `Dockerfile` e um `README.md`.

O pacote publicado do CLI não inclui o visualizador Next.js. Por isso, o comando só roda num checkout de `https://github.com/Vidigal-code/git-page-docs` com as dependências instaladas. Fora dele, para com:

```text
--home builds the site from its source: run it in a checkout of https://github.com/Vidigal-code/git-page-docs (there is no frontend/ here).
```

```bash
npx @gitpagedocs/cli --home
cd gitpagedocshome
npx serve .
```

No checkout, o script `pnpm run gitpagedocs:home` executa o mesmo comando (`node cli/index.mjs --home`).

### Opções

| Opção | Efeito |
| --- | --- |
| `--output <pasta>` | Pasta de saída dentro do projeto. O padrão é `gitpagedocshome`. A pasta do projeto (`.`) não é aceita. |
| `--path <caminho>` | Caminho sob o qual o site será servido. Aceita uma ou mais pastas feitas de letras, números, `.`, `_` e `-`. |
| `--search true\|false` | `true` faz da página inicial a busca de repositórios. `false`, o padrão, faz dela a documentação. |

### O que acontece

1. **A pasta de saída é esvaziada.** Se ela contiver arquivos que não sejam de uma geração anterior, reconhecida pelo `README.md` que começa com `# GitPageDocs Home`, a regra é esta:
   - num terminal, o CLI pergunta se deve substituir tudo, a menos que `config.overwrite` seja `true`;
   - sem terminal, o comando para, a menos que `config.overwrite` seja `true` (`gitpagedocs config set config.overwrite true`).
2. **O site inicial é escrito** em `gitpagedocs/`, com os layouts oficiais. Uma documentação que já existe fica no lugar.
3. **O visualizador é construído** com `npx next build frontend`, com estas variáveis de ambiente:
   - `GITHUB_ACTIONS=true`;
   - `GITPAGEDOCS_REPOSITORY_SEARCH`, conforme `--search`;
   - `GITPAGEDOCS_BASE_PATH=/<caminho>`;
   - `GITPAGEDOCS_PATH=<caminho>`.

   Essa etapa leva alguns minutos. Se `frontend/out/` não existir ao final, o comando para.
4. **A pasta de saída é preenchida** com:
   - o conteúdo de `frontend/out/`;
   - uma cópia de `gitpagedocs/`;
   - `.env`, `Dockerfile`, `README.md` e `.nojekyll`.

O `.env` registra como o site foi construído:

```bash
# Git Page Docs: how this site was built.
# "true" turns the home that searches repositories on.
GITPAGEDOCS_REPOSITORY_SEARCH=false

# Path the site is served under, as in localhost:3000/git-page-docs.
# GITPAGEDOCS_PATH=git-page-docs
```

O `Dockerfile` serve os arquivos com nginx:

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Ao final, o CLI indica como servir o site:

```bash
cd gitpagedocshome && npx serve .
cd gitpagedocshome && docker build -t gitpagedocshome . && docker run -p 8080:80 gitpagedocshome
```
