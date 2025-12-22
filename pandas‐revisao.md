## PANDAS - REVISÃO

Fatos importantes a saber:


DataFrames: É uma estrutura de dados bidimensional construída com linhas e colunas, que é mais semelhante a uma planilha do Excel.
pandas: Este nome é derivado do termo “dados em painel”, que são termos econométricos de conjuntos de dados.

Para que servem os Pandas?
Com o pandas, você pode executar uma ampla variedade de operações de dados, incluindo

Ler e gravar dados de vários formatos de arquivo, como CSV, Excel e bancos de dados SQL.
Limpeza e preparação de dados manipulando valores ausentes e filtrando entradas.
Mesclar e unir vários conjuntos de dados perfeitamente.
Remodelagem de dados por meio de operações de pivotamento e empilhamento.
Realizar análises estatísticas e gerar estatísticas descritivas.
Visualização de dados com recursos de plotagem integrados.

Importing Pandas
After the Pandas have been installed in the system, we need to import the library. This module is generally imported as follows:

import pandas as pd

Data Structures in Pandas Library
Pandas generally provide two data structures for manipulating data. They are:

Series
DataFrame

Criando Series

import pandas as pd 
import numpy as np

# Creating empty series 
ser = pd.Series() 
print("Pandas Series: ", ser) 

# simple array de um array
data = np.array(['g', 'e', 'e', 'k', 's']) 
  
ser = pd.Series(data) 
print("Pandas Series:\n", ser)

# criando series de listas

# a simple list
list = ['g', 'e', 'e', 'k', 's']
 
# create series form a list
ser = pd.Series(list)
print(ser)

# criando serie de dicionarios


import pandas as pd
 
# a simple dictionary
dict = {'Geeks': 10,
        'for': 20,
        'geeks': 30}
 
# create series from dictionary
ser = pd.Series(dict)
 
print(ser)

# Creating a series from Scalar value

import pandas as pd

import numpy as np

# giving a scalar value with index
ser = pd.Series(10, index=[0, 1, 2, 3, 4, 5])

print(ser)


# criando series de funcoes

import pandas as pd
import numpy as np
 
# series with numpy linspace()
ser1 = pd.Series(np.linspace(3, 33, 3))
print(ser1)
 
