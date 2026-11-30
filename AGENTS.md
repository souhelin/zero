# AGENTS.md — zero

Regras para qualquer agente que edite este projeto. Leia antes de mudar algo. Em caso de dúvida, mantenha o que já existe.

## 1. O que é o zero

Rede social **anônima e de leitura pública**. Qualquer pessoa vê publicações, perfis, respostas e feeds sem conta, sem login e sem rastro.

**Nunca crie:** login, cadastro, configurações, perfil próprio, campo de publicar ou responder.

**Pode existir:** curtir, repostar, compartilhar e seguir, mas só visual e local. Recarregar a página zera tudo.

## 2. Arquivo e stack

- Um único arquivo: `zero.html`. HTML, CSS e JS juntos.
- Sem framework e sem build.
- Fontes e ícones só do Google Fonts. Nenhum outro host externo.
- Sem imagens remotas. Avatares são formas com gradiente e um símbolo.
- Sem `localStorage` para dados da rede. O estado vive em `S`.

## 3. Identidade visual

Tema **preto puro**, minimalista, no estilo **Material Design 3 Expressive**.

### Cores (variáveis em `:root`)

| Variável | Valor | Uso |
|---|---|---|
| `--bg` | `#000` | Fundo da página |
| `--s1` | `#111114` | Hover de item, caixas de aviso |
| `--s2` | `#1a1a1f` | Divisores, campo de busca |
| `--s3` | `#24242a` | Linha de conversa |
| `--on` | `#e6e1e9` | Texto principal |
| `--var` | `#b4afbc` | Texto secundário, ícones inativos |
| `--out` | `#3b3842` | Bordas |
| `--pri` | `#cfbcff` | Cor de destaque (lilás), links, botão primário |
| `--pc` | `#4f378b` | Item ativo (aba, chip, navegação) |
| `--opc` | `#eaddff` | Texto sobre `--pc` |
| `--like` | `#ffb1c8` | Curtida ativa |
| `--rep` | `#9ed9b5` | Repostagem ativa |

Regras:
- Lilás é a **única** cor de marca. Não adicione outra.
- Rosa e verde só aparecem em curtida e repostagem ativas.
- Não use gradiente como decoração. Só em avatar e banner de perfil.
- Não use sombra, exceto na barra inferior.

### Tipografia

- Família: **Roboto Flex** (eixos `wght` e `wdth`).
- Texto de leitura: peso 400, 16px.
- Nomes e rótulos: peso 600 a 800.
- Títulos grandes: peso 800, espaçamento levemente negativo.
- **Marca:** a palavra `zero` em minúsculas, peso 900, largura 151, 36px, espaçamento `-.03em`. Sem ponto, sem ícone.
- Texto em frase normal (só a primeira letra maiúscula). Nunca use caixa alta.

### Ícones

- **Material Symbols Rounded**, tamanho 24px (20px dentro de ações do post).
- Inativo: `FILL 0`. Ativo ou selecionado: `FILL 1`.
- Ícones da barra inferior: `home`, `group`, `explore`, `search`. Sem texto visível.
- Todo ícone sozinho precisa de `aria-label`.

### Formas

Tudo arredondado. Use estes raios e não invente outros:

| Elemento | Raio |
|---|---|
| Barra inferior | 36px |
| Campo de busca, item da barra | 28px |
| Posts, linhas, abas | 20px |
| Aba selecionada | 14px (a forma muda ao selecionar) |
| Chips, snackbar | 12px |
| Avisos | 24px |
| Banner do perfil | 32px embaixo |

Avatares usam 8 formas diferentes (`SH`) e 8 pares de cor (`C`). Cada perfil mantém sempre a mesma.

## 4. Layout e navegação

- Largura máxima 640px, centralizada, margem lateral 16px.
- **Topo:** barra de 64px. Voltar à esquerda (só aparece em telas internas), `zero` no centro, ícone de navegação anônima à direita.
- **Abas do feed:** Inicial, Seguindo, For You. Só aparecem no feed.
- **Barra inferior:** fixa, flutuante, 16px acima da borda. Quatro itens: Inicial, Seguindo, Explorar, Pesquisa. O ativo vira uma pílula `--pc` mais larga.
- **Rolagem:** ao rolar para baixo, topo e barra inferior somem. Ao rolar para cima, voltam. Perto do topo da página (abaixo de 80px) ficam sempre visíveis. Mudar de tela também os mostra.
- Respeite a área segura do celular (`env(safe-area-inset-*)`).
- O conteúdo precisa de 128px de espaço embaixo para a barra não cobrir nada.

### Telas

