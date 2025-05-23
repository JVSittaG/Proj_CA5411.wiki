Alunos: 

João Vitor Sitta Giopatto RA: 22.123.054-3

Willian Verenka Oliveira Silva RA: 22.124.081-5

Após baixar o dataset, abrimos o arquivo e transformamos manualmente todas as colunas em texto para evitar qualquer perda de dados.

Importamos as bibliotecas, abrimos o arquivo e realizamos os tratamentos necessários, convertendo as colunas para o formato numérico nas variáveis que vamos utilizar.

```r
library(ggplot2)
library(hrbrthemes)
dados <- read.csv("C:\\Users\\sitta\\Downloads\\registro01.csv", header = TRUE)

dados$x7 <- as.numeric(dados$x7)
dados$x1 <- as.numeric(dados$x1)
```

# Média, variância, desvio padrão e mediana para x e y.

```r
#A)
#Média
media_x1 <- mean(dados$x1)
media_x7 <- mean(dados$x7)

#Variância
var_x1 <- var(dados$x1)
var_x7 <- var(dados$x7)

# Desvio Padrão
dp_x1 <- sd(dados$x1)
dp_x7 <- sd(dados$x7)

#Mediana
mediana_x1 <- median(dados$x1)
mediana_x7 <- median(dados$x7)

#Printando as Variaveis
cat("Resultados para X1:\n")
cat("Média:", media_x1, "\n")
cat("Variância:", var_x1, "\n")
cat("Desvio Padrão:", dp_x1, "\n")
cat("Mediana:", mediana_x1, "\n\n")

cat("Resultados para X7:\n")
cat("Média:", media_x7, "\n")
cat("Variância:", var_x7, "\n")
cat("Desvio Padrão:", dp_x7, "\n")
cat("Mediana:", mediana_x7, "\n")
```

**Para X1:**
*   Média: -0.206674
*   Variância: 1.032471
*   Desvio Padrão: 1.016106
*   Mediana: -0.1929705

**Para X7:**
*   Média: -0.587026
*   Variância: 1.003967
*   Desvio Padrão: 1.001981
*   Mediana: -0.5842048

É importante observar que:
* A média e a mediana, tanto de X1 quanto de X7, apresentam resultados muito parecidos, o que indica uma distribuição simétrica, ou muito semelhante, e a presença de poucos outliers.

* Os resultados do desvio padrão e da variância indicam que os dados não são muito dispersos.

* Analisando as médias, a resolução do Exercício B mostrará como os valores realmente estão centrados perto de zero, por meio da visualização dos histogramas.

* Analisando as medianas, a resolução do Exercício C comprovará esses valores com a visualização dos boxplots.


# O histograma de x e y.

```r
#B)
#Histograma de x1

print(ggplot(dados, aes(x = x1)) +
 #Cria o grafico
 geom_histogram(binwidth = 0.25, fill = "lightblue", color = "#e9ecef" ,alpha = 0.95) +
 #Define as legendas do eixo X e Y
 labs(title = "Histograma de x1", x = "x1", y = "Frequência") +
 #Define os limites do eixo X
 scale_x_continuous(breaks = seq(floor(min(dados$x1)), ceiling(max(dados$x1)), by = 0.5)) +


 theme_ipsum()
)
```
<div align="center">
<img src=https://github.com/user-attachments/assets/f9917543-7df4-4016-b3ee-44524ffa5139/>
</div>

```r
#Histograma de x7
print(ggplot(dados, aes(x = x7)) +
 #Cria o grafico
 geom_histogram(binwidth = 0.25, fill = "lightgreen", color = "#e9ecef" ,alpha = 0.95) +
 #Define as legendas do eixo X e Y
 labs(title = "Histograma de x7", x = "x7", y = "Frequência") +
 #Define os limites do eixo X
 scale_x_continuous(breaks = seq(floor(min(dados$x7)), ceiling(max(dados$x7)), by = 0.5)) +
 
 theme_ipsum()
)
```

<div align="center">
<img src=https://github.com/user-attachments/assets/6c129677-a4db-4a29-af22-5f887d4c9fe6/>
</div>

Sobre os histogramas, confirma-se nossa observação de que:
* Os dados realmente estão centrados perto de zero;

* Há poucos outliers, e suas influências não são significativas.


# O boxplot de x e y.

```r
#C)
#Boxplot de x1
print(ggplot(dados, aes(x = "", y = x1)) +
  geom_boxplot(fill = "lightblue", color = "black", width = 0.2, outlier.shape = 16, outlier.size = 2) +
  coord_flip() +
  labs(title = "Boxplot de x1", x = NULL, y = "x1") +
  theme_ipsum()
  )
```

