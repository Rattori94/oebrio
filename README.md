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

## Como este projeto foi construído

A implementação da interface foi feita com apoio de IA generativa. Descrevi a cena que eu queria — a mesa à luz de vela, os copos, o guardanapo, o comportamento do sorteio — e o código em HTML, CSS e JavaScript foi gerado a partir dessas descrições.

Deixo isso registrado aqui porque a origem do código deve ser explícita. E porque, num projeto de portfólio, o que importa não é quem digitou as linhas: é o que eu consigo explicar, defender e modificar nelas.

Por isso estou estudando o arquivo por partes, e uso este repositório para acompanhar o progresso:

- [ ] Construção da cena em SVG — `viewBox`, sistema de coordenadas e os `path` dos copos
- [ ] Animações em `@keyframes`, com atenção à chama tremulante da vela
- [ ] Variáveis CSS e o mecanismo que troca a cor de destaque conforme a bebida
- [ ] Lógica de sorteio dos versos e a checagem que evita repetir o último
- [ ] Atributos de acessibilidade nos botões — por que `role="group"` e não uma lista

A cada item concluído eu marco a caixa e reescrevo aquele trecho com minhas próprias palavras, em comentários no próprio código. Quando todos estiverem marcados, este projeto passa a ser meu não só no conceito, mas na compreensão.

## Autoria

Poemas e conceito por Rafael, O Ébrio. Mais poesia em [versosebrios.substack.com](https://versosebrios.substack.com).

Implementação da interface com apoio de IA, conforme descrito na seção acima.
