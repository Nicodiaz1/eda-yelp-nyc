# EDA + API Yelp: Clientes y Restaurantes en NYC

Análisis exploratorio sobre una base de clientes de restaurantes en Estados Unidos,
con foco en **Nueva York**, cruzado con la oferta real de restaurantes obtenida desde
la **API de Yelp**. La idea es comparar el perfil de gasto de los clientes contra la
oferta y los precios del mercado, y sacar de ahí recomendaciones accionables.

## Problema que resuelve

Tengo, por un lado, datos de clientes (ingresos, frecuencia de visita, gasto,
preferencias) y, por otro, la oferta de restaurantes de la ciudad. Por separado
dicen poco. El proyecto los limpia, los pone en la misma escala y los cruza para
responder: ¿la oferta de precios coincide con el poder de gasto de la demanda?,
¿qué segmentos de cliente existen y cómo atenderlos mejor?

## Flujo del proyecto

1. **Limpieza y EDA de clientes** — tratamiento de datos con problemas de calidad
   y análisis descriptivo.
2. **Extracción y normalización desde Yelp** — descarga de restaurantes de NYC vía
   API, aplanado de estructuras anidadas y estandarización de precios.
3. **Cruce oferta vs demanda** — segmentación de clientes y recomendaciones.

## Limpieza de datos (clientes)

- Edades imposibles (negativas o > 130).
- Frecuencias de visita negativas.
- Gastos de comida en 0 o negativos.
- Duplicados por ID.
- Columnas con altísimo porcentaje de nulos (teléfono, email) descartadas por
  baja utilidad analítica.

## Extracción desde Yelp

- Descarga de restaurantes de NYC con la API de Yelp.
- Normalización de listas y estructuras anidadas que devuelve la API.
- Estandarización del precio: `$`→1, `$$`→2, `$$$`→3, `$$$$`→4, más rangos
  descriptivos.
- Variable de popularidad construida a partir de la cantidad de reviews.

## Hallazgos principales

- **Preferencias**: la carne es el tipo de comida más popular entre los clientes.
- **Ingreso ↔ frecuencia**: a mayor ingreso mensual, mayor frecuencia de visita.
- **Membresía premium**: los clientes premium gastan más por visita que los no premium.
- **Oferta vs demanda**: restaurantes baratos (`$`/`$$`) alcanzan ratings parecidos
  a los `$$$`, y hay un desbalance entre mucha oferta `$$` y una mayoría de clientes
  con menor poder de gasto.

## Segmentación y recomendaciones

Clientes agrupados en tres segmentos: **VIP**, **Frecuente Económico** y **Regular**.
La recomendación principal es emparejar el estrato socioeconómico con el rango de precios:

| Estrato | Rango sugerido |
|---------|----------------|
| Bajo | `$` |
| Medio | `$$` |
| Alto | `$$$` |
| Muy alto | `$$$$` |

## Estructura del repositorio

```
eda-yelp-nyc/
├── notebooks/
│   ├── avance_1_EDA.ipynb          # Limpieza + EDA de clientes
│   └── avance_2_API_Yelp.ipynb     # Extracción Yelp + normalización
├── data/
│   ├── base_datos_restaurantes_USA_v2.csv       # Datos crudos
│   ├── base_datos_restaurantes_USA_limpio.csv   # Clientes limpios
│   └── yelp_restaurants_cleaned.csv             # Restaurantes Yelp limpios
└── documentación/
    └── recomendaciones.pdf         # Conclusiones y recomendaciones
```

## Cómo correr el proyecto

1. Instalar dependencias:
   ```bash
   pip install pandas numpy matplotlib seaborn requests python-dotenv
   ```
2. Para la API de Yelp, crear un archivo `.env` con tu clave:
   ```
   YELP_API_KEY=TU_API_KEY
   ```
3. Ejecutar los notebooks en orden:
   1. `notebooks/avance_1_EDA.ipynb`
   2. `notebooks/avance_2_API_Yelp.ipynb`

## Tecnologías

- **Python**, **pandas**, **NumPy**
- **Matplotlib** y **Seaborn** — visualización
- **API de Yelp** (`requests`)
- **Jupyter Notebook**

## Nota de seguridad

No se suben claves ni tokens al repositorio: el acceso a Yelp se hace mediante
variables de entorno (`.env`), que está ignorado en `.gitignore`.