<div align="center">
<img src=https://github.com/user-attachments/assets/2f18ab23-2496-4bad-ada6-13d7169b75a9/>
</div>

```r
#Boxplot de x7
print(ggplot(dados, aes(x = "", y = x7)) +
  geom_boxplot(fill = "lightgreen", color = "black", width = 0.2, outlier.shape = 16, outlier.size = 2) +
  coord_flip() +
  labs(title = "Boxplot de x7", x = NULL, y = "x7") +
  theme_ipsum() 
  )
```

<div align="center">
<img src= https://github.com/user-attachments/assets/0fa32fc3-6629-4f02-893f-a4c95e2e69c5/>
</div>

Sobre os boxplots, confirma-se nossa observação de que:
* As médias também estão centradas perto de zero;

* Não há muita dispersão entre o primeiro e o terceiro quartil.

# O coeficiente de correlação de x e y.

```r
#D)
#Correlacao de Pearson
correlacao <- cor(dados$x1, dados$x7)
cat("Coeficiente de correlação de Pearson entre x1 e x7:", correlacao, "\n")
```


*   Coeficiente de correlação de Pearson entre x1 e x7: 0.9355275

Quanto ao coeficiente de correlação, observamos um valor maior que 0,9, o que indica uma forte correlação, ou seja, as variações em X1 e X7 "andam juntas".


# Fazer o teste de normalidade para  y e x.

```r

#E)
#Teste de Shapiro-Wilk para x1
resultado_x1 <- shapiro.test(dados$x1)

#Teste de Shapiro-Wilk para x7
resultado_x2 <- shapiro.test(dados$x7)

#Teste de Kolmogorov-Smirnov para x1
ks_x1 <- ks.test(dados$x1, "pnorm", mean(dados$x1), sd(dados$x1))

#Teste de Kolmogorov-Smirnov para x7
ks_x2 <- ks.test(dados$x7, "pnorm", mean(dados$x7), sd(dados$x7))


cat("Resultados dos testes de Shapiro-Wilk :\n")
cat("p-valor de x1:", resultado_x1$p.value, "\n")
cat("p-valor de x7:", resultado_x2$p.value, "\n")

cat("Resultados dos testes de Kolmogorov Smirnov :\n")
cat("p-valor de x1:", ks_x1$p.value, "\n")
cat("p-valor de x7:", ks_x2$p.value, "\n")
```

**Resultados dos testes de Shapiro-Wilk:**
*   p-valor de x1: 0.07184346
*   p-valor de x7: 0.03034698

**Resultados dos testes de Kolmogorov-Smirnov:**
*   p-valor de x1: 0.4010481
*   p-valor de x7: 0.7789939

No teste de normalidade, embora o dataset seja pequeno (onde teoricamente o teste de Shapiro-Wilk seria mais indicado), os p-valores de X1 e X7 apresentam discrepâncias significativas em relação ao teste de Kolmogorov-Smirnov. Enquanto os resultados do Shapiro-Wilk indicam que X1 e X7 não parecem seguir uma distribuição normal, os resultados do Kolmogorov-Smirnov sugerem que há evidências de que os dados seguem uma distribuição normal.


# Fazer o gráfico de densidade junto com o histograma para as variáveis x e y.
```r
#F)
#Histograma e densidade para x1
print(ggplot(dados, aes(x = x1)) +
  geom_histogram(aes(y = ..density..), binwidth = 0.5, fill = "lightblue", color = "black", alpha = 0.95) +
  geom_density(color = "red", size = 1.2) +
  labs(title = "Histograma e Densidade de x1", x = "x1", y = "Densidade") +
  theme_ipsum())
```

<div align="center">
<img src= https://github.com/user-attachments/assets/66798735-3d25-4962-bb7e-23bacc2fe52c/>
</div>

```r
#Histograma e densidade para x7
print(ggplot(dados, aes(x = x7)) +
  geom_histogram(aes(y = ..density..), binwidth = 0.5, fill = "lightgreen", color = "black", alpha = 0.95) +
  geom_density(color = "blue", size = 1.2) +
  labs(title = "Histograma e Densidade de x7", x = "x7", y = "Densidade") +
  theme_ipsum())
```

<div align="center">
<img src= https://github.com/user-attachments/assets/16e68ee0-cf4b-4a6a-ba85-2c714481f495/>
</div>