# series with numpy linspace()
ser2 = pd.Series(np.linspace(1, 100, 10))
print(& quot
       \n"       , ser2)
       
# Creating a Series using range function:

# code
import pandas as pd
ser=pd.Series(range(10))
print(ser)


# Creating a Series using for loop and list comprehension:
import pandas as pd
ser=pd.Series(range(1,20,3), index=[x for x in 'abcdefg'])
print(ser)

# Creating a Series using mathematical expressions:
import pandas as pd
import numpy as np
ser=np.arange(10,15)
serobj=pd.Series(data=ser*5,index=ser)
print(serobj)

Accessing elements of a Pandas Series

# import pandas and numpy
import pandas as pd
import numpy as np

# creating simple array
data = np.array(['g', 'e', 'e', 'k', 's', 'f',
                 'o', 'r', 'g', 'e', 'e', 'k', 's'])
ser = pd.Series(data)
# retrieve the first element
print(ser[0])

# Accessing First 5 Elements of Series
print(ser[:5])

# Accessing Last 10 Elements of Series
print(ser[-10:])

# Accessing First 5 Elements of Series in nba.csv File

# making data frame
df2 = pd.read_csv("nba.csv")

ser2 = pd.Series(df2['Name'])
ser2.head(10)

# Accessing a Single Element Using index Label
# creating simple array
data = np.array(['g', 'e', 'e', 'k', 's', 'f',
                 'o', 'r', 'g', 'e', 'e', 'k', 's'])
ser = pd.Series(data, index=[10, 11, 12, 13, 14,
                             15, 16, 17, 18, 19, 20, 21, 22])

# accessing a element using index element
print(ser[16])

# Accessing a Multiple Element Using index Label

print(ser[[10, 11, 12, 13, 14]])

# Access Multiple Elements by Providing Label of Index

ser3 = pd.Series(np.arange(3, 9), index=['a', 'b', 'c', 'd', 'e', 'f'])

print(ser3[['a', 'd']])

# Accessing a Multiple Element Using Index Label in nba.csv File

# importing pandas module
import pandas as pd

# making data frame
df = pd.read_csv("nba.csv")

ser = pd.Series(df['Name'])
ser.head(10)

Binary operations on Pandas DataFrame and Series

Arithmetic Operations on Series

import pandas as pd
s1 = pd.Series([10, 20, 30], index=['a', 'b', 'c'])
s2 = pd.Series([1, 2, 3], index=['a', 'b', 'c'])

# Adding the two Series
result = s1 + s2
print(result)


import pandas as pd
s1 = pd.Series([10, 20, 30])
s2 = pd.Series([10, 25, 30])

# Comparing the two Series
result = s1 == s2
print(result)



Binary Operations on Pandas DataFrame

import pandas as pd
df1 = pd.DataFrame({'A': [10, 20, 30], 'B': [40, 50, 60]})
df2 = pd.DataFrame({'A': [1, 2, 3], 'B': [4, 5, 6]})

# Subtracting the DataFrames
result = df1 - df2
print(result)


import pandas as pd
df1 = pd.DataFrame({'A': [10, 20, 30], 'B': [40, 50, 60]})
df2 = pd.DataFrame({'A': [5, 15, 35], 'B': [30, 60, 55]})

# Checking if elements of df1 are greater than df2
result = df1 > df2
print(result)


Logical Operations on DataFrame and Series

import pandas as pd
s1 = pd.Series([True, False, True])
s2 = pd.Series([False, False, True])

# Applying logical AND
result = s1 & s2
print(result)


Handling Missing Data in Binary Operations

import pandas as pd 
df1 = pd.DataFrame({'A': [1, 2, None], 'B': [4, None, 6]})
df2 = pd.DataFrame({'A': [1, None, 3], 'B': [None, 5, 6]})

# Adding the DataFrames
result = df1 + df2
print(result)


Pandas Series Index() Methods

Ex:

# importing pandas as pd
import pandas as pd

# Creating the Series
series = pd.Series(['New York', 'Chicago', 'Toronto', 'Lisbon'])

# Print the series
print(series)


# Creating the row axis labels
series.index = ['City 1', 'City 2', 'City 3', 'City 4'] 

# Print the series
print(series)

We can also assign duplicate or nonunique indexes in pandas.

# Creating the row axis labels
series.index = ['City 1', 'City 1', 'City 3', 'City 3'] 

# Print the series
print(series)


Find element’s index in pandas Series

# importing pandas as pd
import pandas as pd

Date = ['1/1/2018', '2/1/2018', '3/1/2018', '4/1/2018']
Index_name = ['Day 1', 'Day 2', 'Day 3', 'Day 4']

# Creating the Series
sr = pd.Series(data = Date,        # Series Data
              index = Index_name   # Index
              )             

# Print the series
print(sr)

Create a series from array without index.

# importing Pandas & numpy 
import pandas as pd 
import numpy as np 

# numpy array 
data = np.array(['a', 'b', 'c', 'd', 'e']) 

# creating series 
s = pd.Series(data) 
print(s) 

Create a series from array with index.

# importing Pandas & numpy 
import pandas as pd 
import numpy as np 

# numpy array 
data = np.array(['a', 'b', 'c', 'd', 'e']) 

# creating series 
s = pd.Series(data, index =[1000, 1001, 1002, 1003, 1004]) 
print(s) 


Criando dataframes

import pandas as pd 
  
# Calling DataFrame constructor a partir de lista
df = pd.DataFrame() 
print(df)

# list of strings 
lst = ['Geeks', 'For', 'Geeks', 'is', 'portal', 'for', 'Geeks'] 
  
# Calling DataFrame constructor on list 
df = pd.DataFrame(lst) 
print(df)

Outro exemplo

# import pandas as pd
import pandas as pd

# Calling DataFrame constructor
df = pd.DataFrame()

print(df)

Mais um:

# Python code demonstrate creating 
# DataFrame from dict narray / lists 
# By default addresses.

import pandas as pd

# initialise data of lists.
data = {'Name':['Tom', 'nick', 'krish', 'jack'], 'Age':[20, 21, 19, 18]}

# Create DataFrame
df = pd.DataFrame(data)

# Print the output.
print(df)


Criando um dataframe a partir de um dicionario

# importing pandas as pd
import pandas as pd

# dictionary of lists
dict = {'name':["aparna", "pankaj", "sudhir", "Geeku"],
		'degree': ["MBA", "BCA", "M.Tech", "MBA"],
		'score':[90, 40, 80, 98]}

df = pd.DataFrame(dict)

print(df)

Accessing and Modifying the Index

import pandas as pd

data = {'Name': ['John', 'Alice', 'Bob', 'Eve', 'Charlie'],
        'Age': [25, 30, 22, 35, 28],
        'Gender': ['Male', 'Female', 'Male', 'Female', 'Male'],
        'Salary': [50000, 55000, 40000, 70000, 48000]}

df = pd.DataFrame(data)
print(df.index)  # Accessing the index


Setting a Custom Index

# Set 'Name' column as the index
df_with_index = df.set_index('Name')
print(df_with_index)


Resetting the Index

# Reset the index back to the default integer index
df_reset = df.reset_index()
print(df_reset)


Indexing with loc

The loc[] method in pandas allows to access rows and columns of a dataFrame using their labels, making it easy to retrieve specific data points.

row = df.loc['Alice']
print(row)


Changing the Index

# Set 'Age' as the new index
df_with_new_index = df.set_index('Age')
print(df_with_new_index)


Pandas Access DataFrame

Ex:

import pandas as pd

data = {'Name': ['John', 'Alice', 'Bob', 'Eve', 'Charlie'], 
        'Age': [25, 30, 22, 35, 28], 
        'Gender': ['Male', 'Female', 'Male', 'Female', 'Male'], 
        'Salary': [50000, 55000, 40000, 70000, 48000]}

df = pd.DataFrame(data)
# Display the entire DataFrame
print(df)


Output
      Name  Age  Gender  Salary
0     John   25    Male   50000
1    Alice   30  Female   55000
2      Bob   22    Male   40000
3      Eve   35  Female   70000
4  Charlie   28    Male   48000

Accessing Columns From DataFrame

# Access the 'Age' column
age_column = df['Age']
print(age_column)


Accessing Rows by Index

To access specific rows in a DataFrame, you can use iloc (for positional indexing) or loc (for label-based indexing). These methods allow you to retrieve rows based on their index positions or labels.

# Access the row at index 1 (second row)
second_row = df.iloc[1]
print(second_row)


Output
Name       Alice
Age           30
Gender    Female
Salary     55000
Name: 1, dtype: object

Accessing Multiple Rows or Columns

# Access the first three rows and the 'Name' and 'Age' columns
subset = df.loc[0:2, ['Name', 'Age']]
print(subset)


Output
    Name  Age
0   John   25
1  Alice   30
2    Bob   22

Accessing Rows Based on Conditions

# Access rows where 'Age' is greater than 25
filtered_data = df[df['Age'] > 25]
print(filtered_data)


Output
      Name  Age  Gender  Salary
1    Alice   30  Female   55000
3      Eve   35  Female   70000
4  Charlie   28    Male   48000

Accessing Specific Cells with at and iat

If you need to access a specific cell, you can use the .at[] method for label-based indexing and the .iat[] method for integer position-based indexing. These are optimized for fast access to single values.

# Access the 'Salary' of the row with label 2
salary_at_index_2 = df.at[2, 'Salary']
print(salary_at_index_2)


Output
40000

Indexing and Selecting Data with Pandas

Indexing Data using the [] Operator

Selecting a Single Column

import pandas as pd

# Load the data
data = pd.read_csv("nba.csv", index_col="Name")
print("Dataset")
display(data.head(5))

# Select a single column
first = data["Age"]
print("\nSingle Column selected from Dataset")
display(first.head(5))

Selecting Multiple Columns

first = data[["Age", "College", "Salary"]]
print("\nMultiple Columns selected from Dataset")
display(first.head(5))  


Pandas offers several indexing methods to efficiently extract elements, rows, and columns from a DataFrame. These methods, while similar, have distinct behaviors. The four main types of indexing in Pandas are:

DataFrame[]: Known as the indexing operator, used for basic selection.
DataFrame.loc[]: Label-based indexing for selecting data by row/column labels.
DataFrame.iloc[]: Position-based indexing for selecting data by row/column integer positions.

Together, these indexing methods, also called “indexers,” are the most common ways to access data in a Pandas DataFrame.

Indexing a DataFrame using .loc[ ]

Selecting a single row

# importing pandas package
import pandas as pd

# making data frame from csv file
data = pd.read_csv("nba.csv", index_col ="Name")

# retrieving row by loc method
first = data.loc["Avery Bradley"]
second = data.loc["R.J. Hunter"]


print(first, "\n\n\n", second)


Selecting multiple rows

# Select multiple rows
first = data.loc[["Avery Bradley", "R.J. Hunter"]]
display(first)


Selecting Specific Rows and Columns

# Select two rows and three columns
first = data.loc[["Avery Bradley", "R.J. Hunter"], ["Team", "Number", "Position"]]
print(first)


Selecting all of the rows and some columns

# Select all rows and specific columns
first = data.loc[:, ["Team", "Number", "Position"]]
print(first)


Indexing a DataFrame using .iloc[ ]

import pandas as pd
data = pd.read_csv("nba.csv", index_col="Name")

# Select a single row by position
row2 = data.iloc[3]
print(row2)


# Select multiple rows by position
row2 = data.iloc[[3, 5, 7]]
display(row2)


# Select two rows and two columns by position
row2 = data.iloc[[3, 4], [1, 2]]
print(row2)


# Select all rows and specific columns
row2 = data.iloc[:, [1, 2]]
print(row2)


Function	Description
DataFrame.head()	Return top n rows of a DataFrame.
DataFrame.tail()	Return bottom n rows of a DataFrame.
DataFrame.at[]	Access a single value for a row/column label pair.
DataFrame.iat[]	Access a single value for a row/column pair by integer position.
DataFrame.lookup()	Label-based “fancy indexing” function for DataFrame.
DataFrame.pop()	Return item and drop from DataFrame.
DataFrame.xs()

Return a cross-section (row(s) or column(s)) from the DataFrame.
DataFrame.get()	Get item from object for given key (e.g., DataFrame column).
DataFrame.isin()	Return a boolean DataFrame showing whether each element is contained in values.
DataFrame.where()	Return an object of the same shape with entries from self where cond is True, otherwise from other.
DataFrame.mask()	Return an object of the same shape with entries from self where cond is False, otherwise from other.
DataFrame.query()	Query the columns of a DataFrame with a boolean expression.
DataFrame.insert()	Insert a column into DataFrame at a specified location.

Slicing Pandas Dataframe

O Slicing Pandas DataFrames é uma técnica poderosa, permitindo a extração de subconjuntos de dados específicos com base em posições inteiras. Neste artigo, vamos entender exemplos que mostram o fatiamento de linhas e colunas, seleção de células e condições booleanas.

Fatiando Pandas Dataframe
Com a ajuda do Pandas, podemos executar o fatiamento no Dataframe. O fatiamento em dataframes do Pandas usando iloc[] é uma técnica poderosa em Python para extrair subconjuntos específicos de dados. O iloc[] método permite que você localize e extraia linhas e colunas com base em suas posições inteiras.

Para executar o fatiamento com iloc[] , você especifica os índices de linha e coluna que deseja incluir no seu dataframe fatiado. A sintaxe é semelhante ao fatiamento de array tradicional, tornando-o intuitivo para usuários do Python. Por exemplo, df.iloc[1:5, 2:4] extrai as linhas 2 a 5 e as colunas 3 a 4 do dataframe.

O fatiamento de um DataFrame no Pandas inclui as seguintes etapas:

Criar um DataFrame
Fatie o DataFrame

import pandas as pd

# Initializing the nested list with Data set
player_list = [['M.S.Dhoni', 36, 75, 5428000],
               ['A.B.D Villers', 38, 74, 3428000],
               ['V.Kohli', 31, 70, 8428000],
               ['S.Smith', 34, 80, 4428000],
               ['C.Gayle', 40, 100, 4528000],
               ['J.Root', 33, 72, 7028000],
               ['K.Peterson', 42, 85, 2528000]]

# creating a pandas dataframe
df = pd.DataFrame(player_list, columns=['Name', 'Age', 'Weight', 'Salary'])
df # data frame before slicing


Saída:

Nome Idade Peso Salário 
0 MSDhoni 36 75 5428000 
1 ABD Villers 38 74 3428000 
2 V.Kohli 31 70 8428000 
3 S.Smith 34 80 4428000 
4 C.Gayle 40 100 4528000 
5 J.Root 33 72 7028000 
6 K.Peterson 42 85 2528000

1. Fatiar usando iloc

# Slicing rows in data frame
df1 = df.iloc[0:4]

# data frame after slicing
df1


Nome Idade Peso Salário 
0 MSDhoni 36 75 5428000 
1 ABD Villers 38 74 3428000 
2 V.Kohli 31 70 8428000 
3 S.Smith 34 80 4428000

B. Fatiando colunas em dataframe em python

# Slicing columnss in data frame
df1 = df.iloc[:, 0:2]

# data frame after slicing
df1


Nome Idade 
0 MSDhoni 36 
1 ABD Villers 38 
2 V.Kohli 31 
3 S.Smith 34 
4 C.Gayle 40 
5 J.Root 33 
6 K.Peterson 42

C. Selecionando uma célula específica em um Dataframe em Python

specific_cell_value = df.iloc[2, 3]  # Row 2, Column 3 (Salary)
print("Specific Cell Value:", specific_cell_value)

Valor específico da célula: 8428000

D. Usando condições booleanas em Dataframe em Python

filtered_data = df[df['Age'] > 35].iloc[:, :]  # Select rows where Age is greater than 35
print("\nFiltered Data based on Age > 35:\n", filtered_data)

Saída:

Dados filtrados com base na idade > 35: 
     Nome     Idade   Peso Salário 
0    MSDhoni  36      75   5428000 
1 ABD Villers 38      74   3428000 
4 C.Gayle     40     100   4528000 
6 K.Peterson  42      85   2528000

2. Fatiando usando loc[]
Também podemos implementar o fatiamento por meio de loc, mas há algumas limitações:

loc depende de rótulos e, se seu DataFrame tiver rótulos personalizados, você precisa ter cuidado com a forma como os especifica.
Se os rótulos forem inteiros, pode haver confusão entre o uso de posições inteiras e os rótulos reais.

Para isso, precisamos definir o índice como rótulos manualmente com o seguinte código:

df_custom = df.set_index('Name')
df_custom


Saída:
Nome Idade Peso Salário     
MSDhoni 36 75 5428000 
A.BD Villers 38 74 3428000 
V.Kohli 31 70 8428000 
S.Smith 34 80 4428000 
C.Gayle 40 100 4528000 
J.Root 33 72 7028000 
K.Peterson 42 85 2528000

A. Cortando linhas em Dataframe em Python
sliced_rows_custom = df_custom.loc['A.B.D Villers':'S.Smith']
sliced_rows_custom

B. Selecionando célula especificada em Dataframe em Python
specific_cell_value = df_custom.loc['V.Kohli', 'Salary']
print("\nValue of the Specific Cell (V.Kohli, Salary):", specific_cell_value)

Conclusão
Em resumo, tanto iloc[] quanto loc[] fornecem capacidades de fatiamento versáteis no Pandas. Enquanto iloc[] é baseado em inteiros, loc[] depende de rótulos, exigindo consideração cuidadosa ao trabalhar com índices personalizados ou tipos de dados mistos.

Filtrar Pandas Dataframe com múltiplas condições

O motivo é que o dataframe pode ter várias colunas e várias linhas. A exibição seletiva de colunas com linhas limitadas é sempre a visão esperada dos usuários. Para atender às expectativas do usuário e também ajudar em cenários de aprendizado profundo de máquina, a filtragem do dataframe Pandas com várias condições é muito necessária.

Criando um dataframe de amostra para prosseguir

# import module
import pandas as pd

# assign data
dataFrame = pd.DataFrame({'Name': [' RACHEL  ', ' MONICA  ', ' PHOEBE  ',
                                   '  ROSS    ', 'CHANDLER', ' JOEY    '],
                          
                          'Age': [30, 35, 37, 33, 34, 30],
                          
                          'Salary': [100000, 93000, 88000, 120000, 94000, 95000],
                          
                          'JOB': ['DESIGNER', 'CHEF', 'MASUS', 'PALENTOLOGY',
                                  'IT', 'ARTIST']})

# display dataframe
display(dataFrame)


Filtrar Pandas Dataframe com múltiplas condições usando loc

# import module
import pandas as pd

# assign data
dataFrame = pd.DataFrame({'Name': [' RACHEL  ', ' MONICA  ', ' PHOEBE  ',
                                   '  ROSS    ', 'CHANDLER', ' JOEY    '],
                          
                          'Age': [30, 35, 37, 33, 34, 30],
                          
                          'Salary': [100000, 93000, 88000, 120000, 94000, 95000],
                          
                          'JOB': ['DESIGNER', 'CHEF', 'MASUS', 'PALENTOLOGY',
                                  'IT', 'ARTIST']})
# filter dataframe
display(dataFrame.loc[(dataFrame['Salary']>=100000) & (dataFrame['Age']< 40) & (dataFrame['JOB'].str.startswith('D')),
                    ['Name','JOB']])

Filtrar Pandas Dataframe usando NumPy

# import module
import pandas as pd
import numpy as np

# assign data
dataFrame = pd.DataFrame({'Name': [' RACHEL  ', ' MONICA  ', ' PHOEBE  ',
                                   '  ROSS    ', 'CHANDLER', ' JOEY    '],
                          
                          'Age': [30, 35, 37, 33, 34, 30],
                          
                          'Salary': [100000, 93000, 88000, 120000, 94000, 95000],
                          
                          'JOB': ['DESIGNER', 'CHEF', 'MASUS', 'PALENTOLOGY',
                                  'IT', 'ARTIST']})

# filter dataframe                                   
filtered_values = np.where((dataFrame['Salary']>=100000) & (dataFrame['Age']< 40) & (dataFrame['JOB'].str.startswith('D')))
print(filtered_values)
display(dataFrame.loc[filtered_values])

Filtrar Pandas Dataframe usando consulta (eval e query funcionam apenas com colunas)

Nessa abordagem, obtemos todas as linhas com Salário menor ou igual a 100000 e Idade < 40, e seu JOB começa com 'C' do dataframe. É só consultar as colunas de um DataFrame com uma ou mais expressões booleanas e, se forem múltiplas, ele tem & condição no meio.

# import module
import pandas as pd

# assign data
dataFrame = pd.DataFrame({'Name': [' RACHEL  ', ' MONICA  ', ' PHOEBE  ',
                                   '  ROSS    ', 'CHANDLER', ' JOEY    '],
                          
                          'Age': [30, 35, 37, 33, 34, 30],
                          
                          'Salary': [100000, 93000, 88000, 120000, 94000, 95000],
                          
                          'JOB': ['DESIGNER', 'CHEF', 'MASUS', 'PALENTOLOGY',
                                  'IT', 'ARTIST']})

# filter dataframe 
display(dataFrame.query('Salary  <= 100000 & Age < 40 & JOB.str.startswith("C").values'))


Padrão de indexação booleana do Pandas para múltiplas condições (“indexação booleana” funciona apenas com valores em uma coluna)

# import module
import pandas as pd

# assign data
dataFrame = pd.DataFrame({'Name': [' RACHEL  ', ' MONICA  ', ' PHOEBE  ',
                                   '  ROSS    ', 'CHANDLER', ' JOEY    '],
                          
                          'Age': [30, 35, 37, 33, 34, 30],
                          
                          'Salary': [100000, 93000, 88000, 120000, 94000, 95000],
                          
                          'JOB': ['DESIGNER', 'CHEF', 'MASUS', 'PALENTOLOGY',
                                  'IT', 'ARTIST']})

# filter dataframe 
display(dataFrame[(dataFrame['Salary']>=100000) & (dataFrame['Age']<40) & dataFrame['JOB'].str.startswith('P')][['Name','Age','Salary']])

Estamos mencionando uma lista de colunas que precisam ser recuperadas junto com as condições booleanas e, como muitas condições, ela tem '&'.

Avaliar várias condições (“eval” e “query” funcionam apenas com colunas)

Aqui, obtemos todas as linhas com Salário menor ou igual a 100000 e Idade < 40 e seu TRABALHO começa com 'A' do dataframe. 

# filter dataframe 
display(dataFrame[dataFrame.eval("Salary <=100000 & (Age <40) & JOB.str.startswith('A').values")])

Python | Pandas Merging, Joining, and Concatenating

Concatenating DataFrame
In order to concat dataframe, we use concat() function which helps in concatenating a dataframe. We can concat a dataframe in many different ways, they are:

Concatenating DataFrame using .concat()
Concatenating DataFrame by setting logic on axes
Concatenating DataFrame using .append()
Concatenating DataFrame by ignoring indexes
Concatenating DataFrame with group keys
Concatenating with mixed ndims

Ex:

# importing pandas module
import pandas as pd

# Define a dictionary containing employee data
data1 = {'Name': ['Jai', 'Princi', 'Gaurav', 'Anuj'],
         'Age': [27, 24, 22, 32],
         'Address': ['Nagpur', 'Kanpur', 'Allahabad', 'Kannuaj'],
         'Qualification': ['Msc', 'MA', 'MCA', 'Phd']}

# Define a dictionary containing employee data
data2 = {'Name': ['Abhi', 'Ayushi', 'Dhiraj', 'Hitesh'],
         'Age': [17, 14, 12, 52],
         'Address': ['Nagpur', 'Kanpur', 'Allahabad', 'Kannuaj'],
         'Qualification': ['Btech', 'B.A', 'Bcom', 'B.hons']}

# Convert the dictionary into DataFrame
df = pd.DataFrame(data1, index=[0, 1, 2, 3])

# Convert the dictionary into DataFrame
df1 = pd.DataFrame(data2, index=[4, 5, 6, 7])

print(df, "\n\n", df1)


Now we apply .concat function in order to concat two dataframe.

# using a .concat() method
frames = [df, df1]

res1 = pd.concat(frames)
res1

Concatenating DataFrame by setting logic on axes :

# applying concat with axes
# join = 'inner'
res2 = pd.concat([df, df1], axis=1, join='inner')

res2

Now we set axes join = outer for union of dataframe.

# using a .concat for
# union of dataframe
res2 = pd.concat([df, df1], axis=1, sort=False)

res2

Now we used a specific index, as passed to the join_axes argument

# using join_axes
res3 = pd.concat([df, df1], axis=1, join_axes=[df.index])
 
res3

Concatenating DataFrame using .append()

# using append function

res = df.append(df1)
res

Concatenating DataFrame by ignoring indexes :

# using ignore_index
res = pd.concat([df, df1], ignore_index=True)
 
res

Concatenating DataFrame with group keys :

# using keys 
frames = [df, df1 ]
 
res = pd.concat(frames, keys=['x', 'y'])
res


Concatenating with mixed ndims :

User can concatenate a mix of Series and DataFrame. The Series will be transformed to DataFrame with the column name as the name of the Series.

# importing pandas module
import pandas as pd 
 
# Define a dictionary containing employee data 
data1 = {'Name':['Jai', 'Princi', 'Gaurav', 'Anuj'], 
        'Age':[27, 24, 22, 32], 
        'Address':['Nagpur', 'Kanpur', 'Allahabad', 'Kannuaj'], 
        'Qualification':['Msc', 'MA', 'MCA', 'Phd']} 
   
# Convert the dictionary into DataFrame  
df = pd.DataFrame(data1,index=[0, 1, 2, 3])
 
# creating a series
s1 = pd.Series([1000, 2000, 3000, 4000], name='Salary')
 
print(df, "\n\n", s1) 

Now we are going to mix Series and dataframe together.

# combining series and dataframe
res = pd.concat([df, s1], axis=1)
 
res


Merging DataFrame

# importing pandas module
import pandas as pd 
 
# Define a dictionary containing employee data 
data1 = {'key': ['K0', 'K1', 'K2', 'K3'],
         'Name':['Jai', 'Princi', 'Gaurav', 'Anuj'], 
        'Age':[27, 24, 22, 32],} 
   
# Define a dictionary containing employee data 
data2 = {'key': ['K0', 'K1', 'K2', 'K3'],
         'Address':['Nagpur', 'Kanpur', 'Allahabad', 'Kannuaj'], 
        'Qualification':['Btech', 'B.A', 'Bcom', 'B.hons']} 
 
# Convert the dictionary into DataFrame  
df = pd.DataFrame(data1)
 
# Convert the dictionary into DataFrame  
df1 = pd.DataFrame(data2) 
  
 
print(df, "\n\n", df1) 


Now we are using .merge() with one unique key combination.

# using .merge() function
res = pd.merge(df, df1, on='key')
 
res


Now we merge dataframe using multiple keys.

# merging dataframe using multiple keys
res1 = pd.merge(df, df1, on=['key', 'key1'])
 
res1


Merging dataframe using how in an argument:

MERGE METHOD	JOIN NAME		DESCRIPTION
left	        LEFT OUTER JOIN		Use keys from left frame only
right	        RIGHT OUTER JOIN	Use keys from right frame only
outer		FULL OUTER JOIN		Use union of keys from both frames
inner		INNER JOIN		Use intersection of keys from both frames

# importing pandas module
import pandas as pd 
 
# Define a dictionary containing employee data 
data1 = {'key': ['K0', 'K1', 'K2', 'K3'],
         'key1': ['K0', 'K1', 'K0', 'K1'],
         'Name':['Jai', 'Princi', 'Gaurav', 'Anuj'], 
        'Age':[27, 24, 22, 32],} 
   
# Define a dictionary containing employee data 
data2 = {'key': ['K0', 'K1', 'K2', 'K3'],
         'key1': ['K0', 'K0', 'K0', 'K0'],
         'Address':['Nagpur', 'Kanpur', 'Allahabad', 'Kannuaj'], 
        'Qualification':['Btech', 'B.A', 'Bcom', 'B.hons']} 
 
# Convert the dictionary into DataFrame  
df = pd.DataFrame(data1)
 
# Convert the dictionary into DataFrame  
df1 = pd.DataFrame(data2) 
  
 
print(df, "\n\n", df1) 

# using keys from left frame
res = pd.merge(df, df1, how='left', on=['key', 'key1'])
 
res

# using keys from right frame
res1 = pd.merge(df, df1, how='right', on=['key', 'key1'])
 
res1

# getting union  of keys
res2 = pd.merge(df, df1, how='outer', on=['key', 'key1'])
 
res2

# getting intersection of keys
res3 = pd.merge(df, df1, how='inner', on=['key', 'key1'])
 
res3

Joining DataFrame
In order to join dataframe, we use .join() function this function is used for combining the columns of two potentially differently-indexed DataFrames into a single result DataFrame.

# joining dataframe
res = df.join(df1)
 
res

Joining dataframe using on in an argument :

In order to join dataframes we use on in an argument. join() takes an optional on argument which may be a column or multiple column names, which specifies that the passed DataFrame is to be aligned on that column in the DataFrame.

# using on argument in join
res2 = df.join(df1, on='Key')
 
res2

Joining singly-indexed DataFrame with multi-indexed DataFrame :

In order to join singly indexed dataframe with multi-indexed dataframe, the level will match on the name of the index of the singly-indexed frame against a level name of the multi-indexed frame.

# joining singly indexed with
# multi indexed
result = df.join(df1, how='inner')
 
result


Sort DataFrame by One Column Value

import pandas as pd
data = {'Name': ['Alice', 'Bob', 'Charlie', 'David'],
        'Age': [25, 30, 35, 40],
        'Score': [85, 90, 95, 80]}
df = pd.DataFrame(data)

# Sorting by 'Age' in ascending order
sorted_df = df.sort_values(by='Age')
print(sorted_df)


import pandas as pd
data = {'Name': ['Alice', 'Bob', 'Charlie', 'David'],'Age': [25, 30, 35, 40],'Score': [85, 90, 95, 80]}
df = pd.DataFrame(data)

# Sorting by 'Age' in descending order
sorted_df = df.sort_values(by='Age',ascending=False)
print(sorted_df)

Sort DataFrame by Multiple Columns

import pandas as pd
data = {'Name': ['Alice', 'Bob', 'Charlie', 'David'],
        'Age': [25, 30, 35, 40],
        'Score': [85, 90, 95, 80]}
df = pd.DataFrame(data)

# Sorting by 'Score' in ascending order
sorted_df = df.sort_values(by=['Age', 'Score'])
print(sorted_df)


Sort DataFrame with Missing Values

import pandas as pd
data_with_nan = {"Name": ["Alice", "Bob", "Charlie", "David"],"Age": [28, 22, None, 22]}
df_nan = pd.DataFrame(data_with_nan)

# Sort by 'Age', placing missing values first
sorted_df = df_nan.sort_values(by="Age", na_position="first")
print(sorted_df)


Escolhendo o Algoritmo de Classificação
O Pandas permite que você especifique o algoritmo de classificação usando o parâmetro . As opções disponíveis são:kind

'quicksort': Quicksort é um algoritmo de classificação de divisão e conquista altamente eficiente. Ele seleciona um elemento “pivô” e particiona o conjunto de dados em duas metades: uma com elementos menores que o pivô e a outra com elementos maiores que o pivô.
'mergesort': Divide o conjunto de dados em submatrizes menores, classifica-as e depois as mescla novamente na ordem classificada.
'heapsort': Heapsort é outro algoritmo de classificação baseado em comparação que cria uma estrutura de dados de heap para extrair sistematicamente o maior ou menor elemento e reordenar o conjunto de dados.

import pandas as pd

# Create a DataFrame with duplicate 'Age' values
data = {
    "Name": ["Alice", "Bob", "Charlie", "David", "Eve"],
    "Age": [28, 22, 25, 22, 28],
    "Score": [85, 90, 95, 80, 88]
}
df = pd.DataFrame(data)

# Sort the DataFrame by 'Age' using the 'mergesort' algorithm
sorted_df = df.sort_values(by='Age', kind='mergesort')
print(sorted_df)


Classificação personalizada com funções-chave

import pandas as pd
data = {
    "Name": ["Alice", "Bob", "Charlie", "David", "Eve"],
    "Age": [28, 22, 25, 22, 28],
    "Score": [85, 90, 95, 80, 88]
}
df = pd.DataFrame(data)

sorted_df = df.sort_values(by='Name', key=lambda col: col.str.lower())
print(sorted_df)


Como criar uma tabela dinâmica em Python usando Pandas?

Uma tabela dinâmica é uma tabela estatística que resume uma tabela substancial como um grande conjunto de dados. Ela faz parte do processamento de dados. Este resumo em tabelas dinâmicas pode incluir média, mediana, soma ou outros termos estatísticos. As tabelas dinâmicas são originalmente associadas ao MS Excel, mas podemos criar uma tabela dinâmica no Pandas usando Python usando o método pivot_table() do Pandas Dataframe .

Criando um DataFrame de Amostra

# importing pandas
import pandas as pd

# creating dataframe
df = pd.DataFrame({'Product': ['Carrots', 'Broccoli', 'Banana', 'Banana',
							'Beans', 'Orange', 'Broccoli', 'Banana'],
				'Category': ['Vegetable', 'Vegetable', 'Fruit', 'Fruit',
								'Vegetable', 'Fruit', 'Vegetable', 'Fruit'],
				'Quantity': [8, 5, 3, 4, 5, 9, 11, 8],
				'Amount': [270, 239, 617, 384, 626, 610, 62, 90]})


Crie uma tabela dinâmica no Pandas

Obtenha o total de vendas de cada produto

pivot = df.pivot_table(index=['Product'],
					values=['Amount'],
					aggfunc='sum')
print(pivot)


Obtenha o total de vendas de cada categoria

# creating pivot table of total
# sales category-wise aggfunc = 'sum'
pivot = df.pivot_table(index=['Category'],
					values=['Amount'],
					aggfunc='sum')
print(pivot)


Obtenha vendas totais por categoria e produto

pivot = df.pivot_table(index=['Product', 'Category'],
					values=['Amount'], aggfunc='sum')
print(pivot)


Obtenha a média, mediana e venda mínima por categoria

# 'mean', 'min'} will get median, mean and
# minimum of sales respectively
pivot = df.pivot_table(index=['Category'], values=['Amount'],
					aggfunc={'median', 'mean', 'min'})
print(pivot)


Obtenha a média, mediana e venda mínima por produto

pivot = df.pivot_table(index=['Product'], values=['Amount'],
					aggfunc={'median', 'mean', 'min'})
print(pivot)


ler csv

import pandas as pd

# reading csv file 
df = pd.read_csv("people.csv")
df


# lendo colunas especificas do csv

df = pd.read_csv("people.csv", usecols=["First Name", "Email"])
print(df)

# definindo uma coluna de indice

df = pd.read_csv("people.csv", index_col="First Name")
print(df)

# tratando valores faltosos

df = pd.read_csv("people.csv", na_values=["N/A", "Unknown"])


# lendo csv com diferentes delimitadores

# Load the CSV file using pandas with multiple delimiters
df = pd.read_csv('sample.csv',
                 sep='[:, |_]',  # Define the delimiters
                 engine='python')  # Use Python engine for regex separators

# limitando o numero de linhas lidas do arquivo

df = pd.read_csv('people.csv', nrows=3)
df

# nao lendo linhas especificas do arquivo

df = pd.read_csv("people.csv", skiprows = [4,5])
print("Dataset After skipping rows: ")
print(df)


# transformando colunas em objetos datetime 

df = pd.read_csv("people.csv", parse_dates=["Date of birth"])
print(df.info())

# carregando um csv de uma URL

url = "https://media.geeksforgeeks.org/wp-content/uploads/20241121154629307916/people_data.csv"
df = pd.read_csv(url)
df

Exportando CSV

# exportando um dataframe para um csv

# saving the dataframe
df.to_csv('file1.csv')


# Saving CSV Without Headers and Index
# saving the dataframe
df.to_csv('file2.csv', header=False, index=False)

# Save the CSV file to a Specified Location
df.to_csv(r'C:\Users\Admin\Desktop\file3.csv')

Write a DataFrame to CSV file using Tab Separator

import pandas as pd
import numpy as np

users = {'Name': ['Amit', 'Cody', 'Drew'],
    'Age': [20,21,25]}

#create DataFrame
df = pd.DataFrame(users, columns=['Name','Age'])

print("Original DataFrame:")
print(df)
print('Data from Users.csv:')

df.to_csv('Users.csv', sep='\t', index=False,header=True)
new_df = pd.read_csv('Users.csv')

print(new_df)


# Read JSON Using Pandas pd.read_json() Method

import pandas as pd

data = {
	"One": {
		"0": 60,
		"1": 60,
		"2": 60,
		"3": 45,
		"4": 45,
		"5": 60
	},
	"Two": {
		"0": 110,
		"1": 117,
		"2": 103,
		"3": 109,
		"4": 117,
		"5": 102
	}
}

import pandas as pd

# Corrected the attribute name to dumps
df_read_json = pd.read_json(json.dumps(data), orient='index')
print("DataFrame using pd.read_json() method:")
print(df_read_json)

# Using JSON module and pd.json_normalize() Method

import pandas as pd
import json

# Using JSON module and pd.json_normalize() method
json_data = json.dumps(data)
df_json_normalize = pd.json_normalize(json.loads(json_data))
print("\nDataFrame using JSON module and pd.json_normalize() method:")
print(df_json_normalize)

# Pandas Read Json File into Dataframe Using ps.Dataframe() Methods
import pandas as pd

df = pd.DataFrame(data)

print(df)

# Parsing in Pandas JSON Dataset Example

import pandas as pd 
# Creating Dataframe 
df = pd.DataFrame([['a', 'b'], ['c', 'd']], 
				index =['row 1', 'row 2'], 
				columns =['col 1', 'col 2']) 

# Indication of expected JSON string format 
print(df.to_json(orient ='split')) 

print(df.to_json(orient ='index'))


# Exporting Pandas DataFrame to JSON File
# Exemplo 1 
# importing the module
import pandas as pd

# creating a DataFrame
df = pd.DataFrame([['a', 'b', 'c'], ['d', 'e', 'f'], ['g', 'h', 'i']],
				index =['row 1', 'row 2', 'row3'],
				columns =['col 1', 'col 2', 'col3'])

# storing the data in JSON format
df.to_json('file.json', orient = 'split', compression = 'infer', index = 'true')

# reading the JSON file
df = pd.read_json('file.json', orient ='split', compression = 'infer')

# displaying the DataFrame
print(df)

# Exemplo 2 

# importing the module
import pandas as pd

# creating a DataFrame
df = pd.DataFrame(data = [['15135', 'Alex', '25 / 4/2014'],
				['23515', 'Bob', '26 / 8/2018'],
				['31313', 'Martha', '18 / 1/2019'],
				['55665', 'Alen', '5 / 5/2020'],
				['63513', 'Maria', '9 / 12 / 2020']],
				columns =['ID', 'NAME', 'DATE OF JOINING'])

# storing data in JSON format
df.to_json('file1.json', orient = 'split', compression = 'infer')

# reading the JSON file
df = pd.read_json('file1.json', orient ='split', compression = 'infer')
print(df)


# Working with Excel files using Pandas

df = pd.read_excel('Example.xlsx')
print(df)

# dataframe to excel

newData.to_excel('Output File.xlsx')

# READ TEXT FILES 

# Read Text Files with Pandas using read_csv()

# importing pandas
import pandas as pd

# read text file into pandas DataFrame
df = pd.read_csv("gfg.txt", sep=" ")

# display DataFrame
print(df)

# Read Text Files with Pandas using read_csv()

# importing pandas
import pandas as pd

# read text file into pandas DataFrame and create 
# header with names
df = pd.read_csv("gfg.txt", sep=" ", header=None, 
                 names=["Team1", "Team2"])

# display DataFrame
print(df)


Convert Text File to CSV using Python Pandas

# importing panda library 
import pandas as pd 

# readinag given csv file 
# and creating dataframe 
dataframe1 = pd.read_csv("GeeksforGeeks.txt") 

# storing this dataframe in a csv file 
dataframe1.to_csv('GeeksforGeeks.csv', 
				index = None) 


Exemplo 2

# importing pandas library 
import pandas as pd 

# reading given csv file 
# and creating dataframe 
websites = pd.read_csv("GeeksforGeeks.txt"
					,header = None) 

# adding column headings 
websites.columns = ['Name', 'Type', 'Website'] 

# store dataframe into csv file 
websites.to_csv('GeeksforGeeks.csv', 
				index = None) 


# LIMPEZA

Trabalhando com dados ausentes no Pandas

Verificando valores ausentes no Pandas DataFrame
Para identificar e manipular os valores ausentes, o Pandas fornece duas funções úteis: isnull() e notnull() . Essas funções ajudam a detectar se um valor é NaN ou não, facilitando a limpeza e o pré-processamento de dados em um DataFrame ou Series.

Verificando valores ausentes usando isnull()

# Importing pandas and numpy
import pandas as pd
import numpy as np

# Sample DataFrame with missing values
data = {'First Score': [100, 90, np.nan, 95],
        'Second Score': [30, 45, 56, np.nan],
        'Third Score': [np.nan, 40, 80, 98]}

df = pd.DataFrame(data)

# Checking for missing values using isnull()
missing_values = df.isnull()

print(missing_values)


Filtrando dados com base em valores ausentes

import pandas as pd

data = pd.read_csv("employees.csv")
bool_series = pd.isnull(data["Gender"])
missing_gender_data = data[bool_series]
print(missing_gender_data)


Verificando valores ausentes usando notnull()

notnull() retorna um DataFrame de valores Booleanos, onde True indica dados não ausentes. Esta função pode ser útil quando você quer focar nas linhas que contêm dados válidos e não ausentes.

Detectando valores não ausentes em um DataFrame

# Importing pandas and numpy
import pandas as pd
import numpy as np

# Sample DataFrame with missing values
data = {'First Score': [100, 90, np.nan, 95],
        'Second Score': [30, 45, 56, np.nan],
        'Third Score': [np.nan, 40, 80, 98]}

df = pd.DataFrame(data)

# Checking for non-missing values using notnull()
non_missing_values = df.notnull()

print(non_missing_values)


Filtrando dados com valores não ausentes

# Importing pandas
import pandas as pd

# Reading data from a CSV file
data = pd.read_csv("employees.csv")

# Identifying non-missing values in the 'Gender' column
non_missing_gender = pd.notnull(data["Gender"])

# Filtering rows where 'Gender' is not missing
non_missing_gender_data = data[non_missing_gender]

display(non_missing_gender_data)


Preenchendo valores ausentes em Pandas usando fillna(), replace() e interpolate()

Preenchendo valores ausentes com um valor específico usando fillna()

A função fillna() é usada para substituir valores ausentes ( NaN ) por um valor especificado. Por exemplo, você pode preencher valores ausentes com 0.

import pandas as pd
import numpy as np

dict = {'First Score': [100, 90, np.nan, 95],
        'Second Score': [30, 45, 56, np.nan],
        'Third Score': [np.nan, 40, 80, 98]}

df = pd.DataFrame(dict)

# Filling missing values with 0
df.fillna(0)


Preenchendo valores ausentes com o valor anterior/seguinte usando fillna

df.fillna(method='pad')  # Forward fill


Preencher com o próximo valor (Preenchimento reverso)

df.fillna(method='bfill')  # Backward fill


preencher valores NaN com 'Sem gênero' usando fillna()

import pandas as pd
import numpy as np

data = pd.read_csv("employees.csv")
# Print records from 10th row to 24th row
data[10:25]


Substituindo valores ausentes usando replace()

Use replace() para substituir valores NaN por um valor específico como -99 .

import pandas as pd
import numpy as np

data = pd.read_csv("employees.csv")
data[10:25]


Preenchendo valores ausentes usando interpolate()

A função interpolate() preenche valores ausentes usando técnicas de interpolação, como o método linear.

# importing pandas as pd 
import pandas as pd
  
# Creating the dataframe  
df = pd.DataFrame({"A": [12, 4, 5, None, 1], 
                   "B": [None, 2, 54, 3, None], 
                   "C": [20, 16, None, 3, 8], 
                   "D": [14, 3, None, None, 6]}) 
  
# Print the dataframe 
print(df)


Eliminando valores ausentes em Pandas usando dropna()

A função dropna() no Pandas remove linhas ou colunas com valores NaN . Ela pode ser usada para remover dados com base em diferentes condições.

Eliminando linhas com pelo menos um valor nulo

import pandas as pd
import numpy as np

dict = {'First Score': [100, 90, np.nan, 95],
        'Second Score': [30, np.nan, 45, 56],
        'Third Score': [52, 40, 80, 98],
        'Fourth Score': [np.nan, np.nan, np.nan, 65]}

df = pd.DataFrame(dict)

# Drop rows with at least one missing value
df.dropna()


Eliminando linhas com todos os valores nulos

dict = {'First Score': [100, np.nan, np.nan, 95],
        'Second Score': [30, np.nan, 45, 56],
        'Third Score': [52, np.nan, 80, 98],
        'Fourth Score': [np.nan, np.nan, np.nan, 65]}

df = pd.DataFrame(dict)

# Drop rows where all values are missing
df.dropna(how='all')


Eliminando colunas com pelo menos um valor nulo

dict = {'First Score': [100, np.nan, np.nan, 95],
        'Second Score': [30, np.nan, 45, 56],
        'Third Score': [52, np.nan, 80, 98],
        'Fourth Score': [60, 67, 68, 65]}

df = pd.DataFrame(dict)

# Drop columns with at least one missing value
df.dropna(axis=1)


Eliminando linhas com valores ausentes em arquivos CSV

import pandas as pd

data = pd.read_csv("employees.csv")

# Drop rows with any missing value
new_data = data.dropna(axis=0, how='any')

# Compare lengths of original and new dataframes
print("Old data frame length:", len(data))
print("New data frame length:", len(new_data))
print("Rows with at least one missing value:", (len(data) - len(new_data)))


O método drop_duplicates() do Pandas ajuda a remover duplicatas do Pandas Dataframe , permitindo remover linhas duplicadas de um DataFrame, com base em todas as colunas ou em colunas específicas em Python.

Por padrão, drop_duplicates() escaneia todo o DataFrame em busca de linhas duplicadas e remove todas as ocorrências subsequentes, mantendo apenas a primeira instância sendo o método simples e eficiente. Vamos ver um exemplo rápido:

import pandas as pd
data = {
    "Name": ["Alice", "Bob", "Alice", "David"],
    "Age": [25, 30, 25, 40],
    "City": ["NY", "LA", "NY", "Chicago"]
}
df = pd.DataFrame(data)
display(df)

# Removing duplicates
unique_df = df.drop_duplicates()
display(unique_df)


Eliminando duplicatas com base em colunas específicas

import pandas as pd
df = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Alice', 'David'],
    'Age': [25, 30, 25, 40],
    'City': ['NY', 'LA', 'SF', 'Chicago']
})

