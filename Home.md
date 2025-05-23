Welcome to the Proj_CA5411 wiki!


Abrindo o Arquivo e realizando os tratamentos necessários:
```r
dados <- read.csv("C:\\Users\\sitta\\Downloads\\registro01.csv", header = TRUE)

dados$x7 <- as.numeric(dados$x7)
dados$x1 <- as.numeric(dados$x1)
```

Exercício A:

```r
#A)
# Média
mean_x1 <- mean(dados$x1)
mean_x7 <- mean(dados$x7)

# Variância
var_x1 <- var(dados$x1)
var_x7 <- var(dados$x7)

# Desvio Padrão
sd_x1 <- sd(dados$x1)
sd_x7 <- sd(dados$x7)

# Mediana
median_x1 <- median(dados$x1)
median_x7 <- median(dados$x7)

# Exibindo os resultados
cat("Estatísticas para X1:\n")
cat("Média:", mean_x1, "\n")
cat("Variância:", var_x1, "\n")
cat("Desvio Padrão:", sd_x1, "\n")
cat("Mediana:", median_x1, "\n\n")

cat("Estatísticas para X7:\n")
cat("Média:", mean_x7, "\n")
cat("Variância:", var_x7, "\n")
cat("Desvio Padrão:", sd_x7, "\n")
cat("Mediana:", median_x7, "\n")
```


Exercicio B:

```r
#B)
# Histograma de x1
hist(dados$x1, main = "Histograma de x1", xlab = "x1", col = "lightblue", border = "black")

# Histograma de x7
hist(dados$x7, main = "Histograma de x7", xlab = "x7", col = "lightgreen", border = "black")
```