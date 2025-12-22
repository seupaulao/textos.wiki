                        ---- CURSO DE R ----

# --------------------- BASICO --------------------

## colocando uma coluna numa variavel
coisa = table(dados$estado)

coisa <- table(dados$estado)

## imprimindo 

print(coisa)

## concatenando elementos

texto <- "incrivel"
paste("R eh", texto)

## multiplas variaveis

var1 <- var2 <- var3 <- "Orange"

## regras para nome de variáveis

A variable can have a short name (like x and y) or a more descriptive name (age, carname, total_volume). 
Rules for R variables are:

    A variable name must start with a letter and can be a combination of letters, digits, period(.)
    and underscore(_). If it starts with period(.), it cannot be followed by a digit.
    A variable name cannot start with a number or underscore (_)
    Variable names are case-sensitive (age, Age and AGE are three different variables)
    Reserved words cannot be used as variables (TRUE, FALSE, NULL, if...)
    
### tipos de dados


    numeric - (10.5, 55, 787)
    integer - (1L, 55L, 100L, where the letter "L" declares this as an integer)
    complex - (9 + 3i, where "i" is the imaginary part)
    character (a.k.a. string) - ("k", "R is exciting", "FALSE", "11.5")
    logical (a.k.a. boolean) - (TRUE or FALSE)

### testar o tipo de dados
### usar class

x <- 10.5
class(x)     # numeric

### comentários

# colocar um serquilha na frente

### ha 3 tipos numericos

x <- 10.5   # numeric
y <- 10L    # integer
z <- 1i     # complex 

### operações booleanas

10 > 9    # TRUE because 10 is greater than 9
10 == 9   # FALSE because 10 is not equal to 9
10 < 9    # FALSE because 10 is greater than 9 

### operadores

+ 	Addition 	x + y 	
- 	Subtraction 	x - y 	
* 	Multiplication 	x * y 	
/ 	Division 	x / y 	
^ 	Exponent 	x ^ y 	
%% 	Modulus (Remainder from division) 	x %% y 	
%/% 	Integer Division 	x%/%y

== 	Equal 	                	x == y 	
!= 	Not equal 			x != y 	
> 	Greater than 			x > y 	
< 	Less than 			x < y 	
>= 	Greater than or equal to 	x >= y 	
<= 	Less than or equal to 		x <= y


& 	Element-wise Logical AND operator. It returns TRUE if both elements are TRUE
&& 	Logical AND operator - Returns TRUE if both statements are TRUE
| 	Elementwise- Logical OR operator. It returns TRUE if one of the statement is TRUE
|| 	Logical OR operator. It returns TRUE if one of the statement is TRUE.
! 	Logical NOT - returns FALSE if statement is TRUE

: 	Creates a series of numbers in a sequence 	x <- 1:10
%in% 	Find out if an element belongs to a vector 	x %in% y
%*% 	Matrix Multiplication 	x <- Matrix1 %*% Matrix2

### operadores atribuição

my_var <- 3

my_var <<- 3    # is a global assigner

3 -> my_var     # note q eh possivel direcionar a atribuição

3 ->> my_var

my_var # print my_var 

### if-else

a <- 33
b <- 200

if (b > a) {
  print("b is greater than a")
} 

---

a <- 33
b <- 33

if (b > a) {
  print("b is greater than a")
} else if (a == b) {
  print ("a and b are equal")
} 

---

a <- 200
b <- 33

if (b > a) {
  print("b is greater than a")
} else if (a == b) {
  print("a and b are equal")
} else {
  print("a is greater than b")
} 

---

x <- 41

if (x > 10) {
  print("Above ten")
  if (x > 20) {
    print("and also above 20!")
  } else {
    print("but not above 20.")
  }
} else {
  print("below 10.")
} 

---
### operacao AND
a <- 200
b <- 33
c <- 500

if (a > b & c > a) {
  print("Both conditions are true")
} 

---
### operacao OR

a <- 200
b <- 33
c <- 500

if (a > b | a > c) {
  print("At least one of the conditions is true")
} 

### loops

i <- 1
while (i < 6) {
  print(i)
  i <- i + 1
} 


---

dice <- 1
while (dice <= 6) {
  if (dice < 6) {
    print("No Yahtzee")
  } else {
    print("Yahtzee!")
  }
  dice <- dice + 1
} 


---

for (x in 1:10) {
  print(x)
} 

---

fruits <- list("apple", "banana", "cherry")

for (x in fruits) {
  print(x)
} 

---

dice <- c(1, 2, 3, 4, 5, 6)

for (x in dice) {
  print(x)
} 

### break

fruits <- list("apple", "banana", "cherry")

for (x in fruits) {
  if (x == "cherry") {
    break
  }
  print(x)
} 

### nested loops

adj <- list("red", "big", "tasty")

fruits <- list("apple", "banana", "cherry")
  for (x in adj) {
    for (y in fruits) {
      print(paste(x, y))
  }
} 

### funções

my_function <- function() { # create a function with the name my_function
  print("Hello World!")
} 

--- 

### chamando a funoca

my_function <- function() {
  print("Hello World!")
}

my_function() # call the function named my_function 

### argumentos da funcao

my_function <- function(fname) {
  paste(fname, "Griffin")
}

my_function("Peter")
my_function("Lois")
my_function("Stewie") 

--- 

my_function <- function(fname, lname) {
  paste(fname, lname)
}

my_function("Peter", "Griffin") 

### parametro default da funcao

my_function <- function(country = "Norway") {
  paste("I am from", country)
}

my_function("Sweden")
my_function("India")
my_function() # will get the default value, which is Norway
my_function("USA") 

### retornando valores da funcao

my_function <- function(x) {
  return (5 * x)
}

print(my_function(3))
print(my_function(5))
print(my_function(9)) 

### nested functions

Nested_function <- function(x, y) {
  a <- x + y
  return(a)
}

Nested_function(Nested_function(2,2), Nested_function(3,3)) 

The function tells x to add y.

The first input Nested_function(2,2) is "x" of the main function.

The second input Nested_function(3,3) is "y" of the main function.

The output is therefore (2+2) + (3+3) = 10.

----

Outer_func <- function(x) {
  Inner_func <- function(y) {
    a <- x + y
    return(a)
  }
  return (Inner_func)
}
output <- Outer_func(3) # To call the Outer_func
output(5) 

You cannot directly call the function because the Inner_func has been defined (nested) inside the Outer_func.

We need to call Outer_func first in order to call Inner_func as a second step.

We need to create a new variable called output and give it a value, which is 3 here.

We then print the output with the desired value of "y", which in this case is 5.

The output is therefore 8 (3 + 5).

### recursão

tri_recursion <- function(k) {
  if (k > 0) {
    result <- k + tri_recursion(k - 1)
    print(result)
  } else {
    result = 0
    return(result)
  }
}
tri_recursion(6) 

### variaveis globais

txt <- "global variable"
my_function <- function() {
  txt = "fantastic"
  paste("R is", txt)
}

my_function()

txt # print txt 

---

## criando um vetor

vect <- c(5, 3, 4,5, NA, 64, 25, NA, 19)

numbers <- 1:10

numbers1 <- 1.5:6.5

log_values <- c(TRUE, FALSE, TRUE, FALSE)

### tamanho do vetor
fruits <- c("banana", "apple", "orange")
length(fruits) 

### ordenacao vetor
fruits <- c("banana", "apple", "orange", "mango", "lemon")
numbers <- c(13, 3, 5, 7, 20, 2)

sort(fruits)  # Sort a string
sort(numbers) # Sort numbers 

### acessando elementos do vetor
fruits <- c("banana", "apple", "orange")
fruits[1] 

### mudando um item do vetor
fruits <- c("banana", "apple", "orange", "mango", "lemon")
fruits[1] <- "pear"
fruits 

### repetindo vetores

repeat_each <- rep(c(1,2,3), each = 3)  # 1 1 1 2 2 2 3 3 3

repeat_times <- rep(c(1,2,3), times = 3) # 1 2 3 1 2 3 1 2 3 

repeat_indepent <- rep(c(1,2,3), times = c(5,2,1)) # 1 1 1 1 1 2 2 3 

