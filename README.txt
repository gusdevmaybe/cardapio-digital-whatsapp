CARDÁPIO DIGITAL PARA WHATSAPP
==============================

Produto digital a R$ 40 para donos de comércio físico
em Minas Gerais que ainda não têm site.

O cardápio é uma página estática, visual escuro editorial
(fundo quase preto, texto creme, detalhes em sálvia).
Não há mensalidade, banco de dados nem backend.

O que vem neste pacote
----------------------
- cardapio-template.html
  Modelo único. Abra no Bloco de Notas ou no VS Code
  e procure por "EDITE AQUI".

- exemplo-lanchonete-bh.html
  Exemplo já preenchido do Lanche do Zé, no Centro de
  Belo Horizonte, com 6 itens. É FICTÍCIO (o WhatsApp
  5531900000000 não existe). Use só como referência.

- Instrucoes-Cardapio-Digital.pdf
  Guia passo a passo: editar, publicar de graça no
  Netlify ou na Vercel, gerar o QR code e divulgar.

- qrcode-demo.png
  QR code de demonstração apontando para
  https://cardapio-demo-six.vercel.app

- vercel.json
  Faz a página inicial do site publicado servir o
  exemplo do Lanche do Zé, sem alterar os HTML.

Como começar
------------
1. Leia o PDF de instruções.
2. Copie cardapio-template.html para uma pasta nova
   (por exemplo, "Meu Cardapio") e trabalhe nessa cópia.
3. Preencha nome, logo, cores, itens, preços, fotos e o
   WhatsApp no formato 55 + DDD + número (somente dígitos).
4. Antes de publicar no Netlify Drop, renomeie o arquivo
   para index.html. Na Vercel, o vercel.json já aponta
   a raiz do site para o exemplo; no cardápio do seu
   negócio, ajuste esse arquivo ou use index.html.
5. Arraste a pasta em https://app.netlify.com/drop
   ou em https://vercel.com/drop (crie uma conta e
   reivindique o site para ele não expirar).
6. Com o link publicado, gere o QR code em
   https://www.qrcode-monkey.com ou https://goqr.me
   e imprima para o balcão e as mesas.

Dúvidas comuns (resumo)
-----------------------
- Preço no arquivo: use ponto (19.90), não vírgula.
- Fotos: coloque na pasta "fotos" ou use um link https://
  direto. Na hora de publicar, arraste a pasta inteira.
- Se a tela ficar em branco depois de editar, uma vírgula
  ou aspas pode ter sido apagada. Compare com o original.