# Drop duplicates based on the 'Name' column
result = df.drop_duplicates(subset=['Name'])
print(result)

Saída
    Nome Idade Cidade
0 Alice 25 Nova Iorque
1 Bob 30 LA
3 David 40 Chicago



Mantendo a Última Ocorrência

import pandas as pd

df = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Alice', 'David'],
    'Age': [25, 30, 25, 40],
    'City': ['NY', 'LA', 'NY', 'Chicago']
})

# Keep the last occurrence of duplicates
result = df.drop_duplicates(keep='last')
print(result)


Saída
    Nome Idade Cidade
1 Bob 30 LA
2 Alice 25 Nova Iorque
3 David 40 Chicago


Eliminando todas as duplicatas

import pandas as pd

df = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Alice', 'David'],
    'Age': [25, 30, 25, 40],
    'City': ['NY', 'LA', 'NY', 'Chicago']
})
# Drop all duplicates
result = df.drop_duplicates(keep=False)
print(result)


Saída
    Nome Idade Cidade
1 Bob 30 LA
3 David 40 Chicago


Modificando o DataFrame original diretamente

import pandas as pd

df = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Alice', 'David'],
    'Age': [25, 30, 25, 40],
    'City': ['NY', 'LA', 'NY', 'Chicago']
})
# Modify the DataFrame in place
df.drop_duplicates(inplace=True)
print(df)


