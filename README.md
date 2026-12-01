# usestyles
Userstyles amadores e extremamente vibecodeds (lide com seu preconceito sobre o vibecoding dando prum jumento)

## Styles

- `one-monokai-proxmox-pve.user.css` — One Monokai para Proxmox VE, limitado a `https://192.168.0.100:8006/`.
- `readwise-reader-prh.user.css` — tipografia da página de imprensa da Penguin Random House no Readwise Reader. Guia abaixo.
- `redacted-ember.user.css` — skin editorial para o redacted.sh (tema red_dark): Instrument Serif nos títulos, Urbanist na interface, JetBrains Mono nos números.

---

## Guia: Readwise Reader com tipografia PRH

Aplica ao painel de leitura do [Readwise Reader](https://read.readwise.io) (versão web) a tipografia da [página de imprensa de *The Technological Republic*](https://sites.prh.com/technologicalrepublicpressrelease): ITC Clearface e a escala de títulos da página, adaptada para leitura.

O estilo só cuida da tipografia. As cores ficam com o tema do Reader ou com outro estilo de cores; ele foi feito para conviver com um estilo de temas. Barra lateral, menus, destaques (*highlights*) e o menu **Aa** continuam funcionando.

### 1. Requisitos

- Extensão [Stylus](https://github.com/openstyles/stylus) (Chrome, Firefox, Edge). O estilo usa `@preprocessor less`, que o Stylus suporta nativamente.
- Só funciona na web (`read.readwise.io`). Os apps de desktop, iOS e Android não aceitam estilos de usuário.

### 2. Instalação

1. Com o Stylus instalado, abra o [arquivo bruto (*raw*)](https://raw.githubusercontent.com/angbandz/userstyles/main/readwise-reader-prh.user.css).
2. O Stylus abre a tela de instalação. Clique em **Instalar estilo**.
3. Recarregue o `read.readwise.io`.

O cabeçalho do estilo declara `@updateURL`, então o Stylus acha novas versões sozinho em **Verificar atualizações**.

Tamanho da fonte, largura da coluna e entrelinha continuam no menu **Aa** do Reader. Os títulos usam `em`, então acompanham o tamanho que você escolher lá.

### 3. O que o estilo faz

| Área | Regra |
| --- | --- |
| **Família tipográfica** | ITC Clearface embutida em base64 (`@font-face`, pesos 400, 700, 800 e 900, com itálicos). Não precisa instalar nada. Ordem de *fallback*: Clearface do sistema → Fraunces (Google Fonts) → Georgia. |
| **Título do documento** | Clearface Heavy, como o título da página da PRH. O tamanho continua o do Reader. |
| **Escala dos títulos no texto** | Medida na página da PRH (corpo de 23px, linhas de destaque de 40px e 32px) e convertida para `em`: h1 40/23 Regular, h2 32/23 Heavy, h3 26/23 Bold, h4–h6 do tamanho do corpo em Bold. Legendas e `small` a 0,8em. |
| **Código** | `pre`, `code`, `kbd` e `samp` mantêm a fonte monoespaçada do Reader. |

### 4. Histórico

- **1.2.0:** a escala de títulos foi refeita. A anterior vinha das variáveis `--theme_h*_font_size` do tema da PRH, que a página não usa, e deixava o h1 a quase 3× o corpo. Saíram o modo "preto no branco" e os links na cor do texto: as cores passaram para um estilo de temas à parte.
- **1.1.0:** preto puro sobre branco via *tokens* `--reading-text-*`.
- **1.0.0:** primeira versão.

### 5. Solução de problemas

| Sintoma | Verificação |
| --- | --- |
| Fonte não mudou | Veja se o estilo está ativo para `read.readwise.io` no ícone do Stylus. O Reader precisa estar na web, não no app. |
| Títulos ainda enormes | Confira se o Stylus atualizou para a 1.2.0 (**Verificar atualizações**) e recarregue com Ctrl/Cmd + Shift + R. |
| Parou de funcionar depois de uma atualização do Reader | O Readwise pode ter renomeado `#document-text-content` ou `#document-header`. Abra o DevTools (F12) e inspecione um parágrafo. |

### 6. Glossário

| Linguagem natural | Termo técnico |
| --- | --- |
| "reproduzir a página da PRH" | Replicar a composição tipográfica: família, escala tipográfica e pesos. |
| "fonte" | Família tipográfica (*font family*) e as faces carregadas por `@font-face`. |
| "tamanho dos títulos" | Escala tipográfica (*type scale*), expressa em `em` relativa ao corpo. |
| "adicionar ao site sem perder as características" | Estilo aditivo: sobrescreve seletores estáveis (`#document-text-content`, `#document-header`), não classes com *hash* do *build*. |

### 7. Licença

MIT. A ITC Clearface é uma fonte comercial da ITC/Monotype. Ela está embutida para uso pessoal, então confira a sua licença antes de redistribuir.
