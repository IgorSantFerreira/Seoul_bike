# Previsão de aluguéis de bicicletas em Seul

Este projeto estima quantas bicicletas serão alugadas a cada hora em Seul. O notebook compara um Random Forest com duas referências, a média histórica do treino e uma regressão linear. A análise também mostra em quais horários o modelo mais subestima os aluguéis.

[Abra o notebook com código, tabelas e gráficos](seoul_bike.ipynb).

## Dados e avaliação

O conjunto *Seoul Bike Sharing Demand* tem 8.760 registros horários entre dezembro de 2017 e novembro de 2018, com contagem de aluguéis, condições meteorológicas, feriados e situação de funcionamento. O CSV está incluído no repositório. [Fonte e documentação da UCI](https://archive.ics.uci.edu/dataset/560/seoul%2Bbike%2Bsharing%2Bdemand)

As métricas cobrem as horas em que o sistema estava em operação. Foram usadas 6.528 horas de dezembro de 2017 a agosto de 2018 para treino e validação temporal. As 1.937 horas de setembro a novembro de 2018 ficaram reservadas para teste. As 295 horas de fechamento registraram zero aluguéis e ficaram fora da modelagem.

## Resultados no teste

| Modelo | RMSE | MAE | R² | Viés médio |
| --- | ---: | ---: | ---: | ---: |
| Média do treino | 667,1 | 513,9 | −0,168 | −252,8 |
| Regressão linear | 423,0 | 325,6 | 0,530 | −228,8 |
| **Random Forest** | **326,3** | **233,7** | **0,721** | **−147,0** |

RMSE, MAE e viés são expressos em aluguéis por hora. O Random Forest reduziu o RMSE em cerca de 23% em relação à regressão linear. Ainda assim, previu em média 147 aluguéis a menos por hora, com subestimação mais forte nos picos de dias úteis.

A avaliação usa o clima observado como aproximação da previsão meteorológica da véspera. As métricas são retrospectivas e podem ser otimistas para uso operacional. O modelo estima aluguéis para a cidade inteira, e o histórico disponível cobre um único ano.

## Como executar

Baixe ou clone o repositório e abra um terminal na raiz. Use Python 3.13.

**Windows (PowerShell)**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

**macOS e Linux**

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab
```

No JupyterLab, abra `seoul_bike.ipynb`, selecione o kernel **Python 3 (ipykernel)** e execute todas as células em ordem com **Run → Run All Cells**. Mantenha `SeoulBikeData.csv` ao lado do notebook. A busca de hiperparâmetros e a análise de importância por permutação podem levar alguns minutos.

Para executar pelo terminal, rode o comando do seu sistema. Os resultados da nova execução serão gravados em um arquivo separado.

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 --output seoul_bike_reexecutado.ipynb seoul_bike.ipynb
```

```bash
.venv/bin/python -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 --output seoul_bike_reexecutado.ipynb seoul_bike.ipynb
```

## Atribuição dos dados

*Seoul Bike Sharing Demand*, de Sathishkumar Veerappampalayam Easwaramoorthy (2020), UCI Machine Learning Repository, DOI `10.24432/C5F62R`. O CSV é redistribuído na íntegra sob a licença Creative Commons Attribution 4.0 International. [Registro do dataset](https://doi.org/10.24432/C5F62R) · [Licença CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

A UCI indica dois artigos para contextualizar o dataset. [Sathishkumar, Park e Cho (2020)](https://doi.org/10.1016/j.comcom.2020.02.007) · [Sathishkumar e Cho (2020)](https://doi.org/10.1080/22797254.2020.1725789)
