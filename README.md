# Alura Store Latam – Análisis de datos

Proyecto de análisis de ventas de las cuatro tiendas **Alura Store Latam**, desarrollado como parte del Challenge de Data Science.

---

## 1. Propósito del análisis realizado

El objetivo de este análisis es:

- **Unificar** los datos de las cuatro tiendas en una sola base para tener una visión global del negocio.
- **Evaluar el desempeño** de cada tienda mediante:
  - Facturación total.
  - Número de ventas por categoría y por producto.
  - Calificación promedio de los clientes.
  - Costo de envío promedio.
- **Identificar oportunidades**: qué tienda presenta menor facturación y qué categorías y productos conviene priorizar.
- **Generar un informe ejecutivo** (para el Sr. Juan) con conclusiones y recomendaciones basadas en los datos, de forma reproducible desde el notebook.

El análisis se realiza con **pandas** y se complementa con **gráficos** para apoyar la interpretación de los resultados.

---

## 2. Estructura del proyecto y organización de los archivos

```
challenge1-data-science-latam-main/
│
├── README.md                          # Este archivo (documentación del proyecto)
├── AluraStoreLatam.ipynb              # Notebook principal con todo el análisis
│
└── base-de-datos-challenge1-latam/    # Datos de las 4 tiendas (CSV)
    ├── tienda_1 .csv
    ├── tienda_2.csv
    ├── tienda_3.csv
    └── tienda_4.csv
```

**Descripción breve:**

| Archivo / carpeta | Descripción |
|-------------------|-------------|
| `AluraStoreLatam.ipynb` | Contiene la importación de datos, análisis (facturación, ventas por categoría, calificaciones, productos más/menos vendidos, envío promedio), gráficos y la generación del informe para el Sr. Juan. |
| `base-de-datos-challenge1-latam/` | Carpeta con los cuatro CSV de ventas (una por tienda). El notebook puede leer desde aquí o desde las URLs del repositorio del challenge. |
| `Informe_Sr_Juan.txt` | Se **genera al ejecutar** el notebook; no está en el repo. Contiene el informe ejecutivo descargable. |

---

## 3. Ejemplos de gráficos e insights obtenidos

Al ejecutar el notebook se generan, entre otros, los siguientes gráficos:

### Gráfico 1: Facturación total por tienda (barras verticales)

- **Qué muestra:** Comparación de la facturación total (suma de precios) de cada una de las cuatro tiendas.
- **Insight:** Permite ver qué tienda genera más ingresos y cuál menos. La tienda con la barra más baja es la que tiene **menor lucro** y debe recibir atención prioritaria (revisar surtido, precios, promociones o logística).

### Gráfico 2: Ventas por categoría de producto (barras horizontales)

- **Qué muestra:** Número de ventas (transacciones) por categoría (Electrónicos, Muebles, Juguetes, etc.).
- **Insight:** Las categorías con más ventas son las que más conviene **reforzar en stock y en ofertas**. Sirve para decidir qué surtir primero, sobre todo en la tienda con menor rendimiento.

### Gráfico 3: Calificación promedio por tienda (barras verticales)

- **Qué muestra:** Calificación media (escala 1–5) que los clientes dan a cada tienda.
- **Insight:** Una tienda con buena facturación pero baja calificación puede tener riesgo a futuro. Ayuda a priorizar mejoras de **atención al cliente o calidad del servicio** por tienda.

### Gráfico 4: Top productos más vendidos (barras horizontales)

- **Qué muestra:** Los productos con mayor número de ventas en todas las tiendas.
- **Insight:** Indica **qué productos debería vender** y asegurar en inventario; son candidatos a protagonistas en campañas o destacados en tienda.

**Resumen de insights:**

- La tienda con **menor facturación** es la que menos lucro está dando y debe ser el foco de acciones.
- Las **categorías y productos** que aparecen en los gráficos como más vendidos son los que el Sr. Juan debería priorizar en surtido y promoción.
- El informe generado (`Informe_Sr_Juan.txt`) condensa estos puntos y recomendaciones para tomar decisiones.

---

## 4. Instrucciones para ejecutar el notebook

### Requisitos

- **Python 3** con `pandas` y `matplotlib`.
- Opción recomendada: **Google Colab** (no requiere instalar nada en tu PC).

### Opción A: Google Colab (recomendada)

1. Abre [Google Colab](https://colab.research.google.com).
2. Menú **Archivo** → **Subir cuaderno**.
3. Selecciona el archivo `AluraStoreLatam.ipynb` de este proyecto.
4. El notebook ya está configurado para cargar los datos desde las URLs del repositorio del challenge; no es necesario subir los CSV.
5. Ejecuta todas las celdas en orden: **Runtime** → **Run all** (o ejecuta celda por celda con Shift+Enter).
6. Al final se generará el archivo `Informe_Sr_Juan.txt`. Para descargarlo: en el panel de archivos (icono de carpeta), clic derecho en `Informe_Sr_Juan.txt` → **Descargar**.

### Opción B: Ejecución local (Jupyter Notebook o VS Code)

1. Clona o descarga este repositorio.
2. Instala las dependencias:
   ```bash
   pip install pandas matplotlib
   ```
3. Abre `AluraStoreLatam.ipynb` con Jupyter Notebook o con la extensión de Jupyter en VS Code/Cursor.
4. Asegúrate de que la ruta de ejecución sea la carpeta del proyecto (donde está `AluraStoreLatam.ipynb` y la carpeta `base-de-datos-challenge1-latam` si quieres usar los CSV locales).
5. Ejecuta todas las celdas en orden.
6. El archivo `Informe_Sr_Juan.txt` se creará en la misma carpeta donde ejecutes el notebook.

---

Si tienes dudas sobre algún paso o quieres ampliar el análisis, puedes abrir un *issue* en el repositorio.
