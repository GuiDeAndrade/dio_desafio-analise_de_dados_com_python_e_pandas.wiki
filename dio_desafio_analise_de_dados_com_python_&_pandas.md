**01_python_basico.ipynb**

print("Olá mundo")

print("Estou aprendendo Pyhton")

"Estou aprendendo Pyrthon"

2

10 - 2

#Esse é um comentário em Python

#Multiplicação
2 * 2

#Divisão
10 / 2

a = 4
b = 6

a + b

#Criando uma variável do tipo string
frase = "Python para análise de dados"

frase[0]

frase[0:10]

frase.count("dados")

frase.lower()

frase = frase.upper()

frase.replace("PYTHON","Frases")


**02_estrutura_de_dados.ipynb**

- Estrutura de Dados

- Listas

#Criando ma lista chamada animais
animais = [1,2,3]
animais

animais = ["cachorro", "gato", 12345, 6.5]
animais

#Imprimindo o primeiro elemento da lista
animais[0]

#Imprimindo o 4 elemento da lista
animais[3]

#Substituindo o primeiro elemento da lista
animais[0] = "papagaio"

animais

#Removendo gato da lista
animais.remove("gato")

animais

len(animais)

"gato" in animais

lista = [500, 30, 300, 80, 10]

max(lista)

min(lista)

animais.append(["leão", "Cachorro"])

animais

animais.extend(["cobra", 6])

animais.count("leão")

lista.sort()

lista

- Tuplas

#As tuplas usam parênteses como sintaxe
tp = ("Banana", "Maçã", 10, 50)

#Retornando o primeiro elemento
tp[0]

#Diferente das listas as tuplas são umitáveis, o que quer dizer que não podemos alterar os seus elementos
tp[0] = "Laranja"

tp.count("Maçã")

tp[0:2]

- Dicionários

#Para criar im diconário utilizamos as {}
dc = {'Maçã':20, "Banana": 10, "Laranja": 15, "Uva": 5} #Dicionários trabalham com o conceito de chave e valor

dc

#Acessando o valor de um dicionário através da chave
dc["Maçã"]

#Atualizando o valor da Maçã
dc["Maçã"] = 25
dc

#Retornando todas as chaves do dicionário
dc.keys()

#Retornando os valores do dicionário
dc.values()

#Verificando se já existe uma chave no dicionário e caso não exista inserir
dc.setdefault("Limão", 22)

dc


**03_introducao_a_biblioteca_pandas.ipynb**

# importando a biblioteca pandas
import pandas as pd

df = pd.read_csv("/content/drive/MyDrive/Datasets/Gapminder.csv", error_bad_lines=False, sep=";")

#Visualizando as 5 primeiras linhas
df.head()

df = df.rename(columns={"country":"Pais", "continent":"continente", "year":"Ano", "lifeExp":"Expectativa de vida","pop":"Pop Total","gdpPercap":"PIB"})

df.head(10)

#Total de linhas e colunas
df.shape

df.columns

df.tail(15)

df.describe()

df["continente"].unique()

Oceania = df.loc[df["continente"] == "Oceania"]
Oceania.head()

Oceania["continente"].unique()

df.groupby("continente")["Pais"].nunique()

df.groupby("Ano")["Expectativa de vida"].mean()

df["PIB"].mean()

df["PIB"].sum()


**04_trabalhando_com_planilhas_do_excell.ipynb**

- Trabalhando com Planilhas do Excel

#Importando a biblioteca
import pandas as pd

#Leitura dos arquivos
df1 = pd.read_excel("Aracaju.xlsx")
df2 = pd.read_excel("Fortaleza.xlsx")
df3 = pd.read_excel("Natal.xlsx")
df4 = pd.read_excel("Recife.xlsx")
df5 = pd.read_excel("Salvador.xlsx")

#Juntando todos os arquivos
df = pd.concat([df1,df2,df3,df4,df5])

#Exibindo as 5 primeiras linhas
df.head()

#Exibindo as 5 últimas linhas
df.tail()

df.sample(5)

#Verificando o tipo de dado de cada coluna
df.dtypes

#Alterando o tipo de dado da coluna LojaID
df["LojaID"] = df["LojaID"].astype("object")

df.dtypes

df.head()

- Tratando valores faltantes

#Consultando linhas com valores faltantes
df.isnull().sum()