### listas

thislist <- list("apple", "banana", "cherry")

### verificando se um elemento existe na lista

thislist <- list("apple", "banana", "cherry")
"apple" %in% thislist

### adicionando elementos na lista

thislist <- list("apple", "banana", "cherry")
append(thislist, "orange") 

### removendo elementos da lista

thislist <- list("apple", "banana", "cherry")
newlist <- thislist[-1]
newlist 

### Range of Indexes

thislist <- list("apple", "banana", "cherry", "orange", "kiwi", "melon", "mango")
(thislist)[2:5] 

### Loop Through a List

thislist <- list("apple", "banana", "cherry")
for (x in thislist) {
  print(x)
} 

### Join Two Lists

list1 <- list("a", "b", "c")
list2 <- list(1,2,3)
list3 <- c(list1,list2)

### matrizes

# Create a matrix
thismatrix <- matrix(c(1,2,3,4,5,6), nrow = 3, ncol = 2)

# Print the matrix
thismatrix 

thismatrix <- matrix(c("apple", "banana", "cherry", "orange"), nrow = 2, ncol = 2)

thismatrix <- matrix(c("apple", "banana", "cherry", "orange"), nrow = 2, ncol = 2)
thismatrix[1, 2]

thismatrix <- matrix(c("apple", "banana", "cherry", "orange"), nrow = 2, ncol = 2)
# acessando uma linha da matriz
thismatrix[2,]

thismatrix <- matrix(c("apple", "banana", "cherry", "orange"), nrow = 2, ncol = 2)
# acessando uma coluna da matriz
thismatrix[,2]

thismatrix <- matrix(c("apple", "banana", "cherry", "orange","grape", "pineapple", "pear", "melon", "fig"), nrow = 3, ncol = 3)
# acessando mais q uma linha
thismatrix[c(1,2),] 

thismatrix <- matrix(c("apple", "banana", "cherry", "orange","grape", "pineapple", "pear", "melon", "fig"), nrow = 3, ncol = 3)
# acessando mais q uma coluna
thismatrix[, c(1,2)] 

thismatrix <- matrix(c("apple", "banana", "cherry", "orange","grape", "pineapple", "pear", "melon", "fig"), nrow = 3, ncol = 3)
#adicionando colunas
newmatrix <- cbind(thismatrix, c("strawberry", "blueberry", "raspberry"))

# adicionando uma linha
newmatrix <- rbind(thismatrix, c("strawberry", "blueberry", "raspberry"))

#Remove the first row and the first column
thismatrix <- thismatrix[-c(1), -c(1)]

# verificando se um item existe na matriz
"apple" %in% thismatrix 

# retorna o numero de linhas e colunas da matriz
dim(thismatrix) 

# encontra a dimensão da matriz
length(thismatrix)

# loop  na matriz
for (rows in 1:nrow(thismatrix)) {
  for (columns in 1:ncol(thismatrix)) {
    print(thismatrix[rows, columns])
  }
} 

# combinando 2 matrizes
Matrix1 <- matrix(c("apple", "banana", "cherry", "grape"), nrow = 2, ncol = 2)
Matrix2 <- matrix(c("orange", "mango", "pineapple", "watermelon"), nrow = 2, ncol = 2)

## Adding it as a rows
Matrix_Combined <- rbind(Matrix1, Matrix2)
Matrix_Combined

## Adding it as a columns
Matrix_Combined <- cbind(Matrix1, Matrix2)
Matrix_Combined 

---

### Arrays

# An array with one dimension with values ranging from 1 to 24
thisarray <- c(1:24)
thisarray

# An array with more than one dimension
multiarray <- array(thisarray, dim = c(4, 3, 2))
multiarray 

# acessando itens
thisarray <- c(1:24)
multiarray <- array(thisarray, dim = c(4, 3, 2))
multiarray[2, 3, 2] 

---

thisarray <- c(1:24)

# Access all the items from the first row from matrix one
multiarray <- array(thisarray, dim = c(4, 3, 2))
multiarray[c(1),,1]

# Access all the items from the first column from matrix one
multiarray <- array(thisarray, dim = c(4, 3, 2))
multiarray[,c(1),1]  

---
Check if the value "2" is present in the array:
thisarray <- c(1:24)
multiarray <- array(thisarray, dim = c(4, 3, 2))
2 %in% multiarray 

---
# quantidade de itens

thisarray <- c(1:24)
multiarray <- array(thisarray, dim = c(4, 3, 2))
dim(multiarray) 

---
# tamanho/dimensão do array

thisarray <- c(1:24)
multiarray <- array(thisarray, dim = c(4, 3, 2))
length(multiarray) 

---
# loop

thisarray <- c(1:24)
multiarray <- array(thisarray, dim = c(4, 3, 2))

for(x in multiarray){
  print(x)
} 

### Fatores

são usados para categorizar dados

Exemplo de fatores:
    Demography: Male/Female
    Music: Rock, Pop, Classic, Jazz
    Training: Strength, Stamina

# Create a factor
music_genre <- factor(c("Jazz", "Rock", "Classic", "Classic", "Pop", "Jazz", "Rock", "Jazz"))

# niveis do fator
levels(music_genre) 

# length fator
length(music_genre)

# acessando itens do fator
music_genre[3] 

# mudando o item do fator - se o item nao existe, vai dar ERRO
music_genre[3]  <- "Pop"


### Dataframe

# Create a data frame
Data_Frame <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

# acessando itens

Data_Frame[1]

Data_Frame[["Training"]]

Data_Frame$Training 

# Add a new row
New_row_DF <- rbind(Data_Frame, c("Strength", 110, 110))

# Add a new column
New_col_DF <- cbind(Data_Frame, Steps = c(1000, 6000, 2000))

# Remove the first row and column
Data_Frame_New <- Data_Frame[-c(1), -c(1)]

# amount

dim(Data_Frame) 

# numero de colunas e linhas

ncol(Data_Frame)
nrow(Data_Frame) 

# length

length(Data_Frame) 

# combinando 2 dataframes em linha
New_Data_Frame <- rbind(Data_Frame1, Data_Frame2)

# combinando 2 dataframes em coluna
New_Data_Frame <- cbind(Data_Frame1, Data_Frame2)

## lendo CSV
dados=read.csv("Churn.csv", sep=";", na.strings="",stringsAsFactors=T)

## estatistica basica - para dados não categóricos
summary(dados)

## para tentar mostrar os dados categoricos de uma coluna
unique(dados$estados)

## os primeiros itens
head(dados)

## selecionando uma coluna
dados$estado

## ------------- graficos basicos -------------

## grafico de barra
barplot(table(dados$estado), main="estados", xlab="estados")

## grafico de caixa
boxplot(dados$score)

## histograma
hist(dados$score)

# ---------------- Funcoes estatisticas basicas ----------------

## mediana removendo valores nulos

median(dados$salario, na.rm=T)

## media removendo valores nulos

mean(dados$salario, na.rm=T)

## quantidade de itens removendo valores nulos

count(dados$salario, na.rm=T)

## desvio padrao removendo valores nulos

sd(dados$salario, na.rm=T)

# ---------------- LIMPEZA ------------------

## removendo os valores nulo de uma vetor

vect <- vect [complete.cases(vect)]

## removendo os valores nulo de uma dataframe

df <- df[complete.cases(df), ] 

## removendo os valores não nulos de uma dataframe

df <- df[!complete.cases(df), ] 

## verificando se um dataframe ainda possui valores não nulos

df[!complete.cases(df), ]

## eliminando linhas com valores não nulos em determinadas colunas

df <- df[complete.cases(df[ , c('A', 'B')]), ]

## limpeza - preenchendo dados com mediana
dados[is.na(dados$salario),]$salario = median(dados$salario, na.rm=T)

## limpeza - verificndo se ha dados nao nulos
dados[!complete.cases(dados$salario),]

## limpando dados categoricos
unique(dados$genero)
dados[is.na(dados$genero) | dados$genero == "M",]$genero = "Masculino"
dados[dados$genero == "F" | dados$genero == "Fem",]$genero = "Feminino"

## removendo valores categoricos sem ocorrencia
dados$genero = factor(dados$genero)

