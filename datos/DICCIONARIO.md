# Diccionario de datos

Archivo que lee SIMPLE: `datos/Municipio con ICEE.csv`.

El simulador también lee `datos/geo/municipios_mgn2025.geojson` para dibujar el mapa y calcular el área. Ese archivo se describe al final.

## Archivo

| Dato | Valor |
| --- | --- |
| Codificación | UTF-8 |
| Separador | punto y coma (`;`) |
| Decimal | coma |
| Filas | 1.122 |
| Municipios | 1.103, con `ANM` igual a 0 |
| Áreas no municipalizadas | 19, con `ANM` igual a 1 |
| Llave | `DIVIPOLA MUNICIPIO`, código de cinco dígitos. Conserva el cero a la izquierda |

SIMPLE descarta las filas con `ANM` igual a 1. Una celda vacía es un dato faltante. El cálculo TOPSIS solo puntúa las filas que tienen ICEE, la serie de viviendas sin servicio elegida, NBI, IPM, MDM y valor agregado per cápita.

Algunas columnas del archivo no las usa SIMPLE. Fueron otras variables que hicieron parte del proceso de desarrollo de la metodología de priorización. Siguen en la base de datos porque un usuario futuro puede necesitarlas. Son `HOGARES SIN SERVICIO`, `PDET`, `POBLACION`, `valor agregado`, `Actividades secundarias`, `Actividades terciarias` y `area_km2`.

## Columnas

