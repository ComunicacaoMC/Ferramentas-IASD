# Gerador de Escalas — Sonoplastia

Ferramenta de página única para montar a escala mensal da Sonoplastia no
modelo visual da Igreja Adventista do Sétimo Dia (azul `#003366` e dourado
`#ffa92d`), feita para a IASD Monte Carmelo e adaptável a outra igreja ou
ministério pelos campos do formulário.

## Como usar

1. **Formulário** — ministério no seletor (Sonoplastia, Louvor, Pregação
   ou outro personalizado), igreja, endereço, formato (vertical para
   celular, horizontal para computador), período e dias/horários de culto
   (qualquer dia da semana; sábado, domingo e quarta vêm marcados).
2. **Datas especiais** — culto extra (vigília, culto jovem, Santa Ceia) ou
   culto cancelado numa data específica, sem mexer nos dias fixos.
3. **Equipe** — cadastre os nomes (um por vez ou colando vários). A ordem da
   lista é a prioridade do rodízio. Quem nunca pode num dia da semana
   (ex.: quarta) é marcado em “Não pode em:” abaixo do nome, e o rodízio
   pula essa pessoa sempre naquele dia.
4. **Prévia** — a escala se monta sozinha, em rodízio justo. Toque numa data
   para trocar o nome ou dividir as funções só naquele dia (Mesa de som /
   Projeção). Em **Tamanho dos balões**, deixe o balão de cada dia maior ou
   menor (ex.: Sábados a 130%) — o tamanho fica salvo no rascunho e na cópia
   e sai igual no PDF, no PNG e no JPG. O **Mini editor** seleciona
   Cabeçalho, Grade, Avisos, Versículo e Rodapé: arraste pela alça azul ou
   use as setas, ajuste Texto (A−/A+, 75–125%) e tamanho do bloco, trave a
   grade, desfaça/refaça e resete bloco/layout. Posição (`x`/`y`), escala e
   texto ficam no rascunho e na cópia e saem no PDF/PNG/JPG; deslocamento
   grande pode sobrepor outro bloco, como num editor livre. No celular,
   **Lista p/ editar**
   mostra cada data grande e tocável; **Documento** mostra a arte final.
5. **Baixar** — PDF, PNG ou JPG, no formato escolhido. O PDF é
   A4 com margem de 9mm e texto selecionável (não é imagem): uma densidade
   automática encolhe fontes e espaçamentos juntos para o mês cheio caber
   numa página só, e o PNG/JPG usa as mesmas medidas e tamanhos. Se o
   conteúdo for grande demais para uma página, a quebra é limpa entre
   linhas da grade, com “Continuação”, cabeçalho das colunas e
   rodapé/horários na página seguinte, sem repetir dias. No mini editor dá
   para escolher **Automático**, **Forçar 1 página** (fonte menor, com
   aviso) ou **Quebra limpa em 2** (fonte legível e continuação). Também dá para copiar o texto para o
   WhatsApp, compartilhar a imagem ou imprimir. Antes de baixar, a
   ferramenta confere vagas em aberto e exceções desrespeitadas.
6. **Novo mês com a mesma equipe** — avança o mês mantendo equipe, exceções
   e horários, e continua o rodízio de onde parou: quem fechou o mês
   anterior não abre o novo, e a contagem de cultos continua.

O texto bíblico vem automático de um banco de passagens prontas (troca todo
mês), com busca por palavra/livro/referência e seletor dos 66 livros.
Nenhum texto é digitado à mão, para não sair versículo errado na arte.

## Salvamento e privacidade

- O rascunho fica salvo **automaticamente neste aparelho** (armazenamento
  local do navegador) e é restaurado ao reabrir — aparece o aviso
  “Rascunho restaurado”. Nada é enviado para servidor nenhum: não há
  conta, rastreamento nem coleta de dados.
- **Salvar cópia em arquivo** baixa um arquivo `.json` com toda a escala
  (nomes, ordem, exceções, datas especiais, ajustes manuais, balões e mini
  editor). Faça isso antes de virar o mês: o rascunho automático pode sumir
  com limpeza de cache ou troca de aparelho. **Abrir cópia salva** lê esse
  arquivo de volta, com confirmação antes de substituir a escala da tela.
- Como é uma página estática, o código-fonte fica visível para quem
  inspecionar — não há senha nem segredo dentro da ferramenta. Os nomes da
  equipe só existem no aparelho de quem usa e nos arquivos que a pessoa
  baixar/compartilhar.

## Publicar no GitHub Pages

1. Suba `index.html` e a pasta `assets/` **inteira** (logotipos, fonte,
   `jspdf.umd.min.js`, ícone e `manifest.webmanifest`) para o repositório.
   Sem a pasta `assets/`, a página abre, mas o PDF avisa que não carregou
   o gerador e a imagem sai sem logotipo/fonte da igreja.
2. Em **Settings → Pages**, publique a partir da branch principal, pasta raiz.
   Todos os caminhos são relativos, então funciona também em subpasta
   (`usuario.github.io/repositorio/`), inclusive o manifest
   (`assets/manifest.webmanifest`, com `start_url`/`scope` relativos a ele).
3. Para o preview ao compartilhar o link (WhatsApp/redes), troque o
   `og:image` no topo do `index.html` pela URL absoluta do ícone publicado
   (ex.: `https://usuario.github.io/repositorio/assets/icon-512.png`) —
   caminho relativo não vira preview.
4. A fonte (Noto Sans) e o jsPDF vão em `assets/`, então a página não
   depende de CDN nem de Google Fonts: depois do primeiro carregamento, o
   visual se mantém mesmo com internet instável. Para uso totalmente
   offline, salve a página com a pasta `assets/` junto. Não há service
   worker: “instalar” pelo navegador cria atalho, mas sem cache offline
   garantido.

## Estrutura do código

Arquivo único, sem build, dividido em seções comentadas (mapa no início do
`<script>`): utilidades/datas locais, banco de passagens, estado,
persistência (rascunho automático + cópia JSON), calendário/rodízio, prévia
editável e exportação. Os tokens visuais vivem no `:root` do CSS e são
espelhados em `BRAND_TOKENS`/`EXPORT_COLORS` para o PDF/PNG/JPG saírem
iguais à prévia. PDF, PNG e JPG desenham do mesmo modelo
(`buildExportData` + `layoutExport`): densidade automática para caber numa
página e, se não couber legível, quebra limpa entre linhas com cabeçalho
repetido e versículo+rodapé inteiros. Não há DOCX (decisão de 20/12/2026:
PDF/PNG/JPG).

A Noto Sans é distribuída sob a licença SIL Open Font License 1.1.