| Tela | Conteúdo |
|---|---|
| Feed | Inicial (ordem do tempo), Seguindo (só perfis seguidos), For You (mais curtidas) |
| Explorar | Em alta, Menções, Perfis |
| Pesquisa | Busca ao vivo. Filtros: Tudo, Pessoas, Publicações, Assuntos |
| Publicação | Texto grande, contagens, ações e respostas aninhadas com linha lateral |
| Perfil | Banner, foto, bio, local, data, números, Publicações e Respostas |

## 5. Movimento

- Curva padrão: `cubic-bezier(.2, 0, 0, 1)`. Duração de 200 a 300ms.
- Movimento só responde a uma ação da pessoa (trocar de tela, curtir, selecionar).
- Troca de tela: aparece subindo 8px. Curtir: ícone com leve pulo.
- Nada se mexe sozinho.
- Respeite `prefers-reduced-motion`.

## 6. Como escrever os textos

Baseado nas diretrizes de comunicação do Material Design.

- **Curto e direto.** Uma ideia por frase.
- **Fale com "você".** Nunca misture "você" e "meu" na mesma frase.
- **Tempo presente.** "Você segue @lume", não "Você passou a seguir".
- **Objetivo primeiro.** "Siga perfis para ver as publicações deles aqui."
- **Botão com verbo.** Seguir, Desfazer, Pesquisar.
- **Cite o controle pelo rótulo,** não pelo tipo. "Toque em Seguir", não "toque no botão azul".
- **Erro explica e orienta.** Diga o que houve e o que fazer. Sem pedir desculpa.
- **Estado vazio convida a agir.** Diga o que fazer, não só que está vazio.
- **Snackbar:** uma linha, no máximo um botão de texto, some sozinha (2,4s sem ação, 4s com ação).
- **Sem jargão.** Palavra comum vence palavra técnica.

### Vocabulário fixo

Use sempre estas palavras. Não troque por sinônimos.

| Use | Evite |
|---|---|
| publicações | posts, tweets |
| respostas | comentários |
| repostagens | reposts, retweets |
| curtidas | likes |
| seguir / seguindo | follow |
| menções | citações |
| perfis, pessoas | usuários, contas |
| assuntos | trending, hashtags (no texto) |

`For You` é o nome da aba e fica em inglês por decisão do projeto.

## 7. Acessibilidade

- Foco visível: contorno de 2px em `--pri`.
- Contraste alto. Texto secundário nunca abaixo de `--var`.
- Botões de ação usam `aria-label` e `aria-pressed` (curtir e repostar).
- Abas usam `role="tablist"`, `role="tab"` e `aria-selected`.
- Chips usam `aria-pressed`.
- Avatares são decorativos (`aria-hidden`). O nome vem do texto ao lado.
- Alvos de toque com pelo menos 36px, de preferência 48px.

## 8. Código

- Dados de exemplo: `U` (perfis), `P` (publicações), `R` (respostas), `TAGS`.
- Estado: `S` (tela atual, pilha, aba, filtros, seguidos, curtidas).
- Cada tela é uma função: `feed()`, `explore()`, `search()`, `thread()`, `userv()`.
- Cliques: um único `addEventListener` no `document`, guiado por atributos `data-*` (`data-nav`, `data-tab`, `data-user`, `data-post`, `data-act`, `data-tag`).
- A busca atualiza só `#res`. Não redesenhe o campo enquanto a pessoa digita.
- Texto vindo de dados passa por `esc()` antes de entrar no HTML.
- Cores, raios e espaços vêm de variáveis ou desta tabela. Não escreva valores soltos.

## 9. Conteúdo de exemplo

- Em português do Brasil, tom humano e calmo.
- Perfis e publicações são fictícios. Nunca use pessoas reais.
- Sem imagens de terceiros, sem marcas, sem letras de música.

## 10. Antes de entregar

Confira:

- [ ] Continua preto, com lilás como única cor de marca
- [ ] Topo mostra só `zero`, sem ponto
- [ ] Barra inferior sem texto, com os 4 ícones
- [ ] Topo e barra somem ao rolar para baixo e voltam ao rolar para cima
- [ ] Nenhum login, cadastro, configuração ou campo de publicar
- [ ] Textos seguem o vocabulário fixo
- [ ] Funciona em tela de celular (380px) e em desktop
- [ ] Funciona com teclado e com movimento reduzido
- [ ] Ainda é um único arquivo HTML

## 11. Não faça

- Não copie o layout ou a identidade do Bluesky ou de outra rede.
- Não adicione outra cor de destaque.
- Não use ponto na marca.
- Não coloque texto na barra inferior.
- Não crie modo claro.
- Não adicione animações que rodam sozinhas.
- Não mude o vocabulário sem atualizar este arquivo.
