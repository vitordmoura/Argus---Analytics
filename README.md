# ARGUS + Copernicus Sentinel-2

Projeto da Global Solution da disciplina de IA e Machine Learning com dados de temática espacial.

## Sobre o ARGUS

O ARGUS é uma proposta de plataforma inteligente para monitoramento e previsão de riscos à saúde pública.

A ideia é funcionar como um **Waze da Saúde Pública**, reunindo dados ambientais, climáticos e epidemiológicos para antecipar regiões com maior risco de doenças respiratórias, arboviroses e condições ambientais críticas.

O sistema foi pensado para apoiar:

- cidadãos;
- pessoas com asma, bronquite, DPOC e rinite;
- idosos, crianças e gestantes;
- gestores públicos;
- secretarias de saúde;
- defesa civil;
- hospitais;
- pesquisadores.

## Pergunta investigada

Usando bandas espectrais Sentinel-2, é possível identificar padrões ambientais e construir um score interpretável de risco respiratório/ambiental para apoiar alertas e mapas de risco do ARGUS?

## Dataset

Foi utilizado um produto Copernicus/Sentinel-2C Level-1C:

```text
S2C_MSIL1C_20260528T132231_N0512_R038_T23KLR_20260528T163849.SAFE
```

O notebook espera que essa pasta `.SAFE` esteja na raiz do projeto.

Estrutura esperada:

```text
GS - Machine Learning/
├─ saude_publica_sentinel2.ipynb
├─ Relatorio_Argus_Sentinel2.pdf
├─ saude_publica_outputs/
└─ S2C_MSIL1C_20260528T132231_N0512_R038_T23KLR_20260528T163849.SAFE/
```

## Arquivos principais

```text
saude_publica_sentinel2.ipynb
```

Notebook principal com código, análise, gráficos, métricas e interpretação.

```text
Relatorio_Argus_Sentinel2.pdf
```

Relatório final explicativo do projeto ARGUS.

```text
saude_publica_outputs/
```

Pasta com figuras, métricas, perfis das zonas ambientais, alertas simulados e mapas reduzidos.

```text
S2C_MSIL1C_20260528T132231_N0512_R038_T23KLR_20260528T163849.SAFE/
```

Produto Sentinel-2 usado como base de dados.

## Dependências

Instale as bibliotecas abaixo antes de executar o notebook:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn pillow rasterio nbformat nbclient
```

Bibliotecas usadas:

| Biblioteca | Uso |
|---|---|
| `numpy` | manipulação numérica dos arrays das imagens |
| `pandas` | tabelas, métricas e exportação de resultados |
| `matplotlib` | gráficos e mapas |
| `seaborn` | visualizações estatísticas |
| `scikit-learn` | K-Means, PCA, Random Forest e métricas |
| `pillow` | leitura dos arquivos `.jp2` |
| `rasterio` | leitura de metadados geoespaciais |
| `nbformat` | suporte à leitura do notebook |
| `nbclient` | suporte à execução do notebook |

## Como executar

1. Clone ou baixe o repositório.

2. Confirme que a pasta `.SAFE` está na raiz:

```text
S2C_MSIL1C_20260528T132231_N0512_R038_T23KLR_20260528T163849.SAFE/
```

3. Instale as dependências:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn pillow rasterio nbformat nbclient
```

4. Abra o notebook:

```text
saude_publica_sentinel2.ipynb
```

5. Execute as células em ordem.

Ao final, o notebook gera ou atualiza a pasta:

```text
saude_publica_outputs/
```

## Metodologia resumida

1. Leitura das bandas Sentinel-2.
2. Extração de metadados do produto.
3. Redimensionamento das bandas para uma grade comum.
4. Cálculo dos índices ambientais:
   - NDVI;
   - NDWI;
   - NDBI;
   - NBR;
   - BSI.
5. Criação de um score ambiental de risco respiratório de 0 a 100.
6. Classificação do score em:
   - baixo;
   - médio;
   - alto;
   - crítico.
7. Segmentação não supervisionada com K-Means.
8. Interpretação das zonas ambientais.
9. Treinamento de Random Forest como modelo auxiliar interpretável.
10. Simulação de alertas para demonstrar a lógica do produto.

## Principais resultados

- Produto: Sentinel-2C Level-1C.
- Data de aquisição: `2026-05-28T13:22:31.024Z`.
- Cobertura de nuvens: aproximadamente `13,43%`.
- Pixels válidos analisados: `236.702`.
- Melhor número de clusters: `k = 4`.
- Score médio ambiental: aproximadamente `50,13`.
- Área em risco alto: aproximadamente `19,41%`.
- Área em risco crítico: `0%`.
- R² do modelo auxiliar: aproximadamente `0,994`.

## Interpretação importante

O Sentinel-2 entra no ARGUS como uma **camada ambiental**, não como uma camada epidemiológica.

Isso significa que o notebook consegue analisar características da superfície, como vegetação, umidade, solo exposto, brilho e possíveis áreas de atenção ambiental. Porém, ele não mede diretamente casos de dengue, internações, óbitos, CO2, material particulado ou temperatura do ar.

Para uma aplicação real de previsão epidemiológica, seria necessário integrar outras fontes, como:

- DATASUS;
- INMET;
- OpenWeather;
- NASA FIRMS;
- Copernicus Atmosphere;
- dados de qualidade do ar;
- dados populacionais;
- dados de saneamento.

## Equipe

| Nome | RM |
|---|---:|
| Lucas Reis Diniz | RM552838 |
| Thiago Araújo Vieira | RM553477 |
| Vitor de Moura Nascimento | RM553806 |

