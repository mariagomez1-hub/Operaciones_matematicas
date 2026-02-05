# Invertir_numeros_de_cuatro_cifras
Programa en python para invertir numero entero de cuatro digitos

## Análisis

### Variables de entrada 
- n: número de 4 cifras

### Procesamiento
- r4: el ultimo digito
- r3: el tecer digito
- r2: el segundo digito
- r1: el primer digito
- ni: el numero invertido

r4 = n%10

r3 = (n//10)%10

r2 = (n//100)%10

r1 = (n//1000)%10

ni = r1 * + r2 * 10 + r3 * 100 + r4 * 1000

## Diseño

![diagrama de flujo](diagrama.png)

## Construcción
- codigo implementado en el archivo invertir_numeros_de_cuatro_cifras.py