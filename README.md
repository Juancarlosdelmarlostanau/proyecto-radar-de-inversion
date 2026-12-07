# Radar de inversión residencial en alquiler · Madrid

Análisis del mercado de alquiler residencial de Madrid a escala de **sección censal** (2015–2022, con serie de precios hasta 2024), con **Python** (limpieza y gráficas) y **SQL / MySQL** (métricas).

*Proyecto individual del bootcamp de Data Analytics de Ironhack.*

---

## 1. Pregunta de negocio

Un inversor o una consultora inmobiliaria necesita saber: **¿dónde sube el alquiler y dónde se vuelve difícil de pagar?** A esta presión sobre los hogares se le llama *tensión*.

## 2. Hipótesis general

El alquiler crece más rápido que la renta de los hogares, pero la presión sobre las familias se concentra en zonas concretas y no en toda la ciudad. Por eso el análisis se hace por sección censal y no solo por distrito.

## 3. Preguntas del análisis y métricas

| # | Pregunta | Métrica |
|---|---|---|
| 1 | ¿Cuánto y dónde ha crecido el alquiler? | Crecimiento anual compuesto (CAGR) 2015–2019, 2019–2022 y 2015–2022 |
| 2 | ¿Es homogéneo el mercado dentro de cada distrito? | Dispersión (P75 − P25) / mediana por sección; mínimo, máximo y rango por distrito |
| 3 | ¿Cuánto pesa el alquiler en el bolsillo? | Esfuerzo de alquiler = alquiler anual / renta neta del hogar (2022) |
| 4 | ¿Crece el alquiler más rápido que la renta? | Brecha de crecimiento = CAGR alquiler − CAGR renta (2015–2022) |
| 5 | ¿Qué perfil de demanda se asocia a precios altos? | Cruce de demografía (hogares unipersonales, edad, tamaño del hogar, mayores de 65) con el alquiler de 2022 |
| 6 | ¿Cómo ha evolucionado cada distrito? | Serie anual del alquiler ponderado por distrito, 2015–2024 |

## 4. Resultados principales

1. **El alquiler mediano creció un 3,7 % anual** entre 2015 y 2022: 4,4 % en 2015–2019 y 2,7 % en 2019–2022. El precio de partida no predijo el crecimiento total (r = −0,08).
2. **El alquiler creció 0,94 puntos al año por encima de la renta** (3,75 % frente a 2,81 %). La brecha es positiva en el 80 % de las secciones. Mayor brecha: Retiro (+1,41) y Salamanca (+1,35); Centro es el único distrito con brecha negativa.
3. **Esfuerzo mediano de alquiler del 24 %** en 2022. El 38 % de las secciones supera el 25 % y solo el 3 % supera el 30 %. Usera, Centro y Puente de Vallecas pasan del 25 %.
4. En **13 de 21 distritos** el rango interno de precios es mayor que la distancia entre el distrito más caro y el más barato: conviene analizar por sección.
5. A más hogares unipersonales, alquiler más caro (**r = 0,62**). Con más del 45 % de hogares unipersonales, el alquiler es un 51 % más caro que con menos del 25 %. Es correlación, no causalidad.
6. **Todos los distritos suben:** de 7,4–12,9 €/m² en 2015 a 10,4–18,6 €/m² en 2024. Salamanca es el que más crece (**4,5 % anual**) y Barajas, Villa de Vallecas y Hortaleza los que menos (**3,4–3,5 %**).

## 5. Datos

**Clave de unión:** código de sección de 10 dígitos (`28079` + distrito de 2 dígitos + sección de 3 dígitos) y código de distrito de 7 dígitos. Se guardan siempre como **texto** para no perder los ceros iniciales.

### SERPAVI · Ministerio de Vivienda
*Sistema Estatal de Referencia del Precio del Alquiler de Vivienda*
- Alquiler mediano y cuartiles (€/m² y por inmueble) y número de alquileres por sección, 2015–2024.
- Archivo: *BD Sistema Estatal Índices de Alquiler de Vivienda* (xlsx, 67,8 MB), en `data/raw/`.
- Fuente: <https://www.mivau.gob.es/vivienda/alquila-bien-es-tu-derecho/serpavi>
- Usado en las métricas 1 a 6.

### INE · Atlas de Distribución de la Renta
- Renta neta media del hogar y por persona, por sección y distrito, 2015–2022.
- Usado en las métricas 3 y 4.
- Descargado de la API del INE:
  - Renta por distrito y año: `https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/31097?tip=A&tv=846:`
  - Renta por sección censal (un año por consulta, de 2015 a 2022):
    `https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/31097?tip=A&tv=847:&date=AAAA0101:AAAA0101`

