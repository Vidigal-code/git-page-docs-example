# Temas, layouts e fundos animados

Um **tema** define a aparência de um site Git Page Docs: a paleta de cores, a tipografia, o estilo dos componentes (cabeçalho, rodapé, cartões, botões, seletores) e, quando houver, um fundo animado. Cada tema é descrito por um **layout**, que é uma entrada do catálogo com um arquivo JSON completo, o *template*. O visitante troca de tema pelo seletor de temas. O autor do site escolhe o tema padrão e pode trocar a origem dos layouts ou ajustar os fundos sem escrever JavaScript.

Esta página cobre quatro assuntos:

- o catálogo de temas;
- de onde o visualizador lê os layouts;
- como o catálogo oficial é escrito e gerado com `pnpm run layouts:sync`;
- como personalizar os fundos animados com `site.backgroundEffects`.

## O catálogo de 254 temas

O catálogo oficial tem **254 temas**:

| Grupo | Quantidade | Exemplos de id |
| --- | --- | --- |
| Temas originais | 64 | `aurora-dark`, `github-light`, `matrix-dark`, `vscode-dark`, `midnight-dark`, `sakura-light` |
| Fundos animados independentes (um só modo) | 20 | `matrix-rain-dark` (Matrix Rain) |
| Famílias com paralaxe, em versão escura e clara | 85 famílias (170 entradas) | `aurora-borealis-dark` / `aurora-borealis-light`, `firefly-grove-dark` / `firefly-grove-light`, `ocean-depths-dark` / `ocean-depths-light` |

Os 20 independentes e as 170 entradas das famílias somam os **190 temas animados**. As 40 últimas famílias formam a coleção Horizon. Entre as 25 famílias inspiradas em 2027 estão Opaline Fog, Chrome Ripple, Mycelium Threads, Warm Clay e Velvet Spectrum.

Os temas que já existiam mantêm suas paletas e componentes. Matrix Dark e Matrix Light, por exemplo, continuam iguais; o tema **Matrix Rain** é o que mostra letras caindo.

As partículas usam a Web Animations API nativa do navegador, e a paralaxe das camadas usa Motion. Nenhuma outra dependência é carregada em tempo de execução.

Em todos os 254 temas, o texto, os links, o texto secundário e o código em linha do Markdown têm contraste de pelo menos 4.5:1. Dois tokens são calculados a partir da paleta de cada layout, sem que o tema precise declará-los:

- `--primary-foreground`: a cor do texto sobre botões na cor primária;
- `--color-scheme`: o esquema claro ou escuro dos controles nativos.

O índice completo, com o id, o nome, o modo, o par e a descrição de cada layout, fica em `gitpagelayouts/README.md`. Cada layout tem uma página própria em `gitpagelayouts/docs/<id>.md`, com cores, tipografia e o fundo animado editável.

### Pares claro/escuro

Um tema faz par com outro quando as duas entradas do catálogo têm:

- `supportsLightAndDarkModes: true`;
- a mesma `supportsLightAndDarkModesReference` (por exemplo `aurora-1`, ou `aurora-borealis` nas famílias animadas);
- valores de `mode` diferentes (`dark` e `light`).

O controle claro/escuro do site troca de modo dentro do par: de `aurora-borealis-dark` para `aurora-borealis-light`, e de volta. Os ids das famílias terminam em `-dark` ou `-light`. Um tema independente (`supportsLightAndDarkModes: false`) tem um único modo e nunca é pareado ou substituído automaticamente.

Nas famílias animadas, os dois modos compartilham a composição do fundo e a semente determinística. O modo claro tem paleta própria e efeitos mais suaves. A paralaxe do ponteiro e a da rolagem vêm ligadas nos dois modos.

## Escolher o tema de um site

O tema padrão é definido em `site.defaultTheme`, no `gitpagedocs/config.json`:

```json
{ "site": { "defaultTheme": "aurora-borealis-dark" } }
```

Qualquer tema pode ser visto em qualquer site Git Page Docs pelo parâmetro `theme` da URL:

```text
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?lang=en&theme=aurora-dark
```