Pandas alteram o tipo de dados

Na análise de dados, garantir que cada coluna em um Pandas DataFrame tenha o tipo de dado correto é crucial para cálculos e análises precisos. A maneira mais comum de alterar o tipo de dado de uma coluna em um Pandas DataFrame é usando o método astype() . Este método permite que você converta uma coluna específica em um tipo de dado desejado. Aqui está o exemplo:

import pandas as pd

data = {'Name': ['John', 'Alice', 'Bob', 'Eve', 'Charlie'], 
        'Age': [25, 30, 22, 35, 28], 
        'Gender': ['Male', 'Female', 'Male', 'Female', 'Male'], 
        'Salary': [50000, 55000, 40000, 70000, 48000]}

df = pd.DataFrame(data)

# Convert 'Age' column to float type
df['Age'] = df['Age'].astype(float)
print(df.dtypes)


Convertendo uma coluna para um tipo DateTime

# Example: Create a 'Join Date' column as a string
df['Join Date'] = ['2021-01-01', '2020-05-22', '2022-03-15', '2021-07-30', '2020-11-11']

# Convert 'Join Date' to datetime type
df['Join Date'] = pd.to_datetime(df['Join Date'])
print(df.dtypes)


Alterando os tipos de dados de várias colunas

# Convert 'Age' to float and 'Salary' to string
df = df.astype({'Age': 'float64', 'Salary': 'str'})
print(df.dtypes)



