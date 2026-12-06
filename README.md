# hbs-site-assets

Ficheiros públicos (CSS, JS, fontes, imagens e vídeo) do site novo da Happiness Business School enquanto as páginas vivem no Kajabi.
São servidos pelo jsDelivr: `https://cdn.jsdelivr.net/gh/happinessbusinessschool/hbs-site-assets@<versão>/…`

- **Não editar à mão.** Tudo aqui é gerado pelo `hbs-site` (privado): `pnpm --filter site kajabi` (ou `node scripts/kajabi/exportar.mjs --versao vN` em `apps/site`).
- Cada publicação é uma **tag nova** (`v1`, `v2`…). As páginas do Kajabi apontam para uma tag fixa, por isso uma versão nova não muda nada no ar até os blocos serem atualizados com a tag nova.
- Nunca apagar nem mover tags já usadas: as páginas publicadas deixam de carregar.
- As fontes BDO Grotesk estão sob a SIL Open Font License (`fonts/OFL.txt`).