#Substituindo valores nullos pela média
df["Vendas"].fillna(df["Vendas"].mean(), inplace=True)

df["Vendas"].mean()

df.isnull().sum()

#Substituindo os valores nulos por zero
df["Vendas"].fillna(0, inplace=True)

#Apagando as linhas com valores nulos
df.dropna(inplace=True)

#Apagando as linhas com valores nulos com base apenas em 1 coluna
df.dropna(subset=["Vendas"], inplace=True)

#Removendo linhas que estejam com valores faltantes em todas as colunas
df.dropna(how="all", inplace=True)

- Criando colunas novas

#Criando a coluna de receita
df["Receita"] = df["Vendas"].mul(df["Qtde"])

df.head()

df["Receitas/Vendas"] = df["Receita"] / df["Vendas"]

df.head()

#Retornando a maior receita
df["Receita"].max()

#Retornando a menor receita
df["Receita"].min()

#nlargest
df.nlargest(3, "Receita")

#nsmallest
df.nsmallest(3, "Receita")

#Agrupamento por cidade
df.groupby("Cidade")["Receita"].sum()

#Ordenando o conjunto de dados
df.sort_values("Receita", ascending=False).head(10)

- Trabalhando com datas

#Transformando a coluna de data em tipo inteiro
df["Data"] = df["Data"].astype("int64")

#Verificando o tipo de cada coluna
df.dtypes

#Transformando a coluna de data em data
df["Data"] = pd.to_datetime(df["Data"])

df.dtypes

#Agrupamento por ano
df.groupby(df["Data"].dt.year)["Receita"].sum()

#Criando uma nova coluna com o ano
df["Ano_Venda"] = df["Data"].dt.year

df.sample(5)

#Extraindo o mês e o dia
df["mes_venda"], df["dia_venda"] = (df["Data"].dt.month, df["Data"].dt.day)

df.sample(5)

#Retornando a data mais antiga
df["Data"].min()

#Calculando a diferença de dias
df["diferenca_dias"] = df["Data"] - df["Data"].min()

df.sample(5)

#Criando a coluna de trimestre
df["trimestre_venda"] = df["Data"].dt.quarter

df.sample(5)

#Filtrando as vendas de 2019 do mês de março
vendas_marco_2019 = df.loc[(df["Data"].dt.year == 2019) & (df["Data"].dt.month == 3)]

vendas_marco_2019

- Visualização de dados

df["LojaID"].value_counts(ascending=False)

#Grafico de barras
df["LojaID"].value_counts(ascending=False).plot.bar()

#Grafico de barras horizontais
df["LojaID"].value_counts().plot.barh()

#Grafico de barras horizontais
df["LojaID"].value_counts(ascending=True).plot.barh();

#Grafico de Pizza
df.groupby(df["Data"].dt.year)["Receita"].sum().plot.pie();

#Total de vendas por cidade
df["Cidade"].value_counts()

#Adicionando um título e alterando o nome dos eixos
import matplotlib.pyplot as plt
df["Cidade"].value_counts().plot.bar(title="Total vendas por Cidade")
plt.xlabel("Cidade")
plt.ylabel("Total Vendas")

#Alterando a cor
df["Cidade"].value_counts().plot.bar(title="Total vendas por Cidade", color="red")
plt.xlabel("Cidade")
plt.ylabel("Total Vendas")

#Alterando o estilo
plt.style.use("ggplot")

df.groupby(df["mes_venda"])["Qtde"].sum().plot(title = "Total Produtos Vendidos x Mes")
plt.xlabel("Mês")
plt.ylabel("Total Produtos Vendidos");
plt.legend()

df.groupby(df["mes_venda"])["Qtde"].sum()

#Selecionando apenas as vendas de 2019
df_2019 = df[df["Ano_Venda"] == 2019]

df_2019.groupby(df_2019["mes_venda"])["Qtde"].sum()

#Total produtos vendidos por mês
df_2019.groupby(df_2019["mes_venda"])["Qtde"].sum().plot(marker = "o")
plt.xlabel("Mês")
plt.ylabel("Total Produtos Vendidos")
plt.legend();

#Histograma
plt.hist(df["Qtde"], color="orangered")

plt.scatter(x=df_2019["dia_venda"], y = df_2019["Receita"]);