Soltar colunas vazias no Pandas

Última atualização: 23 de dezembro de 2020

Neste artigo, tentaremos ver diferentes maneiras de remover a coluna Empty, a coluna Null e a coluna de valor zeros. Primeiro, criaremos um quadro de dados de amostra e, em seguida, executaremos nossas operações em exemplos subsequentes. No final, você obterá um forte conhecimento prático sobre como lidar com essa situação com pandas.

Abordagem:

Importe a biblioteca python necessária.
Crie um Data Frame de exemplo.
Use o método Pandas dropna(). Ele permite ao usuário analisar e descartar linhas/colunas com valores nulos de diferentes maneiras.
Exibir quadro de dados atualizado.

Dados:

# import required libraries 
import numpy as np 
import pandas as pd 

# create a Dataframe 
Mydataframe = pd.DataFrame({'FirstName': ['Vipul', 'Ashish', 'Milan'], 
							"Gender": ["", "", ""], 
							"Age": [0, 0, 0]}) 
Mydataframe['Department'] = np.nan 

# show the dataframe 
print(Mydataframe) 


## Remover todas as colunas com valores nulos.

Mydataframe.dropna(how='all', axis=1, inplace=True) 
  
# show the dataframe 
display(Mydataframe) 

## Substitua todos os lugares vazios por nulos e então remova todos os valores nulos da coluna com a função dropna.