## removendo valores excedentes de um limite
dados[dados$idade < 0 | dados$idade > 110,]$idade 
dados[dados$idade < 0 | dados$idade > 110,]$idade = median(dados$idade)

## verificando valores duplicados
x = dados[duplicated(dados$id),]

Ex : aqui o valor duplicado foi 82 [nao-categorico]

## removendo valores duplicados, pegou o valor duplicado no vetor, primeiro elemento == ID

dados = dados[-c(82),]

## preenchendo valores fora do dominio com algum valor

dados[!dados$estado %in% c("RS","PR","SC"),]$estado="RS"
dados$estado = factor(dados$estado)

## removendo outliers baseado no desvio padrao com a mediana
desv = sd(dados$salario, na.rm=T)
dados[dados$salario >= 2 * desv,]$salario
boxplot(dados$salario)
boxplot(dados$salario, outline=F)
boxplot(dados$salario)$out
dados[dados$salario >= 2*desv,]$salario = median(dados$salario)
dados[dados$salario >= 2 * desv,]$salario


## ------------------ Mais Graficos------------------

## histograma
hist( trees$Height)
hist( trees$Height,  main="Árvores", ylab="Frequência",xlab="Altura", col="blue")
hist( trees$Height,  main="Árvores", ylab="Frequência",xlab="Altura", col="blue",
      density=20, breaks=20    )
      
## Dispersão

plot(trees$Girth, trees$Volume)
plot(trees$Girth, trees$Volume, main="Árvores")
plot(trees$Girth, trees$Volume, ylab="Cirunferência", xlab="Volume", col="blue", main="Árvores")
#pch muda o elementog gráfico
plot(trees$Girth, trees$Volume, ylab="Cirunferência", xlab="Volume", col="blue", main="Árvores", pch=20)

## mudando o tipo
plot(trees$Girth, trees$Volume, ylab="Cirunferência", xlab="Volume", col="blue", main="Árovres", pch=20, type="l")

##Legenda com dimensão categórica
plot(CO2$conc, CO2$uptake,pch=20, col= CO2$Treatment)
#"bottom", "bottomleft", "left", "topleft", "top", "topright", "right" and "center"
legend("bottomright",legend=c("nonchilled","chilled"),cex=1, fill=c("black","red")) 

## Boxplot
boxplot(trees$Volume, main= "Árvores", xlab = "Volume")
boxplot(trees$Volume, main= "Árvores", xlab = "Volume", col="blue", horizontal=TRUE ) 
boxplot(trees$Volume, main="Árvores", xlab = "Volume", col="blue",outline=F )

## notch
boxplot( trees$Height, main="Árvores", xlab = "Altura", col="blue",  notch=TRUE )
#dados do gráfico
boxplot.stats(trees$Height)
#lê apenas uma informação
boxplot.stats(trees$Height)$stats

## Agregação
## InsectSprays
spray = aggregate(. ~ spray, data=InsectSprays,sum)
spray 

##Gráfico de Barras
#Executar com ctrl+shift+enter
barplot(spray$count,col= gray.colors(6), xlab="Spray", ylab="Total", names.arg=spray$spray)
box()

## Gráfico de Setor - Pizza
pie(spray$count, labels= spray$spray, main="Spray",col=c(1:6))

## Pizza com legenda
pie(spray$count,labels=NA,  main="Spray",col=c(1:6))
legend("bottomright",legend=spray$spray ,cex=1, fill=c(1:6))

## ------------------ Graficos - Stargazer-------------

## install.packages("stargazer")
library(stargazer)

## Formato Latex
stargazer(iris)

## Html
stargazer(iris, type="html")

## Texto
stargazer(iris, type="text")

##Salva em Disco
stargazer(women, out="women.tex", summary=FALSE)

## ---------------- Grafico - Lattice ------------------

library(lattice)

## Boxplot
bwplot(trees$Volume)
bwplot(trees$Volume, main="Árvores",xlab="Volume")

## Histograma
### Aspecto é a proporção, nint número de quebras, type: percent, count, density
histogram(trees$Volume, main="Árvores",xlab="Volume",aspect=1, type = "percent", nint=5 )

## Histograma condicional

### Peso das galinhas de acordo com alimentação
chickwts

### histrograma
histogram(chickwts$weight)

### agregamos dados
aggregate(chickwts$weight, by=list(chickwts$feed), FUN=sum)

### histograma condicional
histogram( ~weight | feed, data=chickwts)

## Gráfico de dispersão condicional
### CO2, seis plantas em dois locais, refrigeradas ou não durante a noite
### CO2, conc: concentração de co2, uptake: captação de co2

CO2
xyplot(CO2$conc ~  CO2$uptake)

### type é a origem 
xyplot(CO2$conc ~  CO2$uptake | CO2$Type)

### regrigerado ou não
xyplot(CO2$conc ~  CO2$uptake | CO2$Treatment)

## Cancer de esofago
### agegp: idade, alcgp: alcool, tobgp: tabaco

esoph
dotplot(esoph$alcgp ~ esoph$ncontrols, data=esoph)
dotplot(esoph$alcgp ~ esoph$ncontrols | esoph$tobgp)

## Matriz de dispersão
splom(~CO2[4:5] | CO2$Type, CO2)

## Densidade condicional
densityplot(~CO2$conc | CO2$Treatment, plot.points=FALSE)
densityplot(CO2$conc)
densityplot(~CO2$conc | CO2$Treatment)
densityplot(~CO2$conc | CO2$Treatment, plot.points=FALSE)

## Gráfico 3D
### Spray para repelir abelhas
OrchardSprays
cloud(decrease ~  rowpos * colpos, data=OrchardSprays)
cloud(decrease ~  rowpos * colpos, groups=treatment, data=OrchardSprays)

## Level plot
### Circunferência, largura e volume de árvores
trees
levelplot(Girth ~ Height * Volume, data=trees)

# ==================== Estatística 1 ==========================


## ------------------------ Amostragem Simples -------------------------

### 150 amostras, de zero e 1, com reposição, prob. equivalentes
amostra = sample(c(0,1), 150, replace = TRUE, prob=c(0.5,0.5))
amostra
summary(as.factor(amostra))

### 150 amostras, de zero e 1, com reposição, mais chances para zero
amostra = sample(c(0,1), 150, replace = TRUE, prob=c(0.7,0.3))
amostra
summary(as.factor(amostra))

### 150 amostras, de 1 a 1000, sem reposição, prob. equivalentes
amostra = sample(c(1:1000), 150, replace = FALSE)
amostra

### Gerado amostra de conjuntos de dados
### 30% dos dados de iris
amostra = sample(c(0,1), 150, replace = TRUE, prob=c(0.7,0.3))
summary(as.factor(amostra))

### Gera a amostra
amostrairis = iris[amostra==1,]
amostrairis
dim(amostrairis)

### Repetir experimento
set.seed(2345)
sample(c(1000), 1)

### Repetindo
set.seed(2345)
sample(c(1000), 1)

## ----------------- Amostragem estratificaca ----------------

#install.packages("sampling")
library("sampling")

### Proporção
propocao = 25

### Srswor amostra simples sem reposição, srswr com reposição, poisson, systematic
### a ordem de size é que está no conjunto de dados
amostrairis2=strata(data=iris,
                    stratanames=c("Species"),size=c(rep( propocao,3)), method="srswor")

### Resultado
summary(amostrairis2)

### Dados de infertilidade
infert
summary(infert)

### Amostragem por estratos de education
amostra=strata(data=infert,
               stratanames=c("education"),size=c(5,48,47), method="srswor")

### Resultado
amostra
summary(amostra)

## --------------------------- Amostra Sistemática -----------------

#install.packages("TeachingSampling")

library("TeachingSampling")

### Amostra sistematica de tamanha 150, 10 grupos
amostra = S.SY(150, 10)
amostra

### Tamanho
dim(amostra)

### Usamos em iris
amostrairis = iris[amostra,]

### Verificamos
amostrairis

### Tamanho
dim(amostrairis)

## ------------------------- Medidas de Centralidade e Variabilidade ----------------------------
### Dados dos jogadores
jogadores = c(40000,18000,12000,250000,30000,140000,300000,40000,800000)

