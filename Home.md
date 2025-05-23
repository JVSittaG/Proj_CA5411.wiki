Welcome to the Proj_CA5411 wiki!


Importando bibliotecas, abrindo o Arquivo e realizando os tratamentos necessários:
```r
library(ggplot2)
library(hrbrthemes)
dados <- read.csv("C:\\Users\\sitta\\Downloads\\registro01.csv", header = TRUE)

dados$x7 <- as.numeric(dados$x7)
dados$x1 <- as.numeric(dados$x1)
```

Exercício A:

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


Exercicio B:

```r
#B)
#Histograma de x1

print(ggplot(dados, aes(x = x1)) +
 #Cria o grafico
 geom_histogram(binwidth = 0.25, fill = "lightblue", color = "#e9ecef" ,alpha = 0.95) +
 #Define as legendas do eixo X e Y
 labs(title = "Histograma de x7", x = "x7", y = "Frequência") +
 #Define os limites do eixo X
 scale_x_continuous(breaks = seq(floor(min(dados$x1)), ceiling(max(dados$x1)), by = 0.5)) +

 theme_ipsum()
)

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

Exercicio C:

```r
#C)
#Boxplot de x1
print(ggplot(dados, aes(x = "", y = x1)) +
  geom_boxplot(fill = "lightblue", color = "black", width = 0.2, outlier.shape = 16, outlier.size = 2) +
  coord_flip() +
  labs(title = "Boxplot de x1", x = NULL, y = "x1") +
  theme_ipsum()
  )

#Boxplot de x7
print(ggplot(dados, aes(x = "", y = x7)) +
  geom_boxplot(fill = "lightgreen", color = "black", width = 0.2, outlier.shape = 16, outlier.size = 2) +
  coord_flip() +
  labs(title = "Boxplot de x7", x = NULL, y = "x7") +
  theme_ipsum() 
  )
```

Exercicio D:
```r
#D)
#Correlacao de Pearson
correlacao <- cor(dados$x1, dados$x7)
cat("Coeficiente de correlação de Pearson entre x1 e x7:", correlacao, "\n")
```

Exercicio E:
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
cat("p-valor de x2:", resultado_x2$p.value, "\n")

cat("Resultados dos testes de Kolmogorov Smirnov :\n")
cat("p-valor de x1:", ks_x1$p.value, "\n")
cat("p-valor de x2:", ks_x2$p.value, "\n")
```

Exercicio F:
```r
#F)
# Histograma e densidade para x1
print(ggplot(dados, aes(x = x1)) +
  geom_histogram(aes(y = ..density..), binwidth = 0.5, fill = "lightblue", color = "black", alpha = 0.95) +
  geom_density(color = "red", size = 1.2) +
  labs(title = "Histograma e Densidade de x1", x = "x1", y = "Densidade") +
  theme_minimal())

# Histograma e densidade para x7
print(ggplot(dados, aes(x = x7)) +
  geom_histogram(aes(y = ..density..), binwidth = 0.5, fill = "lightgreen", color = "black", alpha = 0.95) +
  geom_density(color = "blue", size = 1.2) +
  labs(title = "Histograma e Densidade de x7", x = "x7", y = "Densidade") +
  theme_minimal())
```