# import required libraries 
import numpy as np 
import pandas as pd 

# create a Dataframe 
Mydataframe = pd.DataFrame({'FirstName': ['Vipul', 'Ashish', 'Milan'], 
							"Gender": ["", "", ""], 
							"Age": [0, 0, 0]}) 

Mydataframe['Department'] = np.nan 
display(Mydataframe) 

nan_value = float("NaN") 
Mydataframe.replace("", nan_value, inplace=True) 

Mydataframe.dropna(how='all', axis=1, inplace=True) 

# show the dataframe 
display(Mydataframe) 

## Substitua todos os zeros por nulos e então remova todos os valores nulos da coluna com a função dropna.

Mydataframe['Department'] = np.nan 
display(Mydataframe) 
  
nan_value = float("NaN") 
Mydataframe.replace(0, nan_value, inplace=True) 
  
Mydataframe.dropna(how='all', axis=1, inplace=True) 
  
# show the dataframe 
display(Mydataframe) 


## Substitua todos os zeros e espaços vazios por nulos e então remova todos os valores nulos da coluna com a função dropna.

nan_value = float("NaN") 
Mydataframe.replace(0, nan_value, inplace=True) 
Mydataframe.replace("", nan_value, inplace=True) 
  
Mydataframe.dropna(how='all', axis=1, inplace=True) 
  
# show the dataframe 
display(Mydataframe) 


Pandas: Detecte tipos de dados mistos e corrija-os

O que são tipos mistos nas colunas Pandas?
Como você sabe, o quadro de dados do Pandas pode ter várias colunas, portanto, quando uma determinada coluna não tem um tipo específico de dados, ou seja, não tem um determinado tipo de dados, mas contém dados mistos, ou seja, valores numéricos e de sequência de caracteres, então essa coluna tende a ter um tipo de dados misto .

data_frame = pd.DataFrame( [['tom', 10], ['nick', '15'], ['juli', 14.8]], colunas=['Nome', 'Idade'])

Aqui, a coluna Idade contém dados do tipo string e numérico, enquanto a coluna Idade tem um tipo de dados misto.

Causas de tipos de dados mistos

* Valores ausentes (NaN)

Um valor de ponto flutuante que representa dados indefinidos ou irrepresentáveis ​​é conhecido como NaN. O caso de uso mais comum de ocorrência de NaN é o caso 0/0, que leva a tipos de dados mistos e, por fim, leva a resultados incorretos.

* Formatação inconsistente

A formatação inconsistente no quadro de dados Pandas é observada devido às células com formato errado. Assim, é crucial transformar cada célula da coluna em um formato correto.

* Erros de entrada de dados

Ocorrem várias instâncias quando o usuário comete um erro ao inserir dados em uma coluna no Pandas data frame. Pode ser qualquer erro, inserir dados de string em uma coluna de tipo numérico ou deixar valor nulo na coluna ou qualquer coisa. Esses erros também podem levar a tipos de dados mistos e, portanto, precisam ser corrigidos.

Como identificar tipos mistos em colunas Pandas

Você pode ter usado a função info() para detectar o tipo de dados do Pandas data frame, mas usar a função info() não é possível no caso de tipos de dados mistos. Para detectar os tipos de dados mistos, você precisa percorrer cada coluna do Pandas data frame e obter o tipo de dados usando a função api.types.infer_dtypes().

# Python program to detect mixed data types in Pandas data frame

# Import the library Pandas
import pandas as pd
  
# Create the pandas DataFrame
data_frame = pd.DataFrame( [['tom', 10], ['nick', '15'], ['juli', 14.8]], columns=['Name', 'Age'])

# Traverse data frame to detect mixed data types
for column in data_frame.columns:
    print(column,':',pd.api.types.infer_dtype(data_frame[column]))


Como lidar com tipos mistos em colunas Pandas

Para corrigir os tipos de dados mistos no quadro de dados Pandas, você precisa converter a coluna inteira em um tipo de dados. Isso pode ser feito usando a função astype () ou a função to_numeric ().

Usando a função astype():
Uma função crucial no Pandas que é usada para converter um objeto para um tipo de dado especificado é conhecida como função astype (). Dessa forma, veremos como podemos consertar tipos de dados mistos usando a função astype ().

O quadro de dados usado neste exemplo para corrigir tipos de dados mistos é o seguinte:

# Python program to fix mixed data types using astype() in Pandas data frame

# Import the library Pandas
import pandas as pd
  
# Create the pandas DataFrame
data_frame = pd.DataFrame( [['tom', 10], ['nick', '15'], ['juli', 14.8]], columns=['Name', 'Age'])

# Transforming mixed data types to single data type
data_frame[column] = data_frame[column].astype(int)

# Traverse data frame to detect data types after fix
for column in data_frame.columns:
    print(column,':',pd.api.types.infer_dtype(data_frame[column]))


Usando a função to_numeric():

A função to_numeric () é usada para converter um argumento para um tipo de dado numérico. Dessa forma, veremos como podemos corrigir tipos de dados mistos usando a função to_numeric().

O quadro de dados usado neste exemplo para corrigir tipos de dados mistos é o seguinte:

# Python program to fix mixed data types using to_numeric() in Pandas data frame

# Import the library Pandas
import pandas as pd
  
# Create the pandas DataFrame
data_frame = pd.DataFrame( [['tom', 10], ['nick', '15'], ['juli', 14.8]], columns=['Name', 'Age'])

# Transforming mixed data types to single data type
data_frame[column] = data_frame[column].apply(lambda x: pd.to_numeric(x, errors = 'ignore'))

# Traverse data frame to detect data types after fix
for column in data_frame.columns:
  print(pd.api.types.infer_dtype(data_frame[column]))


Saída:

Nome: string 
Idade: flutuante

Conclusão
Colunas Pandas com tipos mistos podem causar problemas ao analisar dados, mas eles podem ser encontrados e resolvidos usando as técnicas neste artigo. Cientistas de dados e desenvolvedores de software podem garantir a precisão e confiabilidade de suas análises limpando e preparando os dados adequadamente.


# Operações com PANDAS

Normalização de dados com Pandas

+ **Pandas**: Pandas é uma biblioteca de código aberto que é construída sobre a biblioteca NumPy. É um pacote Python que fornece várias estruturas de dados e operações para manipular dados numéricos e estatísticas. É popular principalmente para importar e analisar dados muito mais facilmente. Pandas é rápido e de alto desempenho e produtivo para os usuários.

+ **Normalização de Dados** : A Normalização de Dados também pode ser uma prática típica em aprendizado de máquina que consiste em transformar colunas numéricas em uma escala padrão. Em aprendizado de máquina, alguns valores de recursos diferem de outros várias vezes. Os recursos com valores mais altos dominarão o processo de aprendizado.

Passos necessários
Aqui, aplicaremos algumas técnicas para normalizar os dados e as discutiremos com a ajuda de exemplos. Para isso, vamos entender os passos necessários para a normalização de dados com Pandas.

Biblioteca de importação (Pandas)
Importar / Carregar / Criar dados.
Use a técnica para normalizar os dados.

Exemplos:

# importing packages 
import pandas as pd 

# create data 
df = pd.DataFrame([ 
				[180000, 110, 18.9, 1400], 
				[360000, 905, 23.4, 1800], 
				[230000, 230, 14.0, 1300], 
				[60000, 450, 13.5, 1500]], 
	
				columns=['Col A', 'Col B', 
							'Col C', 'Col D']) 

# view data 
display(df)


grafico do exemplo

import matplotlib.pyplot as plt 
df.plot(kind = 'bar')


Usando a escala absoluta máxima
O dimensionamento absoluto máximo redimensiona cada recurso entre -1 e 1 dividindo cada observação por seu valor absoluto máximo. Podemos aplicar o dimensionamento absoluto máximo no Pandas usando os métodos .max() e .abs(), conforme mostrado abaixo.