### Média
mean(jogadores)

### Mediana
median(jogadores)

### Quartis
quartis  = quantile(jogadores)
quartis

### 3º quartil
quartis[4]

### Desvio padrão
sd(jogadores)

### Resumo
summary(jogadores)

## ------------------- Teorema Central do Limite -------------------

### omitir warnings
options(warn=-1)

install.packages("semTools")
library(semTools)

### Inicializa um vetor 
z = rep(0,500)

### Gera as amostras
for (i in 1:500) {
  m = mvrnonnorm(1000, c(1, 2), matrix(c(10, 2, 2, 5), 2, 2),
                 skewness = c(5, 2), kurtosis = c(3, 3))
  #grava a média da amostra
  z[i] =mean(m)
  
  #imprime as 3 primeiras
  if (i<4){
   
    hist(m,breaks=50, main= paste0("Histrograma ", i ))
  }
}

### Imprime a distribuição da média das amostras
hist(z)

## --------------- Testes de Normalidade ---------------
### Repetir o experimento
set.seed(123)

### Gera mil variáveis normalmente distribuidas
x = rnorm(1000)

### Gráfico QQ
### rodar com Ctrl+shift+enter
qqnorm(x)

### linha
qqline(x)

### Teste de Shapiro
### Valor de p acima de 0,05, não há indício para a não confirmar a hipótese nula de dados normalmente distribuidos
shapiro.test(x) 

### Histograma com linha de densidade
###rodar com Ctrl+shift+enter
hist(x, main="")
par(new=TRUE)
plot(density(x),ylab = "", xlab = "", axes=F, lwd=2.5 ) 

### Dados não normalmente distribuidos
### rodar com Ctrl+shift+enter

install.packages("semTools")
library(semTools)
m = mvrnonnorm(1000, c(1, 2), matrix(c(10, 2, 2, 5), 2, 2),
                 skewness = c(5, 2), kurtosis = c(3, 3))
qqnorm(m)
qqline(m)


shapiro.test(m)

### rodar com Ctrl+shift+enter
hist(m, main="")
par(new=TRUE)
plot(density(m),ylab = "", xlab = "", axes=F, lwd=2.5 ) 


# ==================== Estatística 2 ==========================

## ---------------------- Pequenas e Grande Amostras ----------------

### Pequenas e Grandes Amostras
### Espera-se uma média de 3,5
### Amostra pequena
x = sample(1:6,6,replace = T)
mean(x)

### Amostra grande
x = sample(1:6,10000,replace = T)
mean(x)

## ------------------- Distribuição t de Student ---------------------
---
### Salario de cientistas 75 por hora. Amostra 9. S=10. Qual a probabilidade de ser menor que 80 hora?
### t=1.5, graus de liberdade
pt(1.5, 8)

### Qual a proabilidade de ser maior que 80
pt(1.5,8,lower.tail=F)
1 - pt(1.5,8)

### Somando as 2 caudas
pt(1.5, 8) + pt(1.5,8,lower.tail=F)

## ---------------- distribuicao binomial ------------------

### x = eventos, p = probabilidades, size = eventos
### Se jogar uma moeda 5 vezes, qual a prob. de dar cara 3 vezes?
dbinom(x=3,size=5,prob=0.5)

### Se eu passar 4 sinais de quatro tempos cada. Qual a probabilidade de eu pegar 0,1,2,3 e 4 sinais verdes?

pbinom(q=4, size=4, prob=0.25)

### Se você fizer a prova de um concurso com 12 questões. “chutando” todas as questões, qual a probabilidade de acertar 7 questões? (4 alternativas cada questão)

dbinom(x=7,size=12,prob=0.25)

### Se eu passar 4 sinais de quatro tempos cada. Qual a probabilidade de eu pegar 3 OU MAIS sinais verdes?

pbinom(q=2, size=4, prob=0.25, lower.tail = F)
dbinom(x=3,size=4,prob=0.25) + dbinom(x=4,size=4,prob=0.25)
1 - pbinom(q=2, size=4, prob=0.25)

## ----------------- Distribuição de Poisson -----------------
dpois = probabilidade pontual
ppois = cumulativa
lower.tail False = maior que, cauda direta da distribuição

### O número de acidentes em um dia é igual a 2, qual a proabilidade de ocorrerem 3 em 1 dia?
dpois(3,lambda=2)

### O número de acidentes em um dia é igual a 2, qual a proabilidade de ocorrerem 3 OU MENOS em 1 dia?
ppois(3,lambda=2)

### O número de acidentes em um dia é igual a 2, qual a proabilidade de ocorrerem MENOS DO QUE 3 em 1 dia?
ppois(2,lambda = 2)
dpois(0,lambda=2) + dpois(1,lambda=2) + dpois(2,lambda=2)

### O número de acidentes em um dia é igual a 2, qual a proabilidade de ocorrerem MAIS DO QUE 3 em 1 dia?
ppois(3,lambda=2, lower.tail = F) 
1 - ppois(3,lambda=2) 

## ----------------------- Quiquadrado ------------------

### Criamos o conjunto de dados para teste
novela = matrix(c(19,6,43,32),nrow=2, byrow=T)
rownames(novela) = c("Masculino","Feminino")
colnames(novela) = c("Assiste","NaoAssiste")
novela

### Executar Quiquadrado
### Valor de p é maior que 0,05 não há evidências de diferença significativa (hipótese nula)
chisq.test(novela)

### Alteramos a proporção de homens que assiste e não 
### Executamos o teste novamente, agora valor de p menor que 0,05
novela = matrix(c(22,3,43,32),nrow=2, byrow=T)
rownames(novela) = c("Masculino","Feminino")
colnames(novela) = c("Assiste","NaoAssiste")
novela
chisq.test(novela)

## ----------------------- Anova ----------------------
### Carrega dados
tratamento = read.csv("anova.csv", sep=";")
tratamento

### Visulizamos os distribuição dos remedios por horas
boxplot(tratamento$Horas ~ tratamento$Remedio)

### Executamos Análise de variância
### Observar valor de p maior que 0,05 (Pr(>F))
### Hipótese nula de que não há diferença significativa
an =  aov(Horas ~ Remedio, data=tratamento)
summary(an)

### Anova de dois fatores
### Nenhum valor de P mostra diferença significativa
an =  aov(Horas ~ Remedio * Sexo, data=tratamento)
summary(an)

### Se houver diferença o teste de Tukey é executado
tukey = TukeyHSD(an)
tukey

### Gráficos do teste
plot(tukey)

## ----------------------- Regressão Linear ----------------------

#install.packages("corrgram")
library(corrgram)
cars
dim(cars)

### Correlação entre distância e velocidade de parada
cor(cars)
corrgram(cars, order=TRUE, lower.panel=panel.shade,
         upper.panel=panel.pie, text.panel=panel.txt,
         main="Carros")

### Geramos o modelo usando função lm
### Queremos prever a velocidade que o carro estava baseado na distância de parada
### Interceptação e Inclinação o quanto a variável depe. aumenta com o aumento da variavel indepenente
modelo = lm(speed ~ dist, data=cars)
modelo

### Visualização da relação entre variáveis e linha de melhor ajuste
### Executar com Crtrl+ Shift + Enter
plot(speed ~ dist, data=cars, ylab = "Velocidade", xlab=" Distância", main="Carros")
abline(modelo)

### Podemos fazer uma previsão usando diretamente os coeficientes
### Qual velocidade se levou 22 pra parar?
modelo$coefficients
modelo$coefficients[1] + modelo$coefficients[2] * 22

### Usando predict

predict(modelo,data.frame(dist = 22))

### Analisando melhor o modelo
summary(modelo)
modelo$coefficients
modelo$residuals
hist(modelo$residuals)
modelo$fitted.values
plot(modelo$fitted.values, cars$dist)

## ----------------------- Regressão Linear Multipla ---------------------

### Carros,com consumo e outros aspectos
### mpg: consumo, hp cavalos, cyl numero de cilindros, disp cilindradas

install.packages("corrgram")
library(corrgram)
mtcars
dim(mtcars)