#Salvando em png
df_2019.groupby(df_2019["mes_venda"])["Qtde"].sum().plot(marker = 'v')
plt.title("Quantidade de produtos vendidos x mês")
plt.xlabel("Mês")
plt.ylabel("Total Produtos Vendidos");
plt.legend()
plt.savefig("grafico QTDE x MES.png")


**05_analise_exploratoria.ipynb**

#Importando as bibliotecas
import pandas as pd
import matplotlib.pyplot as plt
plt.style.use("seaborn")

#Upload de arquivo
from google.colab import files
arq = files.upload()

#Criando nosso DataFrame
df = pd.read_excel("AdventureWorks.xlsx")

#Criando nosso DataFrame
df = pd.read_excel("AdventureWorks.xlsx")

#Quantidade de linhas e colunas
df.shape

#VErificando os tipos de dados
df.dtypes

#Qual a receita total?
df["Valor Venda"].sum()

#Qual o custo Total?
df["custo"] = df["Custo Unitário"].mul(df["Quantidade"]) #Criando a coluna de custo

df.head(1)

#Qual o custo total?
round(df["custo"].sum(), 2)

#Agora que temos a receita e custo e o total, podemos achar o Lucro total
#Vamos criar uma coluna de Lucro que será Receita - Custo
df["lucro"] = df["Valor Venda"] - df["custo"]

df.head(1)

#Total Lucro
round(df["lucro"].sum(), 2)

#Criando uma coluna com total de dias para enviar o produto
df["Tempo_envio"] = df["Data Envio"] - df["Data Venda"]

df.head(1)

- Agora, queremos saber a média do tempo de envio para cada Marca, e para isso precisamos tranformar a coluna Tempo_envio em numérica

#Extraindo apenas os dias
df["Tempo_envio"] = (df["Data Envio"] - df["Data Venda"]).dt.days

df.head(1)

#Verificando o tipo da coluna Tempo_envio
df["Tempo_envio"].dtype

#Média do tempo de envio por Marca
df.groupby("Marca")["Tempo_envio"].mean()

- Missing Values

#Verificando se temos dados faltantes
df.isnull().sum()

- E, se a gente quiser saber o Lucro por Ano e Por Marca?

#Vamos agrupar por ano e marca
df.groupby([df["Data Venda"].dt.year, "Marca"])["lucro"].sum()

pd.options.display.float_format = '{:20,.2f}'.format

#Resetando o index
lucro_ano = df.groupby([df["Data Venda"].dt.year, "Marca"])["lucro"].sum().reset_index()
lucro_ano

#Qual o total de produtos vendidos?
df.groupby("Produto")["Quantidade"].sum().sort_values(ascending=False)

#Gráfico Total de produtos vendidos
df.groupby("Produto")["Quantidade"].sum().sort_values(ascending=True).plot.barh(title="Total Produtos Vendidos")
plt.xlabel("Total")
plt.ylabel("Produto");

df.groupby(df["Data Venda"].dt.year)["lucro"].sum().plot.bar(title="Lucro x Ano")
plt.xlabel("Ano")
plt.ylabel("Receita");

df.groupby(df["Data Venda"].dt.year)["lucro"].sum()

#Selecionando apenas as vendas de 2009
df_2009 = df[df["Data Venda"].dt.year == 2009]

df_2009.head()

df_2009.groupby(df_2009["Data Venda"].dt.month)["lucro"].sum().plot(title="Lucro x Mês")
plt.xlabel("Mês")
plt.ylabel("Lucro");

df_2009.groupby("Marca")["lucro"].sum().plot.bar(title="Lucro x Marca")
plt.xlabel("Marca")
plt.ylabel("Lucro")
plt.xticks(rotation='horizontal');

df_2009.groupby("Classe")["lucro"].sum().plot.bar(title="Lucro x Xlasse")
plt.xlabel("Classe")
plt.ylabel("Lucro")
plt.xticks(rotation='horizontal');

df["Tempo_envio"].describe()

#Gráfico de boxplot
plt.boxplot(df["Tempo_envio"]);

#Histograma
plt.hist(df["Tempo_envio"]);

#Tempo mínimmo de envio
df["Tempo_envio"].min()

#Tempo máximo de envio
df['Tempo_envio'].max()

#Identificando o Outlier
df[df["Tempo_envio"] == 20]

df.to_csv("df_vendas_novo.csv", index=False)
