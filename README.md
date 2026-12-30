# Perú 2005-2024: crecer, resistir y volver a empezar

Análisis exploratorio de datos sobre la evolución de Perú entre 2005 y 2024
en cuatro dimensiones: economía, educación, empleo y población.

## Pregunta de investigación

¿Cómo cambió Perú en los últimos 20 años? ¿El crecimiento económico se
acompañó de mejoras en educación, empleo y esperanza de vida?

Preguntas específicas:

1. ¿Cómo evolucionaron el PIB total, el PIB per cápita y la tasa de crecimiento del PIB?
2. ¿Mejoró el acceso a la educación y qué relación guarda con el PIB per cápita?
3. ¿Cómo cambió la participación laboral y la brecha entre hombres y mujeres, además qué vínculo tiene con el desempleo?
4. ¿Cómo se transformó la estructura de la población por edad y la esperanza de vida?

## Datos

- **Fuente**: UNESCO / Banco Mundial - World Development Indicators.
- **Licencia**: Creative Commons Attribution-ShareAlike 4.0 International ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es)).
- **Fecha de actualización**: 20 de agosto de 2026.
- **País analizado:** Perú
- **Periodo:** 2005-2024 (20 años)
- **Variables principales:** PIB total, PIB per cápita, tasa de crecimiento
  del PIB, tasa de desempleo, matriculación en primaria y secundaria,
  alfabetización juvenil y de adultos, población activa por sexo,
  población por grupos de edad y esperanza de vida

## Metodología

1. **Carga y limpieza de datos** con Python y pandas.
2. **Consultas SQL** sobre la base de datos para validar la información:
   - Comprobación de que están los 20 años del periodo 2005-2024.
   - Conteo de valores nulos por variable para Perú.
3. **Análisis exploratorio y visualización** con matplotlib y seaborn.

## Resultados

### 1. Economía

El PIB per cápita pasó de unos 2.600 USD en 2005 a cerca de 8.700 USD
en 2024. Sin embargo, el crecimiento no fue estable: entre 2005 y 2013
fue alto (6%-9% anual), se desaceleró entre 2014 y 2019 (2%-4%) y en
2020 cayó aproximadamente un 11% por la pandemia. El rebote de 2021
(cerca del 13%) fue una recuperación de lo perdido, no un nuevo auge.

### 2. Educación

La matriculación en secundaria aumentó de alrededor del 83% al 108%,
siendo el avance más constante del periodo. La alfabetización juvenil
se mantuvo alta y estable, entre el 97% y el 99%. Se observa una
relación positiva entre matriculación en secundaria y PIB per cápita,
aunque esto no demuestra causalidad.

### 3. Empleo y brecha de género

La participación laboral femenina aumentó hasta 2010 (del 64% al 72%),
pero la brecha con los hombres se mantuvo en torno a 15 puntos
porcentuales durante todo el periodo. En 2020 la participación total
cayó al 69% y el desempleo alcanzó su máximo (7,2%). En 2024 la
participación todavía no recupera el nivel previo a la pandemia.

### 4. Población y esperanza de vida

La población peruana está envejeciendo: los menores de 15 años bajaron
del 32% al 24% y los mayores de 65 subieron del 6% al 10%. La esperanza
de vida aumentó de 72 a más de 76 años entre 2005 y 2019, cayó a 71,6
en 2021 por la pandemia y se recuperó hasta 77,9 años en 2024, el
valor más alto del periodo.

## Conclusión

Perú creció, se educó y vivió más en estos veinte años, pero la
pandemia demostró que ese avance era frágil y que su deuda pendiente
sigue siendo la igualdad laboral de las mujeres. Además, su población
envejece, por lo que la ventaja de tener mucha población en edad de
trabajar no durará siempre.

## Limitaciones

- El PIB está expresado en dólares corrientes, por lo que su aumento
  incluye inflación y variaciones del tipo de cambio, no solo
  crecimiento real.
- La tasa bruta de matriculación puede superar el 100% porque incluye
  alumnado con edad superior a la oficial.
- La alfabetización de adultos solo tiene datos en 10 de los 20 años.
- Las relaciones observadas entre variables son correlaciones, no
  demuestran causalidad.
- `notebook.ipynb` — análisis completo con consultas SQL y gráficos
- `data/` — dataset utilizado
- `README.md` — este archivo