### Correlação
cor(mtcars[1:4])
corrgram(mtcars[1:4], order=TRUE, lower.panel=panel.shade,
         upper.panel=panel.pie, text.panel=panel.txt,
         main="Carros")

### Analisamos cilindradas vs consumo
plot(mtcars$mpg ~ mtcars$disp, ylab="Consumo", xlab="Cilindradas", main="Carros")

### Modelo usando cilindradas para prever consumo
### Interceptação e Inclinação
modelo = lm(mpg ~ disp, data=mtcars)
modelo

### Coeficiente de Determinação (71% da variavel dependente é explicada pela variavel explanatória)
### R2 ajustado
summary(modelo)$r.squared 
summary(modelo)$adj.r.squared

### Gráfico com linha do modelo
plot(mpg ~ disp, data=mtcars,ylab="Consumo", xlab="Cilindradas", main="Carros")
abline(modelo)

### Prevendo consumo com 200 cilindradas
predict(modelo,data.frame(disp = 200))

### Adicionamos mais duas variável indepedentes, hp e cilindros
modelo = lm(mpg ~ disp +  hp + cyl, data=mtcars)
modelo

### Coeficiente de Determinação (71% da variavel dependente é explicada pela variavel explanatória)
### R2 ajustado
summary(modelo)$r.squared 
summary(modelo)$adj.r.squared

### Prevendo consumo com 200 cilindradas, 100 hp e 4 cilindros
predict(modelo,data.frame(disp = 200, hp=100, cyl=4))

## ---------------------- Regressão Logistica --------------------
### Carga de dados
eleicao = read.csv("Eleicao.csv",sep=';',header=T)
eleicao

### Gráfico e visualização
plot(eleicao$DESPESAS,eleicao$SITUACAO)
summary(eleicao)

### Correlação
cor(eleicao$DESPESAS,eleicao$SITUACAO)

### Modelo de Regressão Logística
modelo = glm(SITUACAO ~ DESPESAS,data=eleicao,family="binomial") 
summary(modelo)

### Modelo comparado aos dados
plot(eleicao$DESPESAS,eleicao$SITUACAO,col='red',pch=20)
points(eleicao$DESPESAS, modelo$fitted, pch=4)

### Testar o modelo com os próprios candidatos
prever = predict(modelo,newdata=eleicao,type="response"  )
prever = prever >= 0.5
prever

### Avaliar performance
confusao = table(prever,eleicao$SITUACAO)
confusao
taxaacerto = (confusao[1] + confusao[4]) / sum(confusao)
taxaacerto

### Novos candidatos
prevereleicao = read.csv("NovosCandidatos.csv",sep=';',header=T)
prevereleicao

### Previsão
prevereleicao$RESULT = predict(modelo,newdata=prevereleicao,type="response") 
prevereleicao$RESULT
prevereleicao$RESULT >= 0.5

## ----------------------- Séries Temporais --------------------

install.packages("forecast")
library(forecast)

### Conhecendo os dados
AirPassengers
start(AirPassengers)
end(AirPassengers)
frequency(AirPassengers)

### Gráficos
plot(AirPassengers)
plot(aggregate(AirPassengers))

### Gera uma janela
subst = window(AirPassengers,start=c(1960,1), end=c(1960,12))
subst
plot(subst)

### Decomposição
dec = decompose(AirPassengers)
dec

attributes(dec)
dec$seasonal

### Analisando os elementos da decomposição
plot(dec)
plot(dec$x)
plot(dec$seasonal)
plot(dec$trend)
plot(dec$random)

### Suavização Exponencial
### suavização exponencial
ets = ets(AirPassengers)
ets

###Previsão
previsao = forecast(ets, h=12)
plot(previsao)
previsao

### Arima
arima = auto.arima(AirPassengers)
arima

### Previsão
previsao = forecast(arima, h=12)
plot(previsao)
previsao

# ============================ Machine Learning =========================

## ----------------- Arvores de Regressao ------------------

#install.packages("rpart")
#install.packages("forecast")
library(rpart)
library(forecast)

### Criamos o modelo prevendo Sepal.Length
modelo = rpart(Sepal.Length ~ Sepal.Width + Petal.Length +  Species ,data=iris)
modelo
summary(modelo)

### Visualização
plot(modelo)
text(modelo)
predicao = predict(modelo, iris)
head(predicao)

### Comparamos previsão com dados reais
comparacao = cbind(predicao,iris$Sepal.Length,predicao - iris$Sepal.Length )
head(comparacao)

### Verificamos métricas de erro de nosso modelo
accuracy(predicao,iris$Sepal.Length)

## ----------------- Arvores de Classificacao ------------------

#install.packages('rpart',dependencies=T)
library(rpart)

### Carrega dados de credito e separa em treino e teste
credito = read.csv("Credit.csv")
credito
amostra = sample(2,1000,replace=T, prob=c(0.7,0.3))
creditotreino = credito[amostra==1,]
creditoteste = credito[amostra==2,]

### Cria modelo, método para classificação
arvore = rpart(class ~ ., data=creditotreino,  method="class")
print(arvore)

### Impressão da árvore
plot(arvore)
text(arvore, use.n=TRUE, all=TRUE, cex=.8)

### Previsao
teste = predict(arvore,newdata=creditoteste)
head(teste)

### Adiciona a coluna teste a creditoteste

cred = cbind(creditoteste,teste)
cred

### Cria coluna com resultado categórico
cred['Result'] = ifelse(cred$bad>=0.5,"bad","good")
cred

### Matriz de Confusão
confusao = table(cred$class,cred$Result)
confusao
taxaacerto = (confusao[1] + confusao[4]) / sum(confusao)
taxaacerto

## ----------------- Naive Bayes ------------------

#install.packages("e1071")
library(e1071)

### Dados de Crédito de Banco Alemão
credito = read.csv("Credit.csv")
head(credito)
dim(credito)

credito$class = as.factor(credito$class)

### Separamos dados de treino e teste
amostra = sample(2,1000,replace=T, prob=c(0.7,0.3))
amostra
creditotreino = credito[amostra==1,]
creditoteste = credito[amostra==2,]

### Dimensões dos conjuntos
dim(creditotreino)
dim(creditoteste)

### Criamos o modelo
modelo <- naiveBayes(class ~., creditotreino)
modelo

### Previsão
predicao <- predict(modelo,creditoteste)
predicao

### Matriz de Confusão
confusao = table(creditoteste$class,predicao)
confusao
taxaacerto = (confusao[1] + confusao[4]) / sum(confusao)
taxaerro = (confusao[2] + confusao[3]) / sum(confusao)
taxaacerto
taxaerro

## ----------------- Seleção de Atributos ------------------

#install.packages("e1071")
#install.packages("randomForest")
library(e1071)
library(randomForest)
credito = read.csv("Credit.csv")
credito$class = as.factor(credito$class)

### Divididos os dados em treino e teste
### Definimos semente para ser possível repetir o experimento
set.seed(234)
amostra = sample(2,1000,replace=T, prob=c(0.7,0.3))
creditotreino = credito[amostra==1,]
creditoteste = credito[amostra==2,]

### Criamos um primeiro modelo com todos os atributos
### Avaliamos a acurácia/precisão

modelo = svm(class ~., creditotreino)
predicao = predict(modelo,creditoteste)
confusao = table(creditoteste$class,predicao)
taxaacerto = (confusao[1] + confusao[4]) / sum(confusao)
taxaacerto

### Aplicamos um método de seleção de atributos
importancia  = randomForest(class ~ ., data = creditotreino)
col = importance(importancia)
col
varImpPlot(importancia)

### Criamos um segundo modelo com as variáveis independentes mais importantes
modelo = svm(class ~ credit_amount + age + duration + checking_status ,creditotreino)
predicao = predict(modelo,creditoteste)
confusao = table(creditoteste$class,predicao)
taxaacerto = (confusao[1] + confusao[4]) / sum(confusao)
taxaacerto

## ------------------------ Aprendizado Baseado em Instancia ----------------

#install.packages("class")
library(class)

head(iris)
summary(iris)

