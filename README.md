# Valor de revenda de veículos elétricos

Estudo de 3.000 veículos de 2015 a 2024. O notebook executado reúne estatísticas, gráficos, testes de grupos, tendências de mercado e regressão com avaliação fora do treino.

## Reprodução
Use Python 3.11 em ambiente virtual. Execute `python -m pip install -r requirements.txt`. Baixe o [CSV da Alura](https://cdn3.gnarususercontent.com.br/5210-projeto-cientista-dados-nivel-2/electric_vehicle_analytics%28in%29.csv) e salve como `electric_vehicle_analytics.csv` ao lado de `analise.ipynb`. Abra o notebook com `jupyter lab` e execute as células na ordem. Os resultados salvos podem ser lidos sem baixar os dados. [Fonte original indicada](https://www.kaggle.com/datasets/khushikyad001/electric-vehicle-analytics-dataset).

## Resultados e decisão

A validação cruzada em cinco partes comparou quatro valores de regularização da Ridge, três tamanhos mínimos de folha da floresta e 21 combinações de pesos. A seleção usou apenas o treino. A comparação reutiliza os 600 veículos de teste da análise original.

| Modelo | MAE (US$) | RMSE (US$) | R² |
|---|---:|---:|---:|
| Média simples original | 1.614,88 | 1.835,64 | 0,8884 |
| Ajustado (80% Ridge e 20% floresta) | 1.619,69 | 1.832,82 | 0,8887 |

A média simples permanece como referência para minimizar o MAE. A nova combinação reduziu ligeiramente o RMSE. O notebook detalha os erros regionais e propõe critérios para revisar ofertas de compra.

## Leitura dos dados

- Os testes não detectaram diferença de revenda por categoria nem associação monotônica com a quilometragem.
- A revenda média foi 22,7% maior na safra de 2024 do que na de 2015. O ano representa fabricação. A comparação não mede valorização ao longo do tempo.
- Capacidade da bateria e ano foram os atributos mais importantes para a combinação ajustada. Priorize a conferência desses campos antes de precificar.
