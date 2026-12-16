# Buscador DJEN – TJAC 2º Grau (versão 2)

Versão de teste, ao lado da página atual (`../index.html`). Abra `v2/index.html` no navegador.

## O que mudou em relação à v1
- **Todos os órgãos do 2º grau** de uma vez (opção "Todos") ou um por um.
- **Período de datas** (início e fim) com atalhos: hoje, ontem, 7 e 30 dias.
- **Busca por nº do processo** em todo o TJAC, e filtros por parte, advogado e OAB.
- **Dois modos de visualização**: "Detalhado" (cards) e "Lista" (só os processos, agrupados por tipo: despacho, decisão interlocutória, monocrática...).
- **Origem SAJ / eproc** em cada publicação, identificada pelo link do documento.
- **Certidão DJEN (PDF)** direto de cada publicação e botão **"Copiar texto de certidão"** com modelo editável.
- Data de publicação estimada (próximo dia útil; **não considera feriados**, confira antes de certificar).
- Procurar dentro dos resultados, exportar planilha (CSV), imprimir.
- **31 órgãos do 2º grau** (câmaras, pleno, presidência, vice, secretarias, gabinetes e plantão), com consulta por grupo.

## Observações
- A API do DJEN só responde a conexões do Brasil.
- Os filtros por parte, advogado e OAB dependem da API; se algum não funcionar, avise.
