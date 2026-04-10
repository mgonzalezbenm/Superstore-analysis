# 📊 Análisis de Ventas Superstore | Exploración de Datos y Dashboard

---

## 📖 Descripción del Proyecto

Este proyecto consiste en un análisis exploratorio de datos (EDA) sobre un dataset de ventas de una empresa minorista (Superstore), con el objetivo de identificar patrones, tendencias y generar insights de negocio que permitan mejorar la toma de decisiones.

El análisis se centra en:

- Evolución de las ventas a lo largo del tiempo  
- Comportamiento por categorías y productos  
- Análisis de rentabilidad (Profit)  
- Impacto de los descuentos  
- Distribución geográfica de las ventas  

El proyecto ha sido desarrollado íntegramente en Google Sheets, incluyendo la limpieza, transformación de datos y la creación de un dashboard interactivo.

---

## 📂 Estructura del Proyecto

El proyecto se organiza de la siguiente manera:

- **data/** Superstore.csv → Contiene el dataset original utilizado para el análisis  
- **README.md** → Documento explicativo del proyecto  
- **Google Sheets (dashboard)** → Archivo principal donde se realiza la limpieza, análisis y visualización de datos  

Esta estructura permite separar claramente los datos, el análisis y la documentación.

---

📎 Acceso al dashboard:

👉 https://docs.google.com/spreadsheets/d/1A01s85cYRIMGyxscrNNnoIcxT78a7L2Rul5yllZcBtY/edit?usp=sharing

---

## 📊 Fuente de los datos

El dataset utilizado ha sido obtenido de Kaggle:

👉 https://www.kaggle.com/datasets/vivek468/superstore-dataset-final?resource=download

Descarga directa:

👉  https://www.kaggle.com/api/v1/datasets/download/vivek468/superstore-dataset-final  

Este dataset contiene información sobre pedidos, clientes, productos, ventas, descuentos y beneficios.

---

## 🛠️ Herramientas utilizadas

- Google Sheets  
- Tablas dinámicas  
- Segmentadores (Slicers)  
- Gráficos y visualización de datos  

---

## 🧹 Limpieza y transformación de datos

Durante la preparación de los datos se realizaron las siguientes tareas:

- Conversión del formato de fechas (de formato americano a europeo)  
- Creación de variables derivadas:
  - `Order Year`
  - `Ship Year`
- Revisión de valores nulos y duplicados  
- Corrección del formato numérico y conversión a formato moneda (€)  

Estas transformaciones permitieron asegurar la calidad y consistencia del dataset.

---

## 📊 Resultados y conclusiones

### 📈 Evolución de las ventas

Las ventas muestran una tendencia creciente:

- 2014: 484.247 €  
- 2015: 470.533 €  
- 2016: 609.206 €  
- 2017: 733.215 €  

Tras una ligera caída en 2015, el negocio presenta un crecimiento sostenido.

---

### 🗂️ Ventas por categoría

- Technology: ~36%  
- Furniture: ~32%  
- Office Supplies: ~31%  

Technology lidera en volumen de ventas.

---

### 💰 Rentabilidad por categoría

- Technology: ~50%  
- Office Supplies: ~42%  
- Furniture: ~6%  

Furniture presenta una baja rentabilidad en comparación con su volumen de ventas.

---

### 📦 Análisis por subcategoría

Las ventas se concentran en:

- Chairs  
- Phones  
- Storage  

Sin embargo, algunas subcategorías como **Tables y bookcases generan pérdidas**, lo que indica problemas de rentabilidad.

---

### 🏙️ Análisis geográfico

Las ventas se concentran en grandes ciudades como:

- New York City  
- Los Angeles  
- Seattle  
- San Francisco  

Esto refleja una fuerte concentración del negocio en zonas urbanas.

---

### 📉 Impacto del descuento en el beneficio

Se observa una relación clara:

- Descuentos bajos → beneficio positivo  
- Descuentos altos → pérdidas  

Existe un **umbral crítico en torno al 30% de descuento**, a partir del cual el negocio deja de ser rentable.

---

## 🧠 Insights clave

- No todas las ventas generan beneficio  
- Technology es la categoría más rentable  
- Furniture presenta problemas de rentabilidad  
- Los descuentos elevados afectan negativamente al beneficio  
- El negocio está concentrado en determinadas ciudades  

---

## 📊 Dashboard

Se ha desarrollado un dashboard interactivo que permite explorar:

- Ventas totales y beneficio  
- Evolución temporal  
- Distribución por categoría  
- Análisis geográfico  
- Impacto del descuento  

Incluye filtros dinámicos (slicers) como:

- Región  
- Descuento  
- Año de pedido  
- Modo de envío  

---

## 🔄 Próximos pasos

- Analizar la rentabilidad a nivel de producto  
- Estudiar segmentación de clientes  
- Analizar patrones estacionales  
- Optimizar la estrategia de descuentos  

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Puedes abrir una issue o pull request.

---

## ✒️ Autor

- mgonzalezbenm  
- https://github.com/mgonzalezbenm