O parâmetro `modetheme` (`dark` ou `light`) é a forma antiga de pedir um modo; quando os dois aparecem, `theme` tem precedência. O tema ativo aparece sempre na URL.

O navegador guarda em `localStorage` o tema e o modo em uso, mesmo os que vieram do endereço ou do padrão do site. Quando o endereço não diz qual tema usar, o tema inicial é decidido assim:

1. Se o endereço não pede um modo e o navegador guarda um tema que ainda existe no catálogo, esse tema é usado.
2. Caso contrário, é usado o tema do site no modo pedido pelo endereço. Sem modo no endereço, vale o modo guardado no navegador; sem ele, o modo configurado no site.

Uma mudança feita em outra aba é aplicada quando a aba volta a ser vista. Se o navegador bloqueia o armazenamento, nada é guardado e continuam valendo o endereço e a configuração.

A busca de repositórios leva o tema e o modo escolhidos para a documentação de destino quando o catálogo do destino tem esse tema. Se não tiver, valem o tema e o modo padrão do destino.

## De onde vêm os layouts

O CLI oferece duas estratégias de layout.

### Modo padrão: layouts oficiais

O comando abaixo gera o `gitpagedocs/config.json` com a origem oficial ativada:

```bash
npx @gitpagedocs/cli
```

Os layouts são lidos da pasta `gitpagelayouts/` do repositório oficial:

```text
https://github.com/Vidigal-code/git-page-docs/tree/main/gitpagelayouts
```

Use este modo para se concentrar apenas em escrever a documentação.

### Modo local: layouts no seu repositório

O comando abaixo escreve os layouts na raiz do projeto, ao lado de `gitpagedocs/`:

```bash
npx @gitpagedocs/cli --layoutconfig
```

O resultado é esta estrutura:

```text
gitpagelayouts/
  config.json
  templates/*.json
```

Em `--layoutconfig`:

- `--layouts-dir <folder>` troca o nome da pasta; o padrão é `gitpagelayouts`.
- O `gitpagedocs/config.json` gerado aponta para essa pasta em `layoutsConfigPath` e `layoutsConfigPathTemplates`, para que o visualizador a encontre diretamente, sem procurar.
- As URLs oficiais de layout ficam desativadas.

O modo local oferece os mesmos 254 temas do catálogo oficial, incluindo os 190 animados. Use-o para criar e manter templates próprios.

Se você copiar a pasta `gitpagelayouts/` à mão em vez de usar `--layoutconfig`, defina `site.layoutsConfigPathOfficial: false` e os caminhos locais correspondentes.

### Chaves de origem dos layouts

Estas chaves ficam no `gitpagedocs/config.json` (ou `config.js`, `.ts`, `.xml`, `.txt` ou `.ini`):

| Chave | Função |
| --- | --- |
| `layoutsConfigPathOfficial` | Liga (`true`) ou desliga (`false`) a origem oficial |
| `layoutsConfigPathOfficialUrl` | Índice usado como origem oficial no lugar do padrão |
| `layoutsConfigPathTemplatesOfficial` | Pasta oficial dos templates |
| `layoutsConfigPath` | Índice local dos layouts (`<pasta>/config.json`) |
| `layoutsConfigPathTemplates` | Pasta local dos templates (`<pasta>/templates`) |

A origem dos layouts é resolvida nesta ordem:

- Os layouts do próprio projeto vêm primeiro: a pasta indicada em `gitpagedocsconfig` ou, na falta dela, `gitpagelayouts/`.
- Com `layoutsConfigPathOfficial: true`, um projeto sem layouts próprios mostra os oficiais, ou os de `layoutsConfigPathOfficialUrl`.
- Com `layoutsConfigPathOfficial: false`, `layoutsConfigPath` é lido antes de `gitpagelayouts/`. Um projeto sem nenhum deles é informado como tendo os layouts ausentes.
- Quando um arquivo dos layouts do projeto falta ou está quebrado, nenhum deles é usado. Os layouts oficiais são exibidos e uma mensagem informa o nome do arquivo.

