# Sección Energía - Arrau / Cortot

## Qué se calcula

Esta sección calcula energía RMS entre pulsos:

rms_energy = sqrt(mean(segmento_audio ** 2))

Cada valor corresponde al intervalo:

pulso n -> pulso n+1

Por ejemplo:

E1/P45 significa que el máximo energético número 1 ocurre desde el pulso 45 al pulso 46.

## Qué gráficos se generan

1. Energía individual:
   - versión compacta
   - versión extendida

2. Energía superpuesta:
   - Arrau y Cortot en el mismo gráfico
   - versión compacta
   - versión extendida

3. Energía apilada:
   - Arrau arriba
   - Cortot abajo
   - versión compacta
   - versión extendida

4. Distribuciones:
   - histograma comparativo
   - boxplot comparativo explicado

## Lectura del boxplot

El boxplot se interpreta así:

- Caja: rango intercuartílico Q1–Q3, es decir, el 50% central de los datos.
- Línea dentro de la caja: mediana.
- Triángulo: media.
- Bigotes: valores extremos no anómalos.
- Puntos etiquetados: valores anómalos según regla 1.5 × IQR.
- Las etiquetas indican el pulso inicial del intervalo y el valor RMS.

Ejemplo:

P80 / 0.123456 significa que el valor anómalo ocurre entre el pulso 80 y el pulso 81.

## Advertencia interpretativa

La energía RMS depende de la grabación, transferencia, ruido, volumen y masterización.
Por eso no debe usarse como prueba absoluta de que un intérprete toca más fuerte.

Uso recomendado:

- comparar la forma energética interna;
- localizar zonas de mayor energía;
- relacionar energía con fraseo, densidad, ataque y gesto musical;
- usar las comparaciones entre intérpretes con cautela.

## Carpetas principales

- 04_energia_individual
- 05_energia_superpuesta
- 06_energia_apilada
- 07_distribuciones_energia
- 08_outliers_boxplot_energia
- 03_top_energia