### INE · Indicadores demográficos
- Edad media, tamaño del hogar, % de hogares unipersonales, % de mayores de 65 y población.
- Usado en la métrica 5.
- Archivo: `demografia.csv` (37 MB), en `data/raw/`.

### Cómo leer los nombres de las columnas
- `CPRO`, `LITPRO`: código y nombre de provincia.
- `CUMUN`, `LITMUN`: código y nombre de municipio (Madrid es `28079`).
- `CUSEC`: código de la sección censal (10 dígitos: 5 del municipio + 2 del distrito + 3 de la sección).
- El resto: un indicador seguido del año. Por ejemplo, `ALQM2_LV_M_VC_24` es el alquiler en €/m² al mes (`ALQM2`), mediana (`M`; `25` y `75` son los percentiles), vivienda colectiva (`VC`; `VU` es unifamiliar), año 2024 (`_24`).

## 6. Metodología

1. **Limpieza (Python / pandas):** unificación de códigos, tipos y nombres de columnas. En la tabla demográfica se conservan solo las filas a nivel de sección, porque el archivo original mezclaba municipio, distrito y sección.
2. **Carga en MySQL:** base de datos `radar_madrid_alquileres` con claves primarias (`cod_sec`, `año`) y claves foráneas hacia `secciones` y `distritos`. Carga con pandas `to_sql` (SQLAlchemy y PyMySQL) en modo `append`.
3. **Métricas en SQL:** seis consultas en `metricas.sql`, exportadas a texto.

## 7. Decisiones y criterios

- **Unidad base, la sección censal** (unas 2.400). El distrito (21) se usa para resumir: con solo 21 distritos se perdía la variación interna.
- **Estadísticos robustos:** las comparaciones de crecimiento usan **medianas**; las medias por distrito se usan en las métricas 3, 4 y 5.
- **Valores nulos sin imputar:** entre el 1,4 % y el 2,2 % según la tabla. Se dejan como nulos y las métricas excluyen esas filas, por lo que el número de secciones varía: 2.357 (métrica 1), 2.420 (métrica 2), 2.396 (métricas 3 y 5) y 2.299 (métrica 4).
- **Años de la tabla de renta recuperados:** 876 registros sin año se asignaron por posición (`2015 + índice // 4986`), porque el archivo está ordenado por año.

## 8. Limitaciones

- **Tasas nominales**, sin deflactar con el IPC (no se descuenta el efecto de la inflación).
- **Sin precios de compraventa**, por lo que no se calcula la rentabilidad bruta.
- **SERPAVI cubre solo vivienda colectiva** (no unifamiliar) y usa el seccionado censal de 2021 para todos los años.
- **La renta es la de todos los hogares**, no solo la de los inquilinos. Como los inquilinos suelen ganar menos, el esfuerzo real probablemente es algo mayor.
- Las métricas de demanda son **correlaciones**, no causas: el centro concentra a la vez más hogares unipersonales y precios más altos.
- Los rangos mínimo y máximo por distrito dependen de una sola sección y son sensibles a valores atípicos.
- Se descartó filtrar por población de 18 a 64 años por cobertura insuficiente (solo 63 secciones con dato).

## 9. Próximos pasos

- Añadir precios de compraventa para calcular la rentabilidad bruta por sección.
- Deflactar con el IPC.
- Obtener datos completos hasta 2025 para estimar la tendencia hasta 2027.
- Extender el método a otras ciudades.

## 10. Cómo reproducirlo

1. Descargar los datos originales de SERPAVI y del INE en `data/raw/`.
2. Ejecutar los notebooks de limpieza para generar `data/clean/`.
3. Crear la base de datos `radar_madrid_alquileres` en MySQL y ejecutar el script de creación de tablas.
4. Ejecutar `carga_sql.ipynb` (requiere `pandas`, `sqlalchemy` y `pymysql`).
5. Ejecutar `sql/metricas.sql` en MySQL Workbench.

## 11. Autor

**Juan Carlos Del Mar Lostanau** · Data Analyst · Graduado en Arquitectura, con formación de máster en Planeamiento Urbano y Territorial (UPM) · Bootcamp de Data Analytics, Ironhack

[LinkedIn](https://www.linkedin.com/in/juan-carlos-del-mar-lostanau/) · [GitHub](https://github.com/Juancarlosdelmarlostanau)
