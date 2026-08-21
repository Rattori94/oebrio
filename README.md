# A Mesa do Ébrio

Escolha uma bebida. Deixe que um verso te encontre.

**Demo:** [mesa-do-ebrio.vercel.app](https://mesa-do-ebrio.vercel.app)

## Sobre o projeto

*A Mesa do Ébrio* é uma experiência interativa de poesia. A cena é uma mesa de madeira à luz de vela: o visitante escolhe uma entre seis bebidas — uísque, conhaque, vinho, café, cerveja ou água — e recebe, em um guardanapo de papel, um verso sorteado a partir de um poema associado àquela bebida, assinado por "Ébrio".

Cada bebida tem seu próprio banco de versos e sua própria cor de destaque na interface. É possível sortear um novo verso para a mesma bebida ou trocar de bebida a qualquer momento, recomeçando a experiência. Depois do primeiro verso revelado, aparece um convite para assinar a newsletter *Versos Ébrios* no Substack, onde o restante da poesia é publicado.

## Como funciona

O acervo de poemas vive em um objeto JavaScript (`VERSOS`), organizado por bebida. Ao clicar em um copo, o script sorteia um trecho aleatório do banco daquela bebida — evitando repetir o mesmo verso sorteado por último — e o escreve no guardanapo com uma pequena transição de opacidade. Os rótulos de cada bebida ("um copo de uísque", "uma taça de vinho"...) também vêm de um objeto separado (`ROTULOS`), usado tanto no texto de instrução quanto no cabeçalho do guardanapo.

Toda a interface — mesa, vela com chama animada, cadeira, ícones dos copos — é desenhada em SVG e CSS puro, sem nenhuma imagem externa.

## Tecnologia

O projeto é um único arquivo `index.html`, sem framework, sem bundler e sem dependências de build:

- **HTML5** semântico, com atributos de acessibilidade (`aria-label`, `role="group"`) nos botões de bebida
- **CSS3** — variáveis customizadas para a paleta de cores, gradientes e `box-shadow` para o efeito de madeira e o brilho da vela, `@keyframes` para a chama tremulante, e transições para a entrada do guardanapo
- **JavaScript vanilla** — seleção de elementos via `document.querySelectorAll`/`getElementById`, sem nenhuma biblioteca

Fontes carregadas do Google Fonts: *Cormorant Garamond* (títulos e corpo) e *Caveat* (o verso manuscrito no guardanapo).

## Rodando localmente

Não há instalação nem build. Basta abrir o arquivo no navegador:

```bash
git clone https://github.com/Rattori94/oebrio.git
cd oebrio
```

Depois é só abrir `index.html` diretamente, ou servir a pasta com qualquer servidor estático — por exemplo:

```bash
npx server .
```

## Deploy

O projeto está publicado na Vercel a partir deste repositório. Como é HTML estático, qualquer novo push na branch principal atualiza o site automaticamente — não há passo de build a configurar.

## Adicionando novos versos

Os poemas ficam todos no topo do `<script>`, dentro do objeto `VERSOS`. Para adicionar um verso a uma bebida existente, basta incluir um novo objeto `{ texto: "...", fonte: "..." }` na lista correspondente — o `texto` aceita quebras de linha com `\n`, que são respeitadas graças ao `white-space: pre-line` do guardanapo.

## Autoria

Poemas e conceito por Ébrio. Mais poesia em [versosebrios.substack.com](https://versosebrios.substack.com).
