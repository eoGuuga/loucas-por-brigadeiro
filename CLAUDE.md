# CLAUDE.md — Vitrine Loucas por Brigadeiro

## Contexto
Doceria com loja física em São Miguel Paulista, SP. Vende brigadeiro
(tradicional, gourmet, especial, personalizado), bolo e doce de festa.
Tem Instagram forte, com 20 mil seguidores, e delivery já rodando no
CardápioWeb.

A vitrine NÃO é e-commerce. Sem carrinho com pagamento, sem cadastro,
sem login. O cliente monta uma lista e o botão abre o WhatsApp com o
pedido escrito. Quem quer entrega imediata vai para o CardápioWeb por
um caminho separado e claramente identificado.

## Regra número um
Tudo sai do mundo da doceria e da festa, não de padrão de site.
Vocabulário: brigadeiro, beijinho, bicho de pé, gourmet, personalizado,
aplique, cento, kit festa, encomenda, tema. Cor: a da marca dela.

Se uma decisão de design ou texto serviria igual para uma loja de peça
de moto, está errada. Refaz.

## Proibido
- Gradiente roxo/azul, degradê em texto de título
- Card com sombra suave em fundo cinza claro
  Exceção decidida em 30/08/2026: a foto do produto leva sombra sutil
  acompanhando a curva do domo, sobre creme. O que esta regra combate é o
  retângulo branco flutuando em cinza, clichê de SaaS. Foto em domo sobre
  creme é outro caso. Sem a sombra, foto de fundo claro dissolvia no fundo
  da página.
  Valores em uso: borda 1px rgba(121,80,53,.20) e sombra
  0 3px 12px rgba(80,44,30,.16). Quem separa a foto do fundo é a sombra;
  a linha só fecha a forma. Testadas 12, 20, 25 e 30% de opacidade na
  linha: de 25 pra cima ela passa a ler como contorno desenhado.
- Ícone de linha genérico em cada seção
- Emoji em título ou botão
- Estrutura hero > três benefícios > depoimento > CTA > rodapé
- Copy tipo "Transforme sua experiência", "Adoce seus momentos",
  "Não é só X, é Y", trio Rapidez/Qualidade/Sabor
- Texto de preenchimento. Se não tem o que dizer, não escreve
- Avaliação, depoimento ou dado de venda inventado

## Texto
Português do Brasil, informal, jeito de doceira falando com cliente.
Frase curta. Sem venda forçada. Botão diz o que acontece ao clicar.

## Técnico
- HTML, CSS e JS puro. Sem framework, sem build, sem dependência npm
- Arquivo único quando der. Fontes por CDN é aceitável
- Sem localStorage, sem sessionStorage
- Produtos num array JS no topo do script, comentado em português,
  editável por quem não programa
- Responsivo de verdade, testado em 360px
- Foco de teclado visível, prefers-reduced-motion respeitado
- Imagem com loading lazy e alt descritivo

## Como trabalhar
- Antes de mudar layout, explica em uma linha o que vai fazer e espera ok
- Não adiciona seção, animação ou recurso que não foi pedido
- Não reescreve o que já está funcionando
- Muda o mínimo necessário para resolver o pedido
- Nunca inventa preço, produto ou avaliação. Se falta informação, pergunta
