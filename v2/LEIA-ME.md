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

## Certidão e calculadora de prazos
- **Copiar certidão** usa o modelo da Secretaria: "DIVULGADO DESPACHO" / "DIVULGADA DECISÃO..." e "desta data" ou "em dd/mm/aaaa" quando a disponibilização foi em dia anterior. O modelo pode ser editado em Ferramentas.
- **Calculadora de prazos** (botão na lateral ou "Calcular prazo" em cada publicação):
  - Publicação = 1º dia útil após a disponibilização; prazo começa no 1º dia útil seguinte (Lei 11.419/2006, art. 4º, §§ 3º e 4º).
  - Cível: dias úteis (CPC, art. 219), exclui o dia do começo e inclui o do vencimento (art. 224), prazos suspensos de 20/12 a 20/01 (art. 220).
  - Penal: dias corridos (CPP, art. 798), sem contar de 20/12 a 20/01; vencimento em dia sem expediente prorroga para o próximo dia útil.
  - Prazo em dobro opcional (CPC, arts. 180, 183 e 186).
  - Feriados: tabela de feriados do eproc/TJAC (2026 a 2028, como cadastrada em 16/12/2026). Feriados prováveis que ainda não estão no eproc (ex.: Carnaval 2027) geram aviso; (recesso 20/12–06/01 e férias dos advogados 07–20/01 sem prazo). 2027 está provisório até a portaria sair. Dá pra incluir outros dias sem prazo em Ferramentas.
- **Sugerir prazo** (em cada publicação): lê o texto, a classe e os destinatários e abre a calculadora com o prazo provável (prazo escrito no ato; ou o prazo legal de embargos, RESE, apelação criminal, agravo interno, REsp/RE, contrarrazões; ou 15 dias para acórdão cível; ou 5 dias supletivo), contagem cível/penal e prazo em dobro. Mostra o motivo e alertas (ex.: intimação pessoal). É sugestão: conferir.
