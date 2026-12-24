# Valor de revenda de veículos elétricos

Estudo de 3.000 veículos de 2015 a 2024. O notebook executado reúne estatísticas, gráficos, testes de grupos, tendências de mercado e regressão com avaliação fora do treino.

## Reprodução
Use Python 3.11 em ambiente virtual. Execute `python -m pip install -r requirements.txt`. Baixe o [CSV da Alura](https://cdn3.gnarususercontent.com.br/5210-projeto-cientista-dados-nivel-2/electric_vehicle_analytics%28in%29.csv) e salve como `electric_vehicle_analytics.csv` ao lado de `analise.ipynb`. Abra o notebook com `jupyter lab` e execute as células na ordem. Os resultados salvos podem ser lidos sem baixar os dados. [Fonte original indicada](https://www.kaggle.com/datasets/khushikyad001/electric-vehicle-analytics-dataset).

## Resultados
Em 600 registros de teste, a combinação de Ridge e floresta aleatória teve MAE de US$ 1.614,88 e R² de 0,8884. A vantagem sobre a floresta foi de apenas US$ 8,39 no MAE. Capacidade da bateria e ano concentram o sinal preditivo. O teste aleatório não garante a mesma precisão em anos futuros ou em outras regiões.
