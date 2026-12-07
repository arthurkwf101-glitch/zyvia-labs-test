# Confeitaria Artesanal — Demonstração Zyvia Labs

Landing page premium para confeitarias, criada pela **Zyvia Labs** como
modelo de demonstração. É uma página genérica, sem vínculo com nenhuma loja
real: não há endereço, telefone, WhatsApp ou Instagram verdadeiros — os
campos de contato estão marcados como “a definir” para serem trocados pelos
dados da loja que contratar o modelo.

> **Demonstração:** https://arthurkwf101-glitch.github.io/zyvia-labs-test/
> (o GitHub Pages precisa estar ativado no repositório, em
> *Settings → Pages → Deploy from a branch → `main` / `/ (root)`*)

## O que tem na página

- **Hero cinematográfico** — vídeo de montagem de bolo em loop, com título,
  chamada e botão de encomenda.
- **Sobre** — apresentação da confeitaria, com selos e foto de produto.
- **Destaques** — bolos personalizados, encomendas para festas e retirada/entrega.
- **Cardápio em destaque** — 6 produtos com preço “a partir de”.
- **Doces & sobremesas e kits para festas** — brigadeiros, cupcakes, pudim,
  doces finos e kits de presente.
- **Depoimentos** — avaliações genéricas de clientes.
- **Cardápio completo interativo** — livro de cardápio com 7 capítulos
  (salgados, cuscuz & sucos, fatias & bolos, taças, sobremesas, bebidas e
  refeições), com navegação por capítulos e botão “Pedir” em cada item.
- **Contato / localização** — seção de contato com os dados a definir.
- **Rodapé** — menu, contato e formas de pagamento (Pix, crédito, débito
  e dinheiro).

O cardápio, os preços e os produtos são **exemplos de demonstração** e devem
ser revisados e trocados pelos dados reais da loja antes de publicar para
um cliente.

## Estrutura

```text
zyvia-labs-test/
├── index.html   # página completa (HTML + CSS + JS embutidos)
├── README.md    # este arquivo
└── .nojekyll    # desativa o Jekyll no GitHub Pages
```

O `index.html` é um arquivo único (~2,3 MB). As fotos e o vídeo do hero
estão embutidos em base64 dentro dele, para a página funcionar sozinha,
sem depender de arquivos externos — por isso o arquivo é grande. O vídeo
do hero foi comprimido para web (720p, ~640 kbps) para a página carregar
mais rápido; as fotos foram mantidas nas resoluções originais. As únicas
fontes externas são as fontes do Google Fonts (Cormorant Garamond e Jost).

## Como ver ao vivo

Depois de ativar o GitHub Pages (ver o link no topo deste README), a página
fica disponível em:

https://arthurkwf101-glitch.github.io/zyvia-labs-test/

## Como rodar localmente

Não precisa instalar nada. Basta abrir o arquivo no navegador:

```bash
# opção 1 — abrir direto
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Ou servir por HTTP, se preferir:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Como personalizar para um cliente

1. Troque o nome, as cores e o logotipo no topo do `index.html`.
2. Substitua as fotos e o vídeo do hero pelos arquivos reais da loja.
3. Atualize os produtos, os preços e os 7 capítulos do cardápio interativo.
4. Preencha os campos de contato (“a definir”): endereço, WhatsApp,
   Instagram e horário de funcionamento.
5. Revise os depoimentos e troque-os por avaliações reais da loja.

## Tecnologias

- HTML, CSS e JavaScript puros — sem framework e sem build.
- Google Fonts: Cormorant Garamond (títulos) e Jost (textos).
- Layout responsivo (desktop e celular).

## Licença

Demonstração da Zyvia Labs. Uso livre como modelo de portfólio; revise
textos, fotos, preços e contatos antes de publicar para um cliente real.