### Dividimos em treino e classificação
amostra = sample(2,150,replace=T, prob=c(0.7,0.3))
iristreino = iris[amostra==1,]
iristeste = iris[amostra==2,]
dim(iristreino)
dim(iristeste)

### Fazemos a classificação sem criar modelo
### Dados de treino (instâncias), dados de teste, classe real, número de vizinhos considerados

previsao = knn(iristreino[,1:4],iristeste[,1:4],iristreino[,5],k=3)
previsao

### Matriz de confusão

tabela = table(iristeste[,5],previsao)
tabela

### Avaliamos a performance
(tabela[1] + tabela[5] + tabela[9]) / sum(tabela) 

## ------------------------ Ensamble Learning ----------------

### install.packages('randomForest')
library(randomForest)
credito = read.csv('credit.csv')

### transforma classe em fator
credito$class = as.factor(credito$class)
head(credito)

### Separa dados de treino e teste
amostra = sample(2,1000,replace=T, prob=c(0.7,0.3))
creditotreino = credito[amostra==1,]
creditoteste = credito[amostra==2,]

### Gera o modelo

floresta = randomForest(class ~ .,data=creditotreino, ntree=100,importance=T)
floresta
plot(floresta)

### Previsão

previsao = predict(floresta,creditoteste)
previsao
confusao = table(previsao,creditoteste$class)
confusao

### Avaliação de Performance

taxaacerto = (confusao[1] + confusao[4]) / sum(confusao)
taxaacerto

## ------------------------ Codificação de Categorias ----------------

### install.packages('mltools')
### install.packages('data.table')
library(mltools)
library(data.table)

### Convertemos os dados Titanic para data frame


### Titanic
tit = as.data.frame(Titanic)
tit

### Data matrix é função nativa do R
### Label encoder de Class, Sex e Age

labenc = data.matrix(tit[,1:3])
labenc

### One hot encondig das mesmas colunas

hotenco  = one_hot(as.data.table( tit[,1:3]))
hotenco

## ------------------------ Dimensionamento de Características ----------------

### Padronização
iris_padr =  scale(iris[,1:4])
iris_padr

### Função para Normalização
normaliza = function(x){
  return((x-min(x))/(max(x)-min(x)))
}

### Aplica normalização

iris_norm = normaliza(iris[,1:4])
iris_norm

### Compara os dois modelos

boxplot(iris[,1:4],main="Dados Originais")
boxplot(iris_padr, main="Padronizados")
boxplot(iris_norm, main="Normalizados")

## ------------------------ KMeans ----------------

#install.packages("factoextra")
library(factoextra)

### Conjunto de dados iris
### Geramso o cluster
cluster = kmeans(iris[1:4],centers=3)
cluster
table(iris$Species,cluster$cluster)

### Gráfico
plot(iris$Sepal.Length, iris$Sepal.Width,col=cluster$cluster, pch=20, main="iris")
plot(iris[,1:4],col=cluster$cluster, main="Iris")

### Gráfico especializado

g2 = fviz_cluster(cluster, data=iris[1:4], ellipse.type = "convex", ggtheme = theme_bw(),
                main="Cluster ")
plot(g2)

### Adiciomamos o cluster aos dados originais

iris2 = iris
iris2['grupos'] = cluster$cluster
iris2

###write.csv(iris2,"iri2.csv")

## ---------------- Fuzzi C-means --------------

#install.packages("factoextra")
#install.packages("e1071")
#install.packages("RColorBrewer")
library(factoextra)
library(e1071)
library(RColorBrewer)

### Gera o cluster fuzzy

cluster = cmeans(iris[,1:4], centers=3)
cluster$membership

### Visualizar membeship com heatmap

heatmap(cluster$membership, Colv = NA, Rowv = NA, col =  brewer.pal(n = 9, name = "YlOrRd"))

### Matriz de Confusão

table(iris$Species, cluster$cluster)

### Visualização com factoextra

g = fviz_cluster(list(data = iris[,1:4], cluster=cluster$cluster), ellipse.type = "norm", ggtheme = theme_bw(),
                main="Cluster")
plot(g)


## ---------------- Kmedoids --------------

#install.packages("cluster")
#install.packages("factoextra")
library(cluster)
library(factoextra)

### Gera o cluster

cluster = pam(iris[,1:4],k=3)

### Visualiza

cluster
plot(cluster)
table(iris$Species,cluster$clustering)

### Vizualização com factoextra

g = fviz_cluster(list(data = iris[,1:4], cluster=cluster$cluster), ellipse.type = "norm", ggtheme = theme_bw(),
                main="Cluster")
plot(g)

## ---------------- Hierárquico --------------

#install.packages("gridExtra", dependencies=T)
library(factoextra)

### Cria o cluster

hc = hcut(iris[,-5], k = 3, hc_method = "complete", stand=T)
hc

### Dendograma

plot(hc)

### Dendograma

g1 =   fviz_dend(hc, show_labels = FALSE, rect = TRUE, ggtheme = theme_bw(), main="Cluster Hierárquico")
plot(g1)

### Cluster

g2 = fviz_cluster(hc, ellipse.type = "norm", ggtheme = theme_bw(),
                main="Cluster Hierárquico")
plot(g2)

### Comparação

plot(g1)
plot(g2)

## ---------------- Apriori --------------

#install.packages("arules")
#install.packages("arulesViz")
library(arules)
library(arulesViz)

### Importa as transações

transacoes = read.transactions("transacoes.txt",format="basket",sep=",")
transacoes 
inspect(transacoes)
image(transacoes)

### Minerar

regras = apriori(transacoes, parameter= list(supp=0.5, conf=0.5, minlen=2))
regras
summary(regras)
inspect(regras) 

plot(regras, method="graph", control=list(type="items"))
plot(regras, method="matrix", control=list(type="items"))
plot(regras, method="matrix3D")

write.csv(DATAFRAME(regras),"regras.csv")

## ----------------- Eclat ---------------


#install.packages("arules")
#install.packages("arulesViz")
library(arules)
library("arulesViz")

### Transações

transacoes <-read.transactions("transacoes.txt",format="basket",sep=",")
image(transacoes)

### Gera as regras

regras = eclat(transacoes, parameter = list(minlen=2))
inspect(regras)

### Visualização

plot(regras, method="graph", control=list(type="items"))


# ============================ Redes Neurais =========================

## --------------- Multicamadas --------------

#install.packages("neuralnet")
#install.packages('mltools')
#install.packages('data.table')
#install.packages("caret", dependencies=T)
library(neuralnet)
library(mltools)
library(data.table)
library(caret)

### Dimensionamento de Características - Padronização

iris2 =  scale(iris[,1:4])
iris2 = as.data.frame(iris2)

### Adiciona a classe
iris2$Species = iris$Species
iris2

### Dividimos em treino e teste, usando método do pacote caret

set.seed(1234)
particao = createDataPartition(1:dim(iris2)[1],p=.7)
iristreino = iris2[particao$Resample1,]
iristeste = iris2[- particao$Resample1,]
dim(iristreino)
dim(iristeste)

### One hot encoding para a classe

###Juntamos os atributos com a classe para não perde-los
iristreino = cbind(iristreino[,1:4],one_hot(as.data.table( iristreino[,5])))
iristreino

### Modelo

modelo = neuralnet( V1_setosa  + V1_versicolor  +  V1_virginica  ~ Sepal.Length + Sepal.Width +  Petal.Length + Petal.Width , iristreino, hidden=c(5,4))
print(modelo)
plot(modelo)

### Previsão

teste = compute(modelo,iristeste[,1:4])
teste$net.result
resultado = as.data.frame(teste$net.result)
resultado

### Atribumos nomes as coluns conforme a classe

names(resultado)[1] <- 'setosa'
names(resultado)[2] <- 'versicolor'
names(resultado)[3] <- 'virginica'
resultado

### Usamos o nome das colunas para prencher uma coluna com a classe

resultado$class = colnames(resultado[,1:3])[max.col(resultado[,1:3], ties.method = 'first')]
resultado

### Avaliamos a performance

confusao = table(resultado$class,iristeste$Species)
confusao
sum(diag(confusao) * 100 / sum(confusao))

--------------------------- Deep Learning -------------------------

