# Análise de emissões por condado dos EUA (2023)

Dashboard feito no Databricks com dados de 2023 de mais de 3.100 condados dos Estados Unidos. Mostra onde estão as emissões, quais estados e condados emitem mais e como a emissão por pessoa muda conforme a população.

**Tecnologias:** Databricks, Spark SQL e Databricks Dashboards (Lakeview)

## O que a análise mostra

- **Estados com maior emissão total:** Texas, Flórida, Ohio, Illinois e Geórgia.
- **Condados com maior emissão total:** Maricopa (AZ), Harris (TX) e Cook (IL).
- **Emissão por pessoa:** os maiores valores estão em condados pequenos, como Thayer (NE) e Nelson (ND). O total destaca os lugares populosos; o valor por pessoa mostra outra realidade.

Os valores usam a coluna `GHG emissions mtons CO2e` do arquivo de dados.

## Dashboard

| Mapa dos condados | Emissão por pessoa e população |
|:---:|:---:|
| ![Mapa dos condados](img/DataLocation.png) | ![Emissão por pessoa e população](img/LocationVSpopulation) |

## Tratamento dos dados

Os números de emissão vêm como texto, com vírgula de milhar (ex.: `"39,864"`). As consultas:

1. removem as vírgulas com `replace`;
2. convertem o texto para `DOUBLE` com `cast`;
3. evitam divisão por zero com `nullif` no cálculo por pessoa.

## Consultas

<details>
<summary>Localização e emissões</summary>

```sql
SELECT latitude,
       longitude,
       cast(replace(`GHG emissions mtons CO2e`, ',', '') AS DOUBLE) AS Emissions
FROM emission.default.emissions_data
```
</details>

<details>
<summary>Emissão por pessoa</summary>

```sql
SELECT county_state_name,
       population,
       cast(replace(`GHG emissions mtons CO2e`, ',', '') AS DOUBLE)
         / nullif(cast(replace(population, ',', '') AS DOUBLE), 0) AS Emissions_per_person
FROM emission.default.emissions_data
ORDER BY Emissions_per_person DESC
```
</details>

<details>
<summary>10 estados com maior emissão</summary>

```sql
SELECT state_abbr,
       SUM(cast(replace(`GHG emissions mtons CO2e`, ',', '') AS DOUBLE)) AS Total_Emission
FROM emission.default.emissions_data
GROUP BY state_abbr
ORDER BY Total_Emission DESC
LIMIT 10
```
</details>

<details>
<summary>10 condados com maior emissão</summary>

```sql
SELECT county_state_name,
       population,
       cast(replace(`GHG emissions mtons CO2e`, ',', '') AS DOUBLE) AS Total_Emissions
FROM emission.default.emissions_data
ORDER BY Total_Emissions DESC
LIMIT 10
```
</details>

## Estrutura

```
Dashboards/   dashboard exportado do Databricks (.lvdash.json)
Data/         dados de 2023 por condado (.csv)
Queries/      consultas SQL
img/          imagens do dashboard
```

## Como reproduzir

1. No Databricks, crie a tabela `emission.default.emissions_data` a partir de `Data/Emissions_Data_2023.csv`.
2. Em **Dashboards**, escolha **Create > Import from file** e selecione `Dashboards/Emissions Dashboard.lvdash.json`.
3. Se usou outro nome de tabela, ajuste as consultas do dashboard.