O servidor de desenvolvimento e o build mostram o `gitpagelayouts/` do checkout antes dos layouts oficiais. Assim, uma alteração no catálogo pode ser vista antes de ser publicada.

```mermaid
flowchart TD
  A[Visualizador carrega config.json] --> B{O projeto tem layouts próprios?<br/>pasta de gitpagedocsconfig ou gitpagelayouts/}
  B -- sim --> C{Algum arquivo falta ou está quebrado?}
  C -- não --> D[Usa os layouts do projeto]
  C -- sim --> E[Usa os layouts oficiais<br/>e mostra o nome do arquivo]
  B -- não --> F{layoutsConfigPathOfficial}
  F -- true --> G[Usa os oficiais ou<br/>layoutsConfigPathOfficialUrl]
  F -- false --> H{layoutsConfigPath existe?}
  H -- sim --> D
  H -- não --> I[Layouts informados como ausentes]
```

Quando o índice oficial carrega os valores compartilhados, as regras de paleta e os `overrides`, o visualizador monta cada template a partir desse único `config.json`, sem pedir um arquivo por layout. Os arquivos de `templates/` continuam existindo para visualizadores já publicados e para quem copia um template para alterá-lo.

## O que um template contém

Cada `templates/<id>.json` é um tema completo, com as chaves sempre na mesma ordem:

| Chave | Conteúdo |
| --- | --- |
| `id`, `name`, `author`, `version`, `mode`, `supportsLightAndDarkModes` | Identidade do layout |
| `colors` | `background`, `primary`, `secondary`, `text`, `textSecondary`, `cardBackground`, `cardBorder`, `error`, `success` |
| `typography` | `fontFamily` e `fontSize` (`small`, `base`, `medium`, `large`, `xlarge`) |
| `components` | `header`, `footer`, `card`, `button`, `select`, `checkbox` |
| `animations` | `enableTypingEffect`, `enableGlow`, `transitionDuration` |
| `backgroundEffects` | Opcional, na raiz do template: o fundo animado (veja abaixo) |

O fundo animado fica em `backgroundEffects` na raiz do template, e não dentro de `animations`. Visualizadores antigos, sem suporte a fundos, continuam usando as cores e os componentes normais do template.

Por exemplo, a paleta de `aurora-dark` é esta:

```json
{ "background": "#070A14", "primary": "#7C3AED", "secondary": "#22D3EE", "text": "#E5E7EB", "textSecondary": "#B8C3D6", "cardBackground": "#101726", "cardBorder": "#334155", "error": "#FB7185", "success": "#34D399" }
```

## Escrever o catálogo oficial: `gitpagelayouts/source/`

Esta seção é para quem mantém o catálogo neste repositório. Toda a configuração dos layouts oficiais fica em `gitpagelayouts/source/`, dividida em arquivos pequenos:

| Arquivo | Conteúdo |
| --- | --- |
| `source/config.json` | Lista os demais arquivos em `extends` e guarda `fallbackLayoutIds`, a seleção mínima de reserva |
| `source/base.json` | Valores compartilhados (`shared`), padrões de cada modo (`modes`) e regras de paleta (`derived`) |
| `source/layouts/<família>.json` | Os layouts de uma família de temas: metadados do catálogo, cores e `overrides` opcionais |

Para adicionar uma família, crie o arquivo dela e inclua-o em `extends` de `source/config.json`, na posição que ela deve ocupar no catálogo.

### Como um template é montado

Cada template é montado a partir de camadas, nesta ordem de precedência (a última vence):

```text
shared  <  modes[<mode>]  <  derived  <  overrides
```

As regras de `derived` e os textos de `overrides` podem citar cores da paleta do layout:

- `{primary}` insere `colors.primary`;
- `{primary|0.5}` insere a mesma cor como `rgba(...)` com transparência 0.5.

Um token que não existe na paleta interrompe a geração com erro.

### `extends`: um layout que parte de outro

Um layout não repete o que outro já muda. Ele cita o outro pelo id em `extends`: primeiro valem os `overrides` do layout citado, e depois os próprios. As regras de junção são estas:

