# Relatório de Produção do Volume IV

**Crônicas de Asterath — Instituições, Facções e Personalidades v1.0**  
**07 de dezembro de 2026 · Entrega para auditoria autoral**

## Conteúdo entregue

A edição apresenta 34 capítulos em oito partes. Inclui perfis de instituições, correntes e personalidades, matriz com 19 relações, cinco situações de campanha, glossário e sumário navegável. O DOCX tem 19 páginas na renderização final em Word. O Markdown preserva o texto, as tabelas, a navegação e as nove figuras. A capa e a tipografia retomam a identidade editorial do Volume III.

| Entregável | Local no repositório |
|---|---|
| Volume IV v1.0 em DOCX e Markdown | Lore/Volume_IV_Instituicoes_Faccoes_e_Personalidades/ |
| Nove imagens reutilizadas pelo Markdown | Lore/Volume_IV_Instituicoes_Faccoes_e_Personalidades/Figuras/ |
| Handoff_Canonico_Volume_IV.md | Development/Handoffs/ |
| Auditoria_Institucional_Volume_IV.md | Development/Auditorias/ |
| Inventario_Visual_Volume_IV.md | Development/Auditorias/ |
| Relatorio_de_Producao_Volume_IV.md | Development/Relatorios/ |

## Verificações

- A auditoria confrontou P1–99, retificações, Volumes I v1.2, II v1.1 e III v1.3, fontes especializadas e histórico local a partir de cf70117. Precedências e lacunas constam da Auditoria Institucional. A atribuição Litharai de Doriath, a distinção entre ordens de vigilância e caça e a retificação da queda Petyr foram checadas.
- A inspeção visual classificou 71 imagens distintas em A–D. As nove figuras da edição têm legenda, texto alternativo no DOCX e origem no inventário. Foram verificadas as impressões SHA-256 da mídia incorporada e dos arquivos do Markdown.
- A conferência estrutural comparou 337 blocos de texto, incluindo células, entre as duas edições. Foram checados 43 destinos internos, 50 links internos e a existência dos nove caminhos de imagens no Markdown. O Word apresenta 42 entradas de sumário e oito links de retorno.
- A renderização final foi exportada com o Word 2013 local, que abriu o documento em modo somente leitura. A inspeção das 19 páginas conferiu legibilidade, posição das figuras, proximidade das legendas, quebra da matriz, repetição de cabeçalhos e rodapés. A primeira renderização revelou páginas quase vazias, eliminadas com ajuste de quebras. O renderizador da habilidade dependia de um executável LibreOffice indisponível neste ambiente.

## Decisões editoriais e estado de revisão

A edição de referência III v1.3 veio do anexo validado na conversa, pois o checkout local continha III v1.2 e os Atlas históricos. O leitor da conversa limitou a exibição da mensagem longa do handoff. O arquivo de handoff desta entrega consolida o trecho recuperado, as decisões autorais do histórico e os requisitos completos expressos no pedido de execução.

A entrega usa cópias das figuras na pasta do Volume IV para manter o Markdown portátil. Retratos de Vaelorion, Draxes e Satharion ficaram sem atribuição visual, pois o acervo examinado não oferece identificação confirmada. Os perfis marcam separadamente doutrina, conhecimento restrito, mistério e escolhas de campanha. A edição está pendente da auditoria e da aprovação final do autor. O trabalho foi preparado como arquivos novos e sem operações de commit ou push.

