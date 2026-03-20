# 📊 Análisis de Clientes - ConnectaTel

## 🎯 Objetivo del proyecto
Analizar el comportamiento de los clientes de una empresa de telecomunicaciones (ConnectaTel) en Latinoamérica, con el fin de identificar patrones de uso, segmentar usuarios y generar insights accionables para la toma de decisiones del negocio.

---

## 🗂️ Datasets utilizados

El proyecto utiliza tres conjuntos de datos:

- **plans**: Información de los planes disponibles para los clientes.
- **users**: Datos demográficos y estado de los clientes.
- **usage**: Registros de uso del servicio (llamadas y mensajes).

---

## 🔄 Etapas del análisis

El análisis se desarrolló en las siguientes etapas:

1. **Carga y exploración de datos**
   - Revisión de estructura, tipos de datos y primeras observaciones.

2. **Limpieza de datos**
   - Tratamiento de valores nulos
   - Corrección de valores inválidos (ej: edad)
   - Conversión de fechas

3. **Creación de métricas**
   - Cantidad de mensajes
   - Cantidad de llamadas
   - Minutos de llamadas

4. **Análisis exploratorio (EDA)**
   - Distribuciones de variables
   - Comparación entre planes
   - Identificación de outliers

5. **Segmentación de clientes**
   - Segmentación por nivel de uso
   - Segmentación por grupo de edad

6. **Generación de insights**
   - Identificación de patrones de comportamiento
   - Detección de oportunidades de negocio

---

## ▶️ Cómo ejecutar el proyecto

Puedes ejecutar este proyecto de dos formas:

### 🔹 Opción 1: Jupyter Notebook (local)
1. Descargar el archivo `.ipynb`
2. Abrir con Jupyter Notebook o JupyterLab
3. Ejecutar todas las celdas

---

### 🔹 Opción 2: Google Colab
1. Ir a: https://colab.research.google.com
2. Subir el archivo `.ipynb`
3. Ejecutar las celdas paso a paso

---

## 🔁 Guía de reproducción

Para replicar este análisis:

1. Cargar los datasets (`plans`, `users`, `usage`)
2. Realizar limpieza de datos:
   - Manejo de valores nulos
   - Corrección de valores inválidos
3. Crear métricas de uso por usuario
4. Unir datasets en un dataframe final (`user_profile`)
5. Realizar análisis exploratorio (EDA)
6. Crear segmentaciones:
   - `grupo_uso`
   - `grupo_edad`
7. Generar visualizaciones
8. Extraer insights y conclusiones

---

## 🧠 Principales insights

- La mayoría de los usuarios presentan un **uso medio del servicio**
- Los **usuarios de alto consumo** representan una oportunidad clave de ingresos
- La variable más relevante es el **tiempo de llamadas**
- Los datos presentan buena calidad tras el proceso de limpieza

---

## 🚀 Tecnologías utilizadas

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

## 📌 Autor

Proyecto desarrollado por **Karen Caro** como parte de su formación en análisis de datos.