- grupos (objetos) são juntados chave por chave;
- em listas cujos itens têm `id`, como `layers`, um item é juntado com o item de mesmo `id`, e um item de `id` novo é acrescentado;
- qualquer outro valor é substituído.

Assim, o layout claro de uma família pode citar o escuro e escrever só a opacidade de cada camada. O fundo é desenhado com as cores da paleta clara. Esboço de uma entrada desse tipo (`<família>` e `<camada>` são marcadores):

```json
{ "id": "<família>-light", "mode": "light", "extends": "<família>-dark", "supportsLightAndDarkModes": true, "supportsLightAndDarkModesReference": "<família>", "colors": { "primary": "…", "secondary": "…" }, "overrides": { "backgroundEffects": { "layers": [{ "id": "<camada>", "opacity": 0.18 }] } } }
```

A geração interrompe com erro nestes casos:

- `extends` não é um texto;
- o layout citado não existe no catálogo;
- a cadeia de `extends` volta ao próprio layout;
- o `mode` não existe em `modes`.

## Gerar com `pnpm run layouts:sync`

Depois de editar qualquer arquivo de `gitpagelayouts/source/`, execute na raiz do monorepo:

```bash
pnpm run layouts:sync
```

O script (`tools/gen-gitpagelayouts.mjs`) faz quatro passos e registra cada um no terminal:

1. **Junta** os arquivos de `source/` em `gitpagelayouts/config.json`, o índice que todo site lê. Grupos e listas que cabem em uma linha de 120 caracteres ficam em uma linha só. Um layout que estende outro fica no índice como foi escrito.
2. **Expande** cada layout em `gitpagelayouts/templates/<id>.json`, no formato de template completo, que não mudou.
3. **Compila** os temas que têm fundo animado em `cli/data/animated-layouts.mjs`. Assim, a geração local do CLI oferece as mesmas paletas e fundos sem ler arquivos de fora do pacote. Não edite esse arquivo diretamente.
4. **Documenta** cada layout em `gitpagelayouts/docs/<id>.md`, remove páginas de layouts que não existem mais e reescreve o `gitpagelayouts/README.md`.

```mermaid
flowchart LR
  S1[source/config.json] --> J[layouts:sync]
  S2[source/base.json] --> J
  S3[source/layouts/&lt;família&gt;.json] --> J
  J --> I[gitpagelayouts/config.json]
  J --> T[gitpagelayouts/templates/&lt;id&gt;.json]
  J --> D[gitpagelayouts/docs/&lt;id&gt;.md + README.md]
  J --> C[cli/data/animated-layouts.mjs]
  I --> V[Visualizador: catálogo oficial]
  T --> V
  C --> L[CLI: --layoutconfig]
```

Um tema existente nunca ganha animação implicitamente: só tem fundo o layout cujos `overrides.backgroundEffects`, próprios ou herdados por `extends`, o definem.

## Fundos animados: `site.backgroundEffects`

Os fundos são configurados apenas em JSON. O template de um tema define o fundo dele em `backgroundEffects`. No `gitpagedocs/config.json`, `site.backgroundEffects` controla todos os fundos e ajusta temas específicos. Exemplo completo:

```json
{
  "site": {
    "defaultTheme": "matrix-rain-dark",
    "backgroundEffects": {
      "enabled": true,
      "overrides": { "animation": { "speed": 0.6 }, "parallax": { "enabled": false }, "accessibility": { "showPauseButton": true } },
      "themes": {
        "matrix-rain-dark": {
          "layers": [{ "id": "code", "kind": "matrix", "count": 12, "colors": ["#4ADE80", "#BEF264"], "opacity": 0.22, "size": { "min": 13, "max": 17 }, "duration": { "min": 20, "max": 36 }, "travel": { "x": 0, "y": 115 }, "characters": "0123456789ABCDEF", "rows": 16, "seed": 1049 }]
        }
      }
    },
    "icons": {
      "backgroundAnimationPause": { "reactIcon": true, "tag": "FiPause", "size": "22px", "colorDark": "currentColor", "colorLight": "currentColor" },
      "backgroundAnimationResume": { "reactIcon": true, "tag": "FiPlay", "size": "22px", "colorDark": "currentColor", "colorLight": "currentColor" }
    }
  }
}
```