# copy the data 
df_max_scaled = df.copy() 

# apply normalization techniques 
for column in df_max_scaled.columns: 
	df_max_scaled[column] = df_max_scaled[column] / df_max_scaled[column].abs().max() 
	
# view normalized data 
display(df_max_scaled) 

# grafico
import matplotlib.pyplot as plt 
df_max_scaled.plot(kind = 'bar')


Usando o recurso de escala min-max
A abordagem min-max (frequentemente chamada de normalização) redimensiona o recurso para um intervalo rígido e rápido de [0,1] subtraindo o valor mínimo do recurso e dividindo pelo intervalo. Podemos aplicar o dimensionamento min-max no Pandas usando os métodos .min() e .max().

# copy the data 
df_min_max_scaled = df.copy() 

# apply normalization techniques 
for column in df_min_max_scaled.columns: 
	df_min_max_scaled[column] = (df_min_max_scaled[column] - df_min_max_scaled[column].min()) / (df_min_max_scaled[column].max() - df_min_max_scaled[column].min())	 

# view normalized data 
print(df_min_max_scaled)

# grafico
import matplotlib.pyplot as plt 
df_min_max_scaled.plot(kind = 'bar')


Usando o método z-score
O método z-score (frequentemente chamado de padronização) transforma as informações em distribuição com uma média de 0 e um desvio típico de 1. Cada valor padronizado é calculado subtraindo a média do recurso correspondente e dividindo pelo desvio de qualidade.

# copy the data 
df_z_scaled = df.copy() 

# apply normalization techniques 
for column in df_z_scaled.columns: 
	df_z_scaled[column] = (df_z_scaled[column] -
						df_z_scaled[column].mean()) / df_z_scaled[column].std()	 

# view normalized data 
display(df_z_scaled)

# grafico
import matplotlib.pyplot as plt 
df_z_scaled.plot(kind='bar')


Resumo
A normalização de dados consiste em remodelar colunas numéricas para uma escala padrão. Em Python, implementaremos a normalização de dados de uma forma muito simples. A biblioteca Pandas contém vários métodos integrados para calcular as funções estatísticas descritivas mais comuns, o que torna as técnicas de normalização de dados muito fáceis de implementar.


A função Pandas groupby()  é uma ferramenta poderosa usada para dividir um DataFrame em grupos com base em uma ou mais colunas, permitindo análise e agregação de dados eficientes. Ela segue uma estratégia de “dividir-aplicar-combinar”, onde os dados são divididos em grupos, uma função é aplicada a cada grupo e os resultados são combinados em um novo DataFrame. Por exemplo, se você tiver um conjunto de dados de transações de vendas, poderá usar   para agrupar os dados por categoria de produto e calcular o total de vendas para cada categoria.groupby()

Como usar o método Pandas GroupBy?
A  groupby() função no Pandas envolve três etapas principais:  Divisão ,  Aplicação e  Combinação .

Divisão : Esta etapa envolve dividir o DataFrame em grupos com base em alguns critérios. Os grupos são definidos por valores exclusivos em uma ou mais colunas.
Aplicando : Nesta etapa, uma função é aplicada a cada grupo independentemente. Você pode aplicar várias funções a cada grupo, como:
Agregação :  Calcula estatísticas de resumo (por exemplo, soma, média, contagem) para cada grupo.
Transformação:  Modifique os valores dentro de cada grupo.
Filtragem:  mantenha ou descarte grupos com base em determinadas condições.
Combinação : Finalmente, os resultados da função aplicada são combinados em um novo DataFrame ou Série.


DataFrame.groupby(by=Nenhum, eixo=0, nível=Nenhum, as_index=Verdadeiro, sort=Verdadeiro, group_keys=Verdadeiro, observado=Falso, dropna=Verdadeiro)


Parâmetros:


por : Parâmetro obrigatório para especificar a(s) coluna(s) a serem agrupadas.
eixo : Opcional, especifica o eixo pelo qual agrupar (o padrão é 0 para linhas).
nível : Opcional, usado para agrupar por um determinado nível em um MultiIndex.
as_index : Opcional, se os rótulos de grupo devem ser usados ​​como índice (o padrão é True).
sort : Opcional, se as chaves do grupo devem ser classificadas (o padrão é True).
group_keys : Opcional, se deseja adicionar as chaves de grupo ao índice (o padrão é True).
dropna : Opcional, se deve incluir linhas/colunas com valores NULL (o padrão é True


## Agrupamento por uma única coluna

import pandas as pd
df = pd.read_csv("https://media.geeksforgeeks.org/wp-content/uploads/nba.csv")

team = df.groupby('Team')
print(team.first()) # Let's print the first entries in all the groups formed.


## Agrupamento por várias colunas

import pandas as pd
df = pd.read_csv("https://media.geeksforgeeks.org/wp-content/uploads/nba.csv")

grouping = df.groupby(['Team', 'Position'])
print(grouping.first())


## Aplicando agregação com GroupBy

Agregação é uma das operações mais comuns ao usar groupby. Após agrupar os dados, você pode aplicar funções como sum(), mean(), min(), max() e mais.

sum() : Calcula a soma total de valores para cada grupo. Útil quando você precisa saber o valor total de uma coluna numérica agrupada por categorias específicas.
mean() : Calcula o valor médio de cada grupo, útil para entender tendências e padrões dentro de dados agrupados.
count() : Conta o número de entradas em cada grupo, retorna o número de entradas não nulas para cada grupo.
Vamos continuar com o mesmo conjunto de dados da NBA e demonstrar como a agregação funciona na prática usando as funções sum(), mean() e count(). O exemplo agrupará os dados por e Team, Positione aplicará todas as três funções de agregação para entender o salário total, o salário médio e o número de jogadores em cada grupo.

import pandas as pd
df = pd.read_csv("https://media.geeksforgeeks.org/wp-content/uploads/nba.csv")

aggregated_data = df.groupby(['Team', 'Position']).agg(
    total_salary=('Salary', 'sum'),
    avg_salary=('Salary', 'mean'),
    player_count=('Name', 'count')
)

print(aggregated_data)


## Como aplicar métodos de transformação?

Funções de transformação retornam um objeto que é indexado da mesma forma que o grupo original. Isso é útil quando você precisa aplicar operações que mantêm a estrutura original dos dados, como normalização ou padronização dentro de grupos. Objetivo: aplicar operações específicas do grupo, mantendo a forma original do conjunto de dados. Ao contrário da agregação, que reduz os dados, as transformações permitem modificações específicas do grupo sem alterar a forma dos dados.

Por exemplo: Vamos entender como: Classificar jogadores dentro de suas equipes com base em seus salários – Classificar jogadores dentro de suas equipes por salário pode ajudar a identificar os jogadores mais e menos pagos em cada grupo.

import pandas as pd
df = pd.read_csv("https://media.geeksforgeeks.org/wp-content/uploads/nba.csv")

# Rank players within each team by Salary
df['Rank within Team'] = df.groupby('Team')['Salary'].transform(lambda x: x.rank(ascending=False))
print(df)


Nós agrupamos por Teame usamos rank()para atribuir classificações aos salários dentro de cada equipe, com o salário mais alto recebendo uma classificação de 1. Valores ausentes na coluna de salário estão levando a valores nan.

## Filtrando grupos usando métodos de filtragem

A filtragem permite que você remova grupos inteiros de um objeto GroupBy com base em uma condição . Esse método ajuda na limpeza de dados removendo grupos que não atendem a critérios específicos, concentrando assim a análise em subconjuntos relevantes. Por exemplo: Vamos demonstrar como filtrar grupos onde o salário médio dos jogadores está abaixo de um certo limite.
 
import pandas as pd
df = pd.read_csv("https://media.geeksforgeeks.org/wp-content/uploads/nba.csv")

# Filter groups where the average Salary is >= 5 million
filtered_df = df.groupby('Team').filter(lambda x: x['Salary'].mean() >= 1000000)
print(filtered_df)


# Agrupando e agregando com Pandas

# import module 
import pandas as pd 

# Creating our dataset 
df = pd.DataFrame([[9, 4, 8, 9], 
				[8, 10, 7, 6], 
				[7, 6, 8, 5]], 
				columns=['Maths', 'English', 
						'Science', 'History']) 

# display dataset 
print(df) 


Agregação em Pandas
A agregação no pandas fornece várias funções que realizam uma operação matemática ou lógica em nosso conjunto de dados e retorna um resumo dessa função. A agregação pode ser usada para obter um resumo de colunas em nosso conjunto de dados, como obter soma, mínimo, máximo, etc. de uma coluna específica de nosso conjunto de dados. A função usada para agregação é agg(), o parâmetro é a função que queremos executar.

Algumas funções utilizadas na agregação são:


Descrição da função:


sum() : Calcula a soma dos valores da coluna
min() : Calcula o mínimo de valores de coluna
max() : Calcula o máximo de valores de coluna
mean() : Calcula a média da coluna
size() : Calcular tamanhos de colunas
describe() :Gera estatísticas descritivas
first() :Calcule o primeiro dos valores do grupo
last() : Calcula o último valor do grupo
count() : Calcula a contagem de valores de coluna
std() :Desvio padrão da coluna
var() : Calcula a variância da coluna
sem() :Erro padrão da média da coluna

Usamos a função agg() para calcular a soma, o mínimo e o máximo de cada coluna em nosso conjunto de dados.

df.agg(['sum', 'min', 'max'])

A função describe() é usada para obter um resumo do nosso conjunto de dados

df.describe()


Agrupamento em Pandas
O agrupamento é usado para agrupar dados usando alguns critérios do nosso conjunto de dados. É usado como estratégia split-apply-combine.

Dividir os dados em grupos com base em alguns critérios.
Aplicando uma função a cada grupo de forma independente.
Combinando os resultados em uma estrutura de dados.

Usamos a função groupby() para agrupar os dados no valor “Maths”. Ela retorna o objeto como resultado.

df.groupby(by=['Maths'])

Aplicando a função groupby() para agrupar os dados no valor “Maths”. Para visualizar o resultado dos grupos formados, use a função first().

a = df.groupby('Maths') 
a.first() 


Primeiro agrupamento baseado em “Matemática” dentro de cada equipe estamos agrupando com base em “Ciências” 

b = df.groupby(['Maths', 'Science']) 
b.first() 

Implementação em um conjunto de dados
Aqui estamos usando um conjunto de dados de informações sobre diamantes.

# import module 
import numpy as np 
import pandas as pd 

# reading csv file 
dataset = pd.read_csv("diamonds.csv") 

# printing first 5 rows 
print(dataset.head(5)) 


Nós agrupamos usando cut e obtemos a soma de todas as colunas.

dataset.groupby('cut').sum()

Aqui estamos agrupando usando corte e cor e obtendo o valor mínimo para todos os outros grupos.

dataset.groupby(['cut', 'color']).agg('min') 


Aqui estamos agrupando usando cores e obtendo valores agregados como soma, média, mínimo, etc. para o grupo de preços.

# dictionary having key as group name of price and 
# value as list of aggregation function 
# we want to perform on group price 
agg_functions = { 
	'price': 
	['sum', 'mean', 'median', 'min', 'max', 'prod'] 
} 

dataset.groupby(['color']).agg(agg_functions) 


Método Pandas DataFrame corr()

Pandas dataframe.corr() é usado para encontrar a correlação de pares de todas as colunas no Pandas Dataframe em Python. Quaisquer valores NaN são excluídos automaticamente. Para ignorar quaisquer valores não numéricos, use o parâmetro numeric_only = True. Neste artigo, aprenderemos sobre o método DataFrame.corr() em Python .

Sintaxe: DataFrame.corr(self, método='pearson', min_periods=1, numeric_only = False) 


Parâmetros: 


* método: 
  - pearson: coeficiente de correlação padrão 
  - kendall: Coeficiente de correlação Tau de Kendall 
  - spearman: correlação de classificação de Spearman
* min_periods: Número mínimo de observações necessárias por par de colunas para ter um resultado válido. Atualmente disponível apenas para correlação de pearson e spearman
* numeric_only : Se somente os valores numéricos devem ser operados ou não. É definido como False por padrão.

Retorna: contagem :y : DataFrame


Método de correlação de dados Pandas corr()
Uma boa correlação depende do uso, mas é seguro dizer que você tem pelo menos 0,6 (ou -0,6) para chamá-la de uma boa correlação. Um exemplo simples para mostrar como a correlação funciona em Python .

import pandas as pd

df = {
    "Array_1": [30, 70, 100],
    "Array_2": [65.1, 49.50, 30.7]
}

data = pd.DataFrame(df)

print(data.corr())


 Matriz_1 Matriz_2 
Matriz_1 1.000000 -0.990773 
Matriz_2 -0.990773 1.000000

Criando Dataframe de Amostra
Imprimindo as primeiras 10 linhas do Dataframe.

Observação: a correlação de uma variável consigo mesma é 1. Para obter um link para o arquivo CSV usado no código, clique aqui .

# importing pandas as pd
import pandas as pd

# Making data frame from the csv file
df = pd.read_csv("nba.csv")

# Printing the first 10 rows of the data frame for visualization
df[:10]


Exemplos do método Python Pandas DataFrame corr()
Encontre a correlação entre as colunas usando o método de Pearson
Aqui, estamos usando a função corr() para encontrar a correlação entre as colunas no Dataframe usando o método 'Pearson'. Estamos tendo apenas quatro colunas numéricas no Dataframe. O Dataframe de saída pode ser interpretado como para qualquer célula, a correlação da variável de linha com a variável de coluna é o valor da célula. Como mencionado anteriormente, a correlação de uma variável consigo mesma é 1. Por esse motivo, todos os valores diagonais são 1,00.


# To find the correlation among
# the columns using pearson method
df.corr(method='pearson')

Encontre a correlação entre as colunas usando o método Kendall
Use a função Pandas df.corr() para encontrar a correlação entre as colunas no Dataframe usando o método 'kendall'. O Dataframe de saída pode ser interpretado como para qualquer célula, a correlação da variável de linha com a variável de coluna é o valor da célula. Como mencionado anteriormente, a correlação de uma variável consigo mesma é 1. Por esse motivo, todos os valores diagonais são 1,00.


# importing pandas as pd
import pandas as pd

# Making data frame from the csv file
df = pd.read_csv("nba.csv")

# To find the correlation among
# the columns using kendall method
df.corr(method='kendall')

Apresentando Pandas para Visualização de Dados

Pandas é uma poderosa biblioteca de análise e manipulação de dados de código aberto para Python. A biblioteca é particularmente adequada para lidar com dados rotulados, como tabelas com linhas e colunas.

Principais recursos para visualização de dados com Pandas:

O Pandas oferece vários recursos que o tornam uma ótima escolha para visualização de dados:

- Variedade de tipos de gráficos : o Pandas suporta vários tipos de gráficos, incluindo gráficos de linhas, gráficos de barras, histogramas, gráficos de caixa e gráficos de dispersão.
- Personalização : os usuários podem personalizar os gráficos adicionando títulos, rótulos e estilos, melhorando a legibilidade das visualizações.
- Tratamento de dados ausentes : o Pandas trata com eficiência os dados ausentes, garantindo que as visualizações representem com precisão o conjunto de dados e sem erros.
- Integração com Matplotlib : O Pandas se integra ao Matplotlib, permitindo que os usuários criem uma ampla variedade de gráficos estáticos, animados e interativos.

Gráficos de linha usando Pandas DataFrame

Um gráfico de linha é um gráfico que mostra a frequência de dados ao longo de uma linha numérica. É melhor usar um gráfico de linha quando os dados são séries temporais. Ele pode ser criado usando a função Dataframe.plot() .


df2.plot()

Gráficos de área usando Pandas DataFrame

O gráfico de área mostra dados com uma linha e preenche o espaço abaixo da linha com cor. Ele ajuda a ver como as coisas mudam ao longo do tempo. Podemos plotá-lo usando a função DataFrame.plot.area() .

df2.plot.area(alpha=0.4)

Gráficos de barras usando Pandas DataFrame

Um gráfico de barras apresenta dados categóricos com barras retangulares com alturas ou comprimentos proporcionais aos valores que representam. As barras podem ser plotadas verticalmente ou horizontalmente com a função DataFrame.plot.bar() .


df2.plot.bar()

Gráfico de histograma usando Pandas DataFrame

Histogramas ajudam a visualizar a distribuição de dados agrupando valores em compartimentos. Pandas usam a função DataFrame.plot.hist() para plotar histograma.


df1['A'].plot.hist(bins=50)

Gráfico de dispersão usando Pandas DataFrame

Gráficos de dispersão são usados ​​quando você quer mostrar a relação entre duas variáveis. Eles também são chamados de correlação e podem ser criados usando a função DataFrame.plot.scatter() .


df1.plot.scatter(x ='A', y ='B')

Gráficos de caixa usando Pandas DataFrame

Um gráfico de caixa exibe a distribuição de dados, mostrando a mediana, os quartis e os valores discrepantes. Podemos usar a função DataFrame.plot.box() ou DataFrame.boxplot() para criá-lo.


df2.plot.box() 

Gráficos de bin hexagonais usando Pandas DataFrame

O binning hexagonal ajuda a gerenciar conjuntos de dados densos usando hexágonos em vez de pontos individuais. É útil para visualizar grandes conjuntos de dados onde os pontos podem se sobrepor. Vamos criar o gráfico de bin hexagonal.


df.plot.hexbin(x ='a', y ='b', gridsize = 25, cmap ='Oranges')

Gráfico de estimativa de densidade do kernel (KDE) usando Pandas DataFrame

O KDE (Kernel Density Estimation) cria uma curva suave para mostrar o formato dos dados usando a função df.plot.kde() . É útil para visualizar padrões de dados e simular novos dados com base em exemplos reais. 


df2['a'].plot.kde()

Personalizando Plots
O Pandas permite que você personalize seus gráficos de muitas maneiras. Você pode alterar coisas como cores, títulos, rótulos e muito mais. Aqui estão algumas personalizações comuns.


Adicionando um título, rótulos de eixo e linhas de grade

Você pode personalizar o gráfico adicionando um título e rótulos para os eixos x e y. Você também pode habilitar linhas de grade para tornar o gráfico mais fácil de ler:

df.plot(title='Customized Line Plot', xlabel='Index', ylabel='Values', grid=True)

Gráfico de linhas com diferentes estilos de linha

Se você quiser diferenciar visualmente as duas linhas, você pode alterar o estilo da linha (por exemplo, linha sólida, linha tracejada) com a ajuda do pandas .

df.plot(style=['-', '--', '-.', ':'], title='Line Plot with Different Styles', xlabel='Index', ylabel='Values', grid=True)

Ajustando o tamanho do gráfico

Altere o tamanho do gráfico para melhor se adequar ao contexto de apresentação ou análise. Você pode alterá-lo usando o parâmetro figsize :

df.plot(figsize=(12, 6), title='Line Plot with Adjusted Size', xlabel='Index', ylabel='Values', grid=True)

Gráfico de barras empilhadas

Um gráfico de barras empilhadas pode ser criado definindo stacked=True . Ele ajuda você a visualizar o valor cumulativo para cada índice.

df.plot.bar(stacked=True, figsize=(10, 6), title='Stacked Bar Plot', xlabel='Index', ylabel='Values', grid=True)

# JUPYTER
Instale o Python e o Jupyter usando a Distribuição Anaconda, que inclui o Python, o Jupyter Notebook e outros pacotes comumente usados ​​para computação científica e ciência de dados. Você pode baixar a versão mais recente do Python3 do Anaconda. Agora, instale a versão baixada do Anaconda. Instalando o Jupyter Notebook usando pip:

python3 -m pip install --upgrade pip
python3 -m pip instalar jupyter

Iniciando o Jupyter Notebook

jupyter notebook

Shift+Enter => executa a celula do notebook

markdown jupyter

Adding Headers: Heading can be added by prefixing any line by single or multiple ‘#’ followed by space.
Adding List: Adding List is really simple in Jupyter Notebook. The list can be added by using ‘*’ sign. And the Nested list can be created by using indentation
Adding Latex Equations: Latex expressions can be added by surrounding the latex code by ‘$’ and for writing the expressions in the middle, surrounds the latex code by ‘$$’

Installing Extensions
Most of the extensions can be installed using Python’s pip tool. If an extension can not be installed using pip, then install the extension using the below command.

jupyter nbextension install extension_name
The above only installs the extension but does not enables it. To enable it type the below command in the terminal.

jupyter nbextension enable extension_name