#install.packages("h2o")
library(h2o)

### Importamos o arquivo para visualização
options(warn=-1)
digitos <- read.csv(gzfile("test.csv.gz"), header=F)
dim(digitos)
head(digitos)

### Visualizamos alguns digitos
dig1 = t(matrix(unlist(digitos[20,-785]), nrow = 28, byrow = F))
dig1 = t(apply(dig, 2, rev))
dig1
digitos[20,785]

dig2 = t(matrix(unlist(digitos[2,-785]), nrow = 28, byrow = F))
dig2 = t(apply(dig2, 2, rev))

dig3 = t(matrix(unlist(digitos[4,-785]), nrow = 28, byrow = F))
dig3 = t(apply(dig3, 2, rev))

dig4 = t(matrix(unlist(digitos[5,-785]), nrow = 28, byrow = F))
dig4 = t(apply(dig4, 2, rev))

### Visualizamos as imagens

image(dig1, col = grey.colors(255))
image(dig2,col=grey.colors(255))
image(dig3,col=grey.colors(255))
image(dig4,col=grey.colors(255))

### Inicialização 

h2o.init()
treino <- h2o.importFile('train.csv.gz')
teste <- h2o.importFile('test.csv.gz')
dim(treino)
head(treino)
colnames(treino)

### transforma a classe em fator
treino[,785] <- as.factor(treino[,785])
teste[,785] <- as.factor(teste[,785])

### Modelo

modelo <- h2o.deeplearning(x = colnames(treino[,1:784]),  y = "C785",  training_frame = treino,  validation_frame = teste,  distribution = "AUTO",  activation = "RectifierWithDropout",  hidden = c(64,64,64),  sparse = TRUE, epochs = 20)
plot(modelo)

### Performance do modelo

h2o.performance(modelo)

### Fazemos um teste, prevendo um novo valor


treino[20,785]
pred <- h2o.predict(modelo, newdata = treino[20,1:784])
pred$predict

# ====================== GRAFOS ====================

```{r}
#install.packages("igraph")
library(igraph)
```
Grafo direcionado, arestas por pares
```{r}
grafo1 = graph(edges=c(1,2,3,4))
plot(grafo1)
```
Grafo conexo
```{r}
grafo2 = graph(edges=c(1,2,2,3,3,4,4,1))
plot(grafo2)
```
Arestas nas duas direções
```{r}
grafo2 = graph(edges=c(1,2,2,3,3,4,4,1,1,4,4,3,3,2,2,1))
plot(grafo2)
```
Laço
```{r}
grafo3 = graph(edges=c(1,2,2,3,3,4,4,1,1,1))
plot(grafo3)
```
Literais, incidência na direção do +
1-+2 = segue na direção do 2
3++4 = duas direções
```{r}
grafo8 = graph_from_literal(1-+2,2-+3,3++4,4+-1)
plot(grafo8)
```
Não direcionado com Literais
```{r}
grafo8 = graph_from_literal(1-2,2-3,3-4,4-1)
plot(grafo8)
```
Grafo desconexo, isolado, grau zero
```{r}
grafo8 = graph_from_literal(1-2-3-4-1,5)
plot(grafo8)
grafo8
```
Objeto Igraph
D--- 4 4 --    números são as dimensões de vértices e arestas
1->2 2->3 3->4 4->1   estrutura do grafo
D/U - direcionado / não direcionado
N nome do grafo
W grafo ponderado (peso nas arestas)
B Tipo do grafo
```{r}
grafo2 = graph(edges=c(1,2,2,3,3,4,4,1))
plot(grafo2)
grafo2
```
Grafo não direcionado
U para não direcionado
```{r}
grafo3 = graph(edges=c(1,2,2,3,3,4,4,1),directed=F )
plot(grafo3)
grafo3
```
Elementos Isolados
Ele completa até o número de n gerando elementos isolados
```{r}
grafo4 = graph(edges=c(1,2,2,3,3,4,4,1),directed=F, n=10 )
plot(grafo4)
```
Vértices Nomeados
```{r}
grafo5 <- graph(edges= c("A", "B", "B", "C", "C", "D","D", "E","E","A","A","C","C","B")) 
plot(grafo5)
```
Outra forma de criar grafos isolados
```{r}
grafo6 <- graph(edges= c("A", "B", "B", "C", "C", "D","D", "E","E","A","A","C","C","B"), isolates=c("F","G"))
plot(grafo6)
#matriz adjacente
grafo6[]
#linha 1
grafo6[1,]
#coluna 1
grafo6[,2]
#nomes dos vértices
V(grafo6)$name
```
Outros atributos
```{r}
grafo7 <- graph(edges= c("Fernando", "Pedro", "José", "Antônio", "Fernando", "José","Fernando", "Antônio"))
plot(grafo7)
#pesos aos vértices como atributo
V(grafo7)$Peso = c(40,30,30,25)
#ler atributos, temos name e peso. Nome é padrão
vertex_attr(grafo7)
#atributos para arestas
E(grafo7)$TipoAmizade = c("Amigo","Inimigo","Inimigo","Amigo")
#mostra todos
edge_attr(grafo7)
#mostra atributo pelo nome
edge_attr(grafo7)$TipoAmizade
vertex_attr(grafo7)$Peso
#weight é atributo padrão
E(grafo7)$weight = c(1,2,1,3)
grafo7
#Tipo do grafo, agora temos os 4 simbolos preenchidos
V(grafo7)$type ="Humanos"
grafo7
```

## ----------------- Visualização -------------
---
```{r}
#install.packages("igraph")
library(igraph)
```
Recria grafo anterior
```{r}
grafo7 <- graph(edges= c("Fernando", "Pedro", "José", "Antônio", "Fernando", "José","Fernando", "Antônio"))
V(grafo7)$Peso = c(40,30,30,25)
E(grafo7)$TipoAmizade = c("Amigo","Inimigo","Inimigo","Amigo")
E(grafo7)$weight = c(1,2,1,3)
V(grafo7)$type ="Humanos"
```
Várias formas de impressão
```{r}
#tamanho do vértice de acordo com o peso
plot(grafo7, vertex.size=vertex_attr(grafo7)$Peso)
#tamanho da areasta de acordo com o peso
plot(grafo7, vertex.size=vertex_attr(grafo7)$Peso, edge.width=edge_attr(grafo7)$weight)
```

```{r}
#cores aos vértices em um atributo
vertex_attr(grafo7)$Cor = c("Blue", "Red", "Yellow", "Green")
#plot com cores a partir do atributo
plot(grafo7, vertex.size=vertex_attr(grafo7)$Peso, edge.width=edge_attr(grafo7)$weight, vertex.color= vertex_attr(grafo7)$Cor)
```

```{r}
#curvado, titulo e frame
plot(grafo7, vertex.size=vertex_attr(grafo7)$Peso, edge.width=edge_attr(grafo7)$weight, vertex.color= vertex_attr(grafo7)$Cor, edge.curved=0.4, frame=TRUE, main="Grafo")
#vertice retângulo
plot(grafo7, vertex.size=vertex_attr(grafo7)$Peso, edge.width=edge_attr(grafo7)$weight, vertex.color= vertex_attr(grafo7)$Cor, edge.curved=0.4, frame=TRUE, main="Grafo", vertex.shape="square")
```
Grafo interativo
```{r}
#grafo de relacionamentos
grafo8 = read_graph("Grafo.graphml", format = c("graphml"))
tkplot(grafo8)
```

```{r}
#install.packages("igraph")
library(igraph)
```
## ------------- Métricas ------------
```{r}
#carregamos um grafo de relacionamtos 53 vertices e 179 arestas
grafo8 = read_graph("Grafo.graphml", format = c("graphml"))
#53 vertices e 179 arestas
grafo8
plot(grafo8)
#grau de entrada e saída 
degree(grafo8, mode="all")
#entrada
degree(grafo8, mode="in")	
#saída
degree(grafo8, mode="out")

#colocando o grau no tamanho do vértice
grau  =  degree(grafo8, mode="in")	
plot(grafo8, vertex.size=grau)
```
Mais métricas
```{r}
#diametro (maior distância entre diferentes vértices)
diameter(grafo8, directed=T)
diameter(grafo8, directed=F)

#vértices que formam o diametro
get_diameter(grafo8, directed=T)
get_diameter(grafo8, directed=F)
```
Mais métricas
```{r}
#vizinhança, zero incluio o proprio vertice, mode all não considera a direção
neighborhood(grafo8, 0, mode=c("all"))

#densidade do grafo
edge_density(grafo8)

#teste de isomorfismo
grafo9 = grafo8
isomorphic(grafo8,grafo9)
```

