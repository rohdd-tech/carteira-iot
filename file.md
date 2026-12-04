# Dashboard de Aferição de Hidrômetros – OCMJ

Dashboard em HTML único para acompanhar OS de aferição e troca de hidrômetros (Contrato MC 01.522/21).

## Como usar
1. Abra a página publicada (ou o `index.html` no navegador).
2. Envie a planilha de OS (`.xlsx` ou `.csv`).
3. O dashboard é montado na hora.

## Privacidade
O arquivo é lido apenas no navegador. Nada é enviado a servidor, gravado ou armazenado. Ao fechar a página, os dados somem.

## Recursos
- SLA de 48h com faixas de atraso
- Criticidade de 1 a 10 calculada pelas notas de acatamento
- Penalidade estimada (5% de R$ 110,38 = R$ 5,52 por OS)
- Filtros, agrupamento e cards clicáveis
- Layout wide para computador e coluna única para celular
- Tema claro e escuro

## Planilha esperada
Colunas obrigatórias: `Número OS`, `Código TSS`, `Status`, `Data de Competência`.
Opcionais: `Descrição TSS`, `Equipe`, `Endereço`, `Número`, `Complemento`, `Bairro`, `Notas de Acatamento`.

## Aviso
A criticidade e a penalidade são estimativas automáticas. Valide os casos críticos pela nota original e pelo contrato.