Neste exemplo:

- a grade e as letras originais de Matrix Rain são trocadas por uma única camada de caracteres personalizada;
- os demais temas mantêm suas camadas e recebem só os ajustes globais de velocidade e paralaxe.

### Precedência

O fundo de um tema é resolvido em três etapas, e a última vence:

```text
template (backgroundEffects)  →  site.backgroundEffects.overrides  →  site.backgroundEffects.themes[themeId]
```

Objetos internos são mesclados. **`layers` substitui o array inteiro**, então inclua todas as camadas que quer manter.

Um ajuste em `themes` vale para um id exato. Se as duas variantes de uma família precisam do mesmo ajuste, configure os dois ids, como `aurora-borealis-dark` e `aurora-borealis-light`.

### Ligar, desligar e deixar estático

| Objetivo | Configuração |
| --- | --- |
| Desligar todos os fundos | `site.backgroundEffects.enabled: false` (um `enabled: true` de um tema não supera esta chave) |
| Desligar o fundo de um tema | `themes[themeId].enabled: false` |
| Fundo parado | `animation.enabled: false` e `parallax.enabled: false` |
| Movimento mais lento | `animation.speed` menor (é um multiplicador) |
| Remover uma camada | `count: 0` na camada |

Um tema sem `backgroundEffects` permanece estático. Para dar fundo a ele, informe nessas chaves um fundo habilitado com camadas válidas.

### Densidade em telas estreitas

`performance.mode` aceita `auto` ou `full` e segue a mesma precedência das demais chaves.

**`auto`** é o padrão dos presets. O fundo inteiro compartilha um limite de partículas visíveis: **8** em larguras a partir de 768 pixels CSS e **4** abaixo de 768. Antes disso, a contagem de cada camada é dividida por 2 (por 4 abaixo de 768). Toda camada não vazia mantém pelo menos uma partícula; com mais camadas do que o limite, esse mínimo prevalece. O restante é distribuído de forma determinística conforme a contagem de cada camada.

**`full`** mostra todas as partículas configuradas.

Um `layers` explícito sem modo de performance mantém as contagens com `full`. É por isso que a camada Matrix de 12 caracteres do exemplo aparece completa. Para que camadas personalizadas também se adaptem, escolha `auto` explicitamente:

```json
{ "site": { "backgroundEffects": { "overrides": { "performance": { "mode": "auto" } } } } }
```

O modo de performance não altera cores, formas, trajetórias, desfoque e brilho, velocidade nem semente.

As partículas omitidas por `auto` continuam montadas, mas ocultas. A animação nativa de uma partícula só é criada quando ela aparece pela primeira vez. Ao redimensionar a janela, as animações já criadas são pausadas e preservam a fase.

Os eventos de ponteiro, rolagem e redimensionamento compartilham no máximo uma atualização pendente por quadro de animação. Sem eventos, não há ciclo contínuo de consulta. O deslocamento pela rolagem é limitado a meia altura da janela.

A opção não garante uma taxa de quadros em todo dispositivo. Teste animação e rolagem na largura de tela pretendida.

### Pausa, movimento reduzido e aba oculta

O botão de pausar/retomar fica ao lado do cadeado de navegação no menu da documentação, inclusive na barra lateral recolhida e no menu móvel. Nas páginas de busca, ele fica no cabeçalho. Uma pausa manual continua valendo ao abrir ou fechar menus e ao trocar de tema, até o visitante escolher Retomar ou recarregar a página.

O botão aparece apenas quando todas estas condições valem:

- `accessibility.showPauseButton` está ligado. O padrão é `true`, explícito em todos os presets animados.
- O fundo tem animação ou paralaxe ligada.
- O sistema não pede movimento reduzido.

`site.backgroundEffects.overrides.accessibility.showPauseButton: false` esconde só o botão e não para a animação. Para desligar o efeito, use `site.backgroundEffects.enabled: false`.

A preferência por movimento reduzido vale mesmo com a animação ligada no JSON. `accessibility.reducedMotion` decide o que acontece nesse caso:

- `static` mantém a composição parada;
- `hide` oculta o fundo.

Com a aba oculta, o fundo também para.

Os ícones do botão vêm de `site.icons.backgroundAnimationPause` (padrão `FiPause`) e `site.icons.backgroundAnimationResume` (padrão `FiPlay`). Cada um aceita `reactIcon`, `tag`, `size`, `colorDark` e `colorLight`. Os padrões são ícone, `22px` e `currentColor`. Com `reactIcon: false`, aparece o texto localizado da ação, e o nome acessível é mantido.

### Campos do fundo e das camadas

| Campo | Significado e faixa aceita |
| --- | --- |
| `enabled`, `surface`, `opacity` | Liga o fundo; cor ou gradiente CSS da superfície; opacidade total de 0 a 1 |
| `animation.enabled`, `animation.speed` | Movimento automático; multiplicador de velocidade de 0.05 a 4 |
| `performance.mode` | `auto` adapta a densidade à largura da tela; `full` mostra todas as partículas |
| `parallax.enabled` | Profundidade pelo ponteiro e pela rolagem, independente do movimento automático |
| `parallax.pointer`, `parallax.scroll` | Deslocamento pelo ponteiro de 0 a 80 px; razão da rolagem de 0 a 0.3 |
| `accessibility.reducedMotion` | `static` ou `hide` |
| `accessibility.showPauseButton` | Mostra o botão de pausar/retomar |
| `layers[].id`, `kind` | Id único da camada; tipo `stars`, `streaks`, `matrix`, `orbs`, `grid` ou `waves` |
| `count`, `colors`, `opacity` | 0 a 80 elementos; até 8 cores CSS; opacidade da camada de 0 a 1 |
| `size.min/max`, `duration.min/max` | Tamanho em px (0.5 a 800); duração em segundos (2 a 120) |
| `travel.x/y`, `position.x/y` | Percurso em vw/vh (−200 a 200); deslocamento inicial em porcentagem (−100 a 100) |
| `blur`, `glow`, `rotation`, `depth` | Desfoque e brilho de 0 a 80 px; rotação de −360 a 360 graus; profundidade da paralaxe de 0 a 2 |
| `length` | Comprimento dos rastros (`streaks`) de 1 a 500 px |
| `characters`, `rows` | Alfabeto da camada `matrix`; 1 a 48 caracteres por coluna |
| `seed` | Inteiro de 0 a 2147483647, para repetir a mesma distribuição das partículas |

Os tipos de camada se comportam assim:

- `stars`, `streaks` e `matrix` atravessam a tela no percurso de `travel`;
- `orbs`, `grid` e `waves` oscilam ao redor da posição inicial.

### Limites e validação

- São usadas no máximo **8 camadas** e **200 elementos** configurados.
- Tipos ou ids inválidos e ids repetidos são ignorados.
- Números finitos fora da faixa são limitados ao extremo mais próximo, e números inválidos usam o padrão.
- Intervalos `min`/`max` invertidos são reordenados.
- Contagens, `rows` e sementes são convertidas em inteiros.
- Campos de texto perdem os espaços das pontas e são limitados a 2048 caracteres.
- As cores aceitam valores CSS como hexadecimal, `rgb(...)` ou `var(--primary)`. Uma lista ausente ou vazia usa `var(--primary)` e `var(--secondary)`, que acompanham a paleta ativa.
- Um fundo habilitado precisa de pelo menos uma camada válida. Quando `animation` ou `parallax` são omitidos nesse fundo, ficam ligados.

Em aparelhos modestos, prefira contagens menores, menos desfoque e movimento mais lento. Mantenha textos e controles legíveis sobre o fundo e deixe o botão de pausa disponível em fundos que se movem continuamente.

## Compatibilidade

- Configurações antigas e os 174 temas publicados antes dos novos presets continuam funcionando.
- O catálogo oficial e `npx @gitpagedocs/cli --layoutconfig` expõem os mesmos 254 temas.
- O formato dos templates em `templates/` não mudou com o catálogo dividido em `source/`.
- No CLI, a seleção de reserva é formada por `aurora-dark` e `aurora-light`.
