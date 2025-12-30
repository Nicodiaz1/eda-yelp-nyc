# Proyecto M1_ Nicolas Diaz
# EDA + API Yelp: Clientes y Restaurantes en NYC

Autor: Nicolas Diaz

## Resumen
Proyecto de análisis exploratorio (EDA) sobre datos de clientes de restaurantes en Estados Unidos, con foco en **Nueva York (NYC)**, y enriquecimiento de la oferta de restaurantes mediante la **API de Yelp**.

El flujo del proyecto incluye: limpieza de datos, análisis descriptivo, extracción vía API, normalización/transformación y conclusiones de negocio.

## Objetivos
- Limpiar y preparar una base de clientes con problemas de calidad.
- Analizar patrones de gasto, frecuencia, preferencias y variables socioeconómicas.
- Obtener restaurantes de NYC desde Yelp y construir un dataset usable.
- Comparar **perfil de gasto de clientes** vs **oferta y precios** de restaurantes.
- Proponer segmentación y recomendaciones accionables.

## Dataset / Fuentes
- Base de clientes (USA) → se filtra y analiza NYC.
- Restaurantes NYC obtenidos con Yelp API.

## Estructura del repositorio
- `Avance_1_EDA.ipynb` → Limpieza + EDA clientes.
- `Avance_2_API_Yelp.ipynb` → Extracción Yelp + limpieza/normalización.
- `base_datos_restaurantes_USA_v2.csv` → datos crudos (si corresponde)
- `base_datos_restaurantes_USA_limpio.csv` → datos limpios
- `yelp_restaurants_cleaned.csv` → Yelp limpio
- `Recomendaciones.txt` → conclusiones/recomendaciones (opcional)

## Principales transformaciones (data cleaning)
En la base de clientes se trataron:
- Edades imposibles (negativas o >130).
- Frecuencias de visita negativas.
- Gastos de comida 0 o negativos.
- Duplicados por ID.
- Columnas con alto porcentaje de nulos (teléfono y email) removidas por baja utilidad analítica.
(Resumen basado en tu documentación) :contentReference[oaicite:0]{index=0}

## Hallazgos principales (NYC)
- Preferencias: la carne aparece como el tipo de comida más popular.
- Relación ingresos ↔ frecuencia: a mayor ingreso mensual, mayor frecuencia de visita.
- Membresía premium: mayor gasto por visita vs no premium.
(Resumen basado en tu documentación) :contentReference[oaicite:1]{index=1}

## Yelp (extracción y features)
- Descarga de restaurantes en NYC usando Yelp API.
- Normalización de listas/estructuras anidadas.
- Estandarización de precio: `$`→1, `$$`→2, `$$$`→3, `$$$$`→4 y creación de rangos descriptivos.
- Creación de variable de popularidad basada en reviews.
(Resumen basado en tu documentación) :contentReference[oaicite:2]{index=2}

## Insights negocio (oferta vs demanda)
- Restaurantes baratos ($/$$) pueden tener ratings similares a $$$.
- Desbalance: mucha oferta $$ vs mayoría de clientes con poder de gasto más bajo.
- Segmentación: VIP, Frecuente Económico, Regular.
(Resumen basado en tu documentación) :contentReference[oaicite:3]{index=3}

## Recomendaciones
Se propone emparejar estrato socioeconómico con rango de precios:
- Bajo → $
- Medio → $$
- Alto → $$$
- Muy alto → $$$$
:contentReference[oaicite:4]{index=4}

## Cómo correr el proyecto
1. Crear entorno e instalar dependencias:
   - `pip install pandas numpy matplotlib seaborn requests python-dotenv`
2. Para usar Yelp API:
   - Crear un archivo `.env` con `YELP_API_KEY=TU_API_KEY`
3. Ejecutar notebooks en este orden:
   - `Avance_1_EDA.ipynb`
   - `Avance_2_API_Yelp.ipynb`

## Notas de seguridad
- **No se suben claves ni tokens al repositorio.**
- El acceso a Yelp se realiza mediante variables de entorno (`.env`).