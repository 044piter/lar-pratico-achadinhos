# Lar Prático — página de links (árvore de links)

Página pública que vai na bio do Instagram @achadinhoos.larpratico.
Final dos vídeos do Instagram: "lista completa de achadinhos no link da bio".

## Regra permanente (Piter, 22/12/2026 03:31)

A árvore fica **publicada e sempre atualizada**: a cada produto/vídeo novo,
a Bsf já adiciona o link de afiliado Shopee do produto nesta página, sem
esperar o Piter pedir. Produto sem link de afiliado gerado ainda entra como
`em_breve` — nunca inventar link.

## Como adicionar um produto novo

1. Gerar o link de afiliado na conta Shopee do Piter (portal do afiliado,
   login Google salvo no cofre) para o produto exato do vídeo.
2. Editar `produtos.json`: novo item no topo da lista com `id`
   (número do vídeo + slug), `nome`, `descricao`, `emoji`,
   `link_afiliado` (link real gerado) e `status: "ativo"`.
   Atualizar também o array `reserva` no `index.html` (fallback offline).
3. Republicar: push dos arquivos alterados para o repositório
   `lar-pratico-achadinhos` (branch `main`) via conector GitHub
   (`push-files`), e conferir a URL pública (HTTP 200 + produto visível).
4. Conferir que o aviso #publi continua no rodapé.

Seleção de produtos Shopee = igual ao TikTok: mais vendidos do nicho
casa/cozinha, priorizando Comissão Extra de afiliado (confirmar no portal,
não inventar percentual).
