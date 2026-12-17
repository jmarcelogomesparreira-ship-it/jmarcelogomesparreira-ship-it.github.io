# Portfólio — Marcelo José Gomes Parreira

Site pessoal com visual claro e efeito vidro. Cada card mostra o projeto **rodando de verdade, em miniatura** (o próprio site carregado dentro do card). Ao clicar, abre a ficha completa com o sistema funcionando ali mesmo.

**Ao vivo:** https://jmarcelogomesparreira-ship-it.github.io/

## Como publicar no GitHub Pages

1. Crie um repositório chamado **`jmarcelogomesparreira-ship-it.github.io`**. Com esse nome, o site fica no endereço principal, sem `/nome-do-projeto/` no final.
2. Suba o `index.html` e este `README.md`.
3. Vá em **Settings → Pages → Branch: main → / (root) → Save**.
4. Em 1 ou 2 minutos o site está no ar.

## Arquivos opcionais (deixam o site ainda melhor)

| Arquivo | O que faz |
|---|---|
| `foto.jpg` | Opcional: a foto já vai embutida no `index.html`. Para trocar, suba `foto.jpg` e mude `foto: FOTO` para `foto: "foto.jpg"`. |
| `curriculo.pdf` | Arquivo do botão "Baixar currículo". Enquanto não existir, o botão fica escondido sozinho. |
| `og.jpg` | Imagem (1200×630) da prévia do link no WhatsApp, LinkedIn etc. |
| `prints/sigma.jpg` etc. | Print real do projeto, no lugar da cena animada. |
| `videos/sigma.mp4` etc. | Vídeo curto (5–10 s, sem som) que toca ao passar o mouse. |

Depois de subir um print ou vídeo, preencha o campo do projeto no `index.html` (bloco `PROJETOS`, logo no início do `<script>`):

```js
img: "prints/sigma.jpg", video: "videos/sigma.mp4"
```

### Como gravar o vídeo da prévia
- **Windows:** `Win + Alt + R` (Xbox Game Bar) grava a janela do navegador.
- Grave de 5 a 10 segundos com a simulação rodando (velocidade 60× fica ótimo).
- Para ficar leve, comprima em https://www.freeconvert.com/video-compressor (alvo: menos de 3 MB por vídeo).

## Prévia ao vivo nos cards
- Todo projeto com `url` (e sem senha) aparece ao vivo no card. O site só carrega quando o card entra na tela e é descarregado quando sai, para a página não ficar pesada.
- Enquanto carrega, aparece o print (`img`) ou a cena animada.
- O campo opcional `prev` troca o endereço usado na miniatura. Exemplo: `?notour` na Lupa dos Juros e no Raio-X do Crédito Rural (e `?sem-tour` no Prova Real), para o tour guiado não abrir dentro do card. O campo `semTour` faz o mesmo nos sites que guardam o tour no navegador (Raio-X Sucroenergético e Raio-X da Mortalidade).
- `novo: true` mostra a etiqueta NOVO; `real: true` muda o aviso da ficha para "dados oficiais e públicos".
- Projetos com senha (Atlas SAP) ou sem link (Centro de Operações Agrícolas) continuam com a cena animada.

## Editando textos
Tudo fica no começo do `<script>`:
- `PERFIL`: nome, cargo, e-mail, WhatsApp, LinkedIn, GitHub
- `PROJETOS`: cada projeto (resumo, problema, o que faz, destaques, link)
- `EXPERIENCIA`, `FORMACAO`, `SKILLS`

Um projeto com `url: ""` mostra o botão **"Pedir demonstração"**, que abre o WhatsApp. Serve para os projetos que você só manda para quem quiser.

## Projetos (21)
**Dados públicos:** Mapa de Risco Brasil · Raio-X da Mortalidade · Prova Real · Bola de Cristal · Vera Cruz · Raio-X Sucroenergético · Raio-X do Crédito Rural · Raio-X do Clima · Raio-X da Cana · Câmbio Doce · Lupa dos Juros

**Indústria e gestão:** SIGMA Industrial · Bitola · Nexus CD · Horizonte Log · Bússola · Centro de Operações Agrícolas · Torque · Pátio 34 · Razão · Atlas SAP

Todos os links foram conferidos com os repositórios em dez/2026.