| Columna | Contenido | Unidad o valores | Año | Fuente | Uso en SIMPLE |
| --- | --- | --- | --- | --- | --- |
| `NOMBRE DEPARTAMENTO` | Nombre del departamento | Texto | — | DANE, DIVIPOLA | Filtro, tabla y mapa |
| `NOMBRE MUNICIPIO` | Nombre del municipio o del área no municipalizada | Texto | — | DANE, DIVIPOLA | Filtro, tabla y mapa |
| `DIVIPOLA MUNICIPIO` | Código del municipio | Código de 5 dígitos | — | DANE, DIVIPOLA | Llave de la fila, del mapa y de la descarga |
| `HOGARES SIN SERVICIO` | Conteo de hogares sin servicio de energía eléctrica | Hogares | 2024 | Relacionado con el anexo ICEE de la UPME. No es igual a `VSS Total`: la diferencia máxima es una fracción de vivienda | No la lee |
| `NBI` | Necesidades básicas insatisfechas. Porcentaje de personas en hogares con carencias de vivienda, servicios, hacinamiento, inasistencia escolar o alta dependencia económica | Porcentaje | 2018 | DANE, Censo Nacional de Población y Vivienda. [CNPV-2018-NBI.xlsx](https://www.dane.gov.co/files/censo2018/informacion-tecnica/CNPV-2018-NBI.xlsx) | Filtro, TOPSIS y mapa. Un valor más alto aumenta la prioridad |
| `ICEE` | Índice de cobertura de energía eléctrica. Porcentaje de viviendas con servicio | Porcentaje | 2024 | UPME, anexo de cálculo del ICEE, corte de diciembre de 2024. [Anexo_ICEE_2024_dpto_mpio.xlsx](https://docs.upme.gov.co/SIMEC/Energia%20Electrica/Documents/Informes_cobertura/Anexo_ICEE_2024_dpto_mpio.xlsx) | Filtro, TOPSIS y mapa. Una cobertura más baja aumenta la prioridad |
| `CATEGORIA` | Categoría municipal | `1`, `2`, `3`, `4`, `5`, `6` o `ESP` | Certificación de 2024, vigencia 2025 | Contaduría General de la Nación, Resolución 429 del 27 de noviembre de 2024. [Página de categorización](https://www.contaduria.gov.co/categorizacion-de-departamentos-distritos-y-municipios) | Filtro y tabla. No entra en TOPSIS ni en el mapa |
| `PDET` | Pertenencia a un Programa de Desarrollo con Enfoque Territorial | `1` pertenece, `0` no pertenece | — | Listado `MunicipiosPDET.xlsx`, por código DIVIPOLA. Ese archivo no está en el repositorio | No la lee |
| `ZOMAC` | Zona más afectada por el conflicto armado | `1` sí, `0` no | 2022 | FINAGRO. [Anexo de municipios ZOMAC](https://www.finagro.com.co/sites/default/files/documents/2022-02/ANEXO%20MUNICIPIOS%20ZOMAC.xlsx) | Filtro y tabla. No entra en TOPSIS ni en el mapa |
| `VSS Urbano` | Viviendas sin servicio de energía eléctrica en el área urbana | Viviendas | 2024 | UPME, mismo anexo del ICEE 2024 | Filtro, TOPSIS y mapa cuando la serie elegida es urbana. Siempre se muestra en la tabla |
| `VSS Rural` | Viviendas sin servicio de energía eléctrica en el área rural | Viviendas | 2024 | UPME, mismo anexo del ICEE 2024 | Filtro, TOPSIS y mapa cuando la serie elegida es rural. Siempre se muestra en la tabla |
| `VSS Total` | Suma de `VSS Urbano` y `VSS Rural` | Viviendas | 2024 | UPME, mismo anexo del ICEE 2024 | Filtro, TOPSIS y mapa cuando la serie elegida es total. También es el numerador de la densidad |
| `mdm` | Medición de Desempeño Municipal. Puntaje de gestión y de resultados | Puntaje | 2024 | DNP, hoja `Base` de la medición, vigencia 2024. [Base y diccionario](https://planeacionnacional-my.sharepoint.com/:x:/g/personal/planeacionterritorial_dnp_gov_co/IQD5ddWB_AudTanYsQ53D00CAZ_T2yWJT83BNaBdHri7cbw) | TOPSIS, mapa y tabla. No tiene filtro de rango. Un puntaje más alto aumenta la prioridad |
| `POBLACION` | Población proyectada del área total del municipio | Habitantes | 2024 | DANE, serie municipal por área 2018-2042, con base en el censo de 2018. [PPED-AreaMun-2018-2042_VP.xlsx](https://www.dane.gov.co/files/censo2018/proyecciones-de-poblacion/Municipal/PPED-AreaMun-2018-2042_VP.xlsx) | No la lee. Sirve para armar el valor agregado per cápita |
| `ANM` | Área no municipalizada | `1` es área no municipalizada, `0` es municipio | — | DANE, DIVIPOLA y Marco Geoestadístico | Decide si la fila entra. Las 19 filas con `1` quedan fuera de filtros, mapa y tabla |
| `valor agregado` | Valor agregado municipal | Miles de millones de pesos | 2024, provisional | DANE, anexo municipal de la serie 2011-2024 provisional, cuadro 15. [anex-PIBDep-ValorAgreMuni-2011-2024p.xlsx](https://www.dane.gov.co/files/operaciones/PIB/anex-PIBDep-ValorAgreMuni-2011-2024p.xlsx) | No la lee. Es el numerador del per cápita |
| `Actividades secundarias` | Valor agregado de las actividades secundarias | Miles de millones de pesos | 2024, provisional | DANE, mismo anexo | No la lee |
| `Actividades terciarias` | Valor agregado de las actividades terciarias | Miles de millones de pesos | 2024, provisional | DANE, mismo anexo | No la lee |
| `Valor agregado per capita` | `valor agregado / POBLACION × 1000` | Millones de pesos por habitante | 2024 | DANE. Combina el valor agregado provisional de 2024 y la población proyectada de 2024 | Filtro, TOPSIS y mapa. Un valor más alto aumenta la prioridad |
| `area_km2` | Área del municipio | Kilómetros cuadrados | 2025 | DANE, Marco Geoestadístico Nacional, nivel municipio. [MGN2025_MPIO_GRAFICO.zip](https://geoportal.dane.gov.co/descargas/mgn_2025/MGN2025_MPIO_GRAFICO.zip) | No la lee de este CSV. El mapa y la densidad toman el área del GeoJSON |
| `IPM` | Índice de pobreza multidimensional. Porcentaje de personas en hogares con privaciones en educación, niñez y juventud, salud, trabajo, y condiciones de la vivienda y los servicios públicos | Porcentaje | 2018 | DANE, medida municipal de fuente censal, CNPV 2018. [anexo-censal-pobreza-municipal-2018.xlsx](https://www.dane.gov.co/files/investigaciones/condiciones_vida/pobreza/2018/informacion-censal/anexo-censal-pobreza-municipal-2018.xlsx) | Filtro, TOPSIS y mapa. Un valor más alto aumenta la prioridad. El peso inicial en la aplicación es 0,00 |
| `Localidades ZNI` | Número de localidades en zonas no interconectadas. Cero significa que no tiene | Localidades | El archivo no trae el año de corte | IPSE, Centro Nacional de Monitoreo. [ipse.gov.co/cnm](https://ipse.gov.co/cnm/) | Filtro y tabla. No entra en TOPSIS ni en el mapa |

## Valores faltantes

Quedan vacías `CATEGORIA` y `mdm` en las 19 áreas no municipalizadas y en San Andrés isla (DIVIPOLA 88001). La Ley 1 de 1972 suprimió ese municipio y la Ley 47 de 1993 dejó las funciones de alcalde en el gobernador. El DANE conserva el código 88001 como isla para fines censales, por eso sí tiene NBI, IPM, población e ICEE. La Contaduría y la MDM del DNP solo registran como municipio del archipiélago a Providencia (88564).

`NBI`, `valor agregado`, `Actividades secundarias`, `Actividades terciarias` y `Valor agregado per capita` están vacíos en Mapiripana (94663), un área no municipalizada. `area_km2` también está vacío solo en esa fila. `IPM` está completo en las 1.122 filas.

## Mapa

`datos/geo/municipios_mgn2025.geojson` es el Marco Geoestadístico Nacional 2025 del DANE, en WGS84. Cada polígono trae `divipola`, `departamento`, `municipio`, `tipo` y `area_km2`. El tipo puede ser municipio, isla o área no municipalizada. SIMPLE pinta de gris el contexto municipal y colorea los municipios que pasan el filtro. La densidad de la tabla es `VSS Total` dividido por `area_km2` de este GeoJSON, en viviendas por kilómetro cuadrado.
