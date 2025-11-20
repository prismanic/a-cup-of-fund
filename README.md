# a-cup-of-fund
analise dados da taxa de cobertura dos planos de saude base ans

Projeto realizou uma análise técnica completa sobre a cobertura de planos de saúde no Brasil, utilizando dados da ANS. O foco é demonstrar competências em python e conhecimentos adiquiridos em aula.

> # Funcionalidades Implementadas

O notebook demonstra o uso de:
- Carregamento de dados brutos via integração GitHub/Pandas.
  - Tratamento de strings com **Regex**.
  - Categorização de dados com **Funções Lambda**.
  - Recálculo de taxas inconsistentes via regex Tratamento de Zeros.
- Modelagem de Dados: Uso de **Classes (POO)** e Dataclasses para estruturar registros.
- Geoprocessamento:
  - Enriquecimento de dados com latitude/longitude.
  - Mapas de Calor (Choropleth) integrados à API do IBGE.
  - Mapas de Dispersão (Scatter Mapbox) diferenciando Metrópoles vs Interior.

> # modelos utilizados
- Python importando:
> - Pandas & NumPy
> - Plotly Express & Seaborn
> - Requests

> ## Resultados
- Identificação de "ilhas" de cobertura nas grandes metrópoles.
- Correlação visual entre densidade demográfica e acesso à saúde privada.
