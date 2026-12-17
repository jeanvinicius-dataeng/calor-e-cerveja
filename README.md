# Calor e cerveja

Pipeline de dados no Databricks que cruza o clima de 5 cidades do Sul e Sudeste com a pergunta de quem vende bebida. Em quais cidades e meses o calor sem chuva aparece mais, ou seja, onde estão os melhores dias de venda de cerveja em 2025.

## API

Open-Meteo, API de clima histórico (archive-api.open-meteo.com). Pública e sem chave de acesso, então não existe nenhum segredo neste repositório. Dados do Open-Meteo sob licença CC BY 4.0.

Cidades: Curitiba, Porto Alegre, São Paulo, Rio de Janeiro e Florianópolis. Ano: 2025. Variáveis diárias: temperatura máxima, temperatura mínima e chuva.

## Perguntas respondidas

1. Quantos dias quentes (máxima de 30 graus ou mais) cada cidade teve em cada mês?
2. Qual cidade teve mais dias bons de venda? Dia bom é máxima de 30 graus ou mais e chuva abaixo de 1 mm.

Resultado em 2025. Rio de Janeiro 79 dias bons, Porto Alegre 49, São Paulo 46, Florianópolis 24 e Curitiba 6.

## Desenho das camadas

Catálogo clima, com schemas bronze, silver e gold e um volume de landing.

| Camada | Tabela | O que faz |
|---|---|---|
| Landing | volume clima.bronze.landing | JSON da API em pastas cidade=x/ano=y |
| Bronze | clima.bronze.clima_raw | Auto Loader lê só arquivos novos e guarda o JSON como veio |
| Silver | clima.silver.clima_diario | 1 linha por cidade e dia, tipos corretos, MERGE por chave |
| Silver | clima.silver.clima_diario_quarentena | linhas que violam regra de qualidade |
| Gold | clima.gold.dias_quentes_por_cidade_mes | dias quentes por cidade e mês |
| Gold | clima.gold.dias_bons_venda_por_cidade | dias bons de venda por cidade |

## Decisões

- Bronze é um único notebook parametrizado. A fatia (cidade e ano) entra por widget e pelos parâmetros do Job. A extração confere se a API devolveu todos os dias do ano antes de gravar.
- Um único checkpoint e uma única tabela Bronze. Rodar de novo com extrair igual a nao não gera versão nova.
- Silver com contrato explícito. Schema declarado, comentários nas colunas, grão de 1 linha por cidade e dia. O MERGE usa cidade e data como chave e só atualiza quando o hash dos valores muda. A segunda execução afeta 0 linhas.
- Qualidade de dados na Silver com 4 regras escritas a partir da faixa observada (máxima de 8,3 a 39,4 graus, chuva de 0 a 81 mm). Máxima menor que mínima, temperatura fora de faixa, chuva negativa e valor nulo. Linhas que violam vão para a tabela de quarentena. Em 2025 deram 0 violações.
- Gold com CREATE OR REPLACE e comentário em cada tabela. A conferência compara com a Silver. 1.825 dias, 330 dias quentes e 204 dias bons nas duas pontas.
- Job em bundle (databricks.yml) com parâmetros cidade, ano e extrair e dependência bronze, silver e gold.

## Como rodar

databricks bundle validate
databricks bundle deploy
databricks bundle run calor_e_cerveja
