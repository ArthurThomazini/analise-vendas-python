# analise-vendas-python
import pandas as pd

# Criando base de dados simulada
dados = {
    "produto": ["A", "B", "C", "A", "B", "C"],
    "vendas": [100, 150, 200, 120, 180, 220],
    "regiao": ["SP", "RJ", "MG", "SP", "RJ", "MG"]
}

df = pd.DataFrame(dados)

# Faturamento total
print("Faturamento total:", df["vendas"].sum())

# Produto mais vendido
print("\nVendas por produto:")
print(df.groupby("produto")["vendas"].sum())

# Vendas por região
print("\nVendas por região:")
print(df.groupby("regiao")["vendas"].sum())