---
Formação Cientista de Dados - Prof. Fernando Amaral
Distâncias e Caminhos mais curtos
---

```{r}
#install.packages("igraph")
library(igraph)
```
Cria Grafo
```{r}
dist = graph(edges=c("A","C","A","B","B","E","B","F","C","D","G","H","D","H","E","H","F","G"),directed=TRUE)
plot(dist)
```
Define pesos
```{r}
#pesos nas arestas que vão representar distâncias
E(dist)$weight = c(2,1,2,1,2,1,1,3,1)
plot(dist, edge.label = E(dist)$weight)
tkplot(dist, edge.label = E(dist)$weight, vertex.color="white")
```
Busca a distância

```{r}
#calcula a distância mais curta entre dois vertices (calcula mas não mostra caminho)
distances(dist,V(dist)$name=="A",V(dist)$name=="H")
#verifica no grafo
plot(dist, edge.label = E(dist)$weight)
#busca o caminho mais curto
#output lista de vertices ou arestas, both retorna os dois
caminho = shortest_paths(dist,V(dist)$name=="A",V(dist)$name=="H", output=c("both"))
caminho$vpath
#conferindo
plot(dist, edge.label = E(dist)$weight)
```
Criar grafo destacando caminho mais curto
```{r}
#percorre os vértices
for(i in 1:length(V(dist)))
{ #se estiver na lista do caminho mais curto pinta de verde, se não cinza
V(dist)$color[i] <- ifelse(i  %in% as.vector(unlist(caminho$vpath))
 ,"green","gray")
}

for(i in 1:length(E(dist)))
{  #se estiver na lista do caminho mais curto pinta de verde, se não cinza
E(dist)$color[i] <- ifelse(i  %in% as.vector(unlist(caminho$epath))
 , "green","gray")
}

plot(dist, edge.label = E(dist)$weight)
```


---
Formação Cientista de Dados - Prof. Fernando Amaral
Comunidades e Cliques
---

```{r}
#install.packages("igraph")
library(igraph)
grafo8 = read_graph("Grafo.graphml", format = c("graphml"))
grafo8 = as.undirected(grafo8)
```
Comunidades

```{r}
#detecta comunidades
comun = cluster_edge_betweenness(grafo8)
#visualiza
comun
#cada vértice para qual comunidade pertecen
comun$membership
#impressão usando cor para comunidade
plot(grafo8, vertex.color = comun$membership)
```
Recriamos o grafo
```{r}
dist = graph(edges=c("A","C","A","B","B","E","B","F","C","D","G","H","D","H","E","H","F","G"),directed=TRUE)
```

```{r}
comun = cluster_edge_betweenness(dist)
comun
comun$membership

plot(dist, vertex.color = comun$membership, edge.color="gray")
```
Detecção de Cliques
```{r}
#min é número minimo de membros
cli = cliques(as.undirected(grafo8), min=4)
length(cli)
cli
```


---
Formação Cientista de Dados - Prof. Fernando Amaral
Grafos Clássicos
---

```{r}
#install.packages("igraph")
#install.packages("igraphdata")
library(igraph)
library(igraphdata)
```
12 grafos clássicos
Pontes de Koenigsberg
```{r}
data(Koenigsberg)
Koenigsberg
plot(Koenigsberg)
#graus impares, não é um grafo euleriano
degree(Koenigsberg, mode="all")
```
Rede social básica
```{r}
data(kite)
degree(kite, mode="all")
plot(kite)
```
Amizades em uma faculdade (grafo8)
```{r}
data(UKfaculty)
UKfaculty
plot(UKfaculty)
comun=cluster_edge_betweenness(UKfaculty, directed = F)
plot(comun,UKfaculty)

```

---
Formação Cientista de Dados - Prof. Fernando Amaral
Mineração de Texto
---
```{r}
#install.packages("tm")
#install.packages("textreadr")
#install.packages("wordcloud")
#install.packages("RColorBrewer")
library(tm)
library(textreadr)
library(wordcloud)
library(RColorBrewer)
```
Criamos corpus
```{r}
#fontes disponíveis
getSources()
#formatos
getReaders()
#criar corpus   PCorpus(): fisico, VCorpus: volátil em memória
#pegamos dados da wikipedia
x = read_html("https://en.wikipedia.org/wiki/Artificial_intelligence" )
#geramos um corpus
corpus = VCorpus(VectorSource(x),readerControl = list(reader=readPlain,language = "eng"))
```
Explorando Corpus
```{r}
#resumo do corpus
inspect(corpus) 
#corpus de 1 a 100
inspect(corpus[1:100])  
#metadados do corpus 1
meta(corpus[[1]])  
#visualizar 1 corpus
inspect(corpus[[2]])  
#texto separado por linhas
as.character(corpus[[2]]) 
#só uma linha
as.character(corpus[[200]])[1]
```
Tratamentos diversos
```{r}
#tm_map para executar transformações
stopwords("portuguese")
#remove
corpus = tm_map(corpus, removeWords, stopwords("english"))
#excesso de espaços em branco
corpus = tm_map(corpus , stripWhitespace)
#pontuação
corpus  = tm_map(corpus , removePunctuation)
#numeros
corpus  = tm_map(corpus , removeNumbers)
```
Primeiro Wordcloud
```{r}
wordcloud(corpus,max.words=50,random.order=T,colors=rainbow(8),rot.per=0.5,use.r.layout=T)
```
Matriz de termos frequêntes

```{r}
#matriz de palavras frequentes
#TermDocumentMatrix  termos na linha
#DocumentTermMatrix  documentos na linha
freq = TermDocumentMatrix(corpus)
freq
#tranformao em matrix do R
matriz = as.matrix(freq)
#ordeno de acordo com frequencia
matriz = sort(rowSums(matriz),decreasing=TRUE)
#data frame
matriz = data.frame(word=names(matriz), freq=matriz)
head(matriz, n=100)
#encontra termos mais frequentes
findFreqTerms(freq,500,Inf)
#remove infrequentes
removeSparseTerms(freq, 0.4)
```
Nova Nuvem
```{r}
wordcloud(matriz$word,matriz$freq,max.words=50,random.order=T,colors=rainbow(8),rot.per=0.5,use.r.layout=T)
```

## ---------------- PostgreSQL --------------
Pacote
```{r}
#install.packages("RPostgreSQL")
library("RPostgreSQL")
```
Conexao com banco de dados
```{r}
conexao = dbConnect("PostgreSQL", dbname="AulaSQL", host="localhost", port=5432,
                    user="postgres", password=123456)
```
Consulta SQL
```{r}
#Executar com ctrl + shift + enter
sql = " SELECT QUANTIDADE, VALORTOTAL, PRODUTO, TOTAL FROM ITENSVENDA  IV
      INNER JOIN VENDAS V ON (IV.IDVENDA = V.IDVENDA) 
      INNER JOIN PRODUTOS P ON (IV.IDPRODUTO = P.IDPRODUTO)"
vendas = dbGetQuery(conexao, sql)
```
Dados retornados
```{r}
class(vendas)
dim(vendas)
head(vendas)
```
Encerra a conexão
```{r}
dbDisconnect(conexao)
```

---
Formação Cientista de Dados
MongoDB
---

```{r}
#install.packages("mongolite") 
library(mongolite)
```
Conexão
```{r}
conexao = mongo(collection = "posts", db = "dbmidias", url = "mongodb://localhost")
```
Dados
```{r}
dados = conexao$find()
class(dados)
dados
```
Busca
```{r}
dados = conexao$find('{"nome":"José"}')
dados
```
Fecha a conexão
```{r}
#fecha conexão
rm(conexao)
gc()
```