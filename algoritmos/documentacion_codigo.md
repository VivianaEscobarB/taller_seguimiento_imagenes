# 📊 Documentación del Análisis de Imágenes y Texturas

Este documento proporciona una explicación detallada de cada bloque de código utilizado en el análisis de imágenes y texturas del proyecto de seguimiento de imágenes.

---

## 📋 Índice
1. [Bloque 1: Visualización de Imágenes a Color](#bloque-1-visualización-de-imágenes-a-color)
2. [Bloque 2: Conversión a Escala de Grises](#bloque-2-conversión-a-escala-de-grises)
3. [Bloque 3: Análisis de Texturas Básicas](#bloque-3-análisis-de-texturas-básicas)
4. [Bloque 4: Análisis de Texturas GLCM](#bloque-4-análisis-de-texturas-glcm)

---

## 🎨 Bloque 1: Visualización de Imágenes a Color

### 📝 Descripción
Este bloque carga y visualiza todas las imágenes originales en color, organizándolas en una cuadrícula de 2x5 para facilitar su comparación visual.

### 🔧 Funcionalidad
- **Carga de imágenes**: Lee 10 imágenes PNG desde la carpeta `../image/`
- **Conversión de color**: Convierte de BGR (formato OpenCV) a RGB (formato Matplotlib)
- **Visualización**: Muestra todas las imágenes en una sola figura con subplots

### 📚 Librerías utilizadas
```python
import cv2                    # Para procesamiento de imágenes
import matplotlib.pyplot as plt  # Para visualización
```

### ⚙️ Parámetros clave
- **Tamaño de figura**: `figsize=(20, 8)` - Crea una figura de 20x8 pulgadas
- **Distribución**: `subplots(2, 5)` - Organiza en 2 filas y 5 columnas
- **Formato de color**: `cv2.COLOR_BGR2RGB` - Conversión necesaria para Matplotlib

### 📊 Salida esperada
- Visualización de 10 imágenes en color organizadas en cuadrícula
- Cada imagen etiquetada como "Imagen 1", "Imagen 2", etc.

---

## 🔘 Bloque 2: Conversión a Escala de Grises

### 📝 Descripción
Convierte las imágenes a color a escala de grises y las guarda en la carpeta `../image/resultados/gris/`. También las visualiza para verificar la conversión.

### 🔧 Funcionalidad
- **Conversión a escala de grises**: Transforma imágenes RGB a escala de grises
- **Guardado automático**: Almacena las imágenes procesadas con nombres sistemáticos
- **Visualización**: Muestra las imágenes convertidas usando colormap 'gray'

### 📚 Librerías utilizadas
```python
import cv2                    # Para procesamiento de imágenes
import matplotlib.pyplot as plt  # Para visualización
```

### ⚙️ Parámetros clave
- **Conversión**: `cv2.COLOR_RGB2GRAY` - Convierte RGB a escala de grises
- **Guardado**: `cv2.imwrite()` - Guarda imágenes en formato PNG
- **Colormap**: `cmap='gray'` - Visualización en escala de grises

### 📊 Salida esperada
- 10 archivos PNG guardados en `../image/resultados/gris/`
- Visualización de las imágenes en escala de grises
- Nombres de archivo: `imagenes-gris1.png` a `imagenes-gris10.png`

---

## 📈 Bloque 3: Análisis de Texturas Básicas

### 📝 Descripción
Calcula características estadísticas básicas de textura para cada imagen en escala de grises: media, varianza, desviación estándar y entropía.

### 🔧 Funcionalidad
- **Análisis estadístico**: Calcula 4 métricas fundamentales de textura
- **Cálculo de entropía**: Implementa función personalizada para entropía
- **Exportación de datos**: Guarda resultados en archivo Excel
- **Visualización avanzada**: Muestra imágenes con sus métricas superpuestas

### 📚 Librerías utilizadas
```python
import cv2                    # Para carga de imágenes
import numpy as np           # Para cálculos matemáticos
import matplotlib.pyplot as plt  # Para visualización
import pandas as pd          # Para manejo de datos y exportación
```

### ⚙️ Métricas calculadas

#### 1. **Media (μ)**
```python
mean = np.mean(image)
```
- **Propósito**: Mide el brillo promedio de la imagen
- **Interpretación**: Valores altos = imagen más brillante

#### 2. **Varianza (σ²)**
```python
variance = np.var(image)
```
- **Propósito**: Mide la dispersión de los valores de píxeles
- **Interpretación**: Valores altos = mayor contraste

#### 3. **Desviación Estándar (σ)**
```python
std_dev = np.std(image)
```
- **Propósito**: Raíz cuadrada de la varianza
- **Interpretación**: Medida de dispersión en las mismas unidades que los datos

#### 4. **Entropía (H)**
```python
def calcular_entropia(image):
    hist, _ = np.histogram(image, bins=256, range=(0, 256))
    hist = hist / np.sum(hist)  # Normalizar
    hist = hist[hist > 0]  # Eliminar ceros
    entropy = -np.sum(hist * np.log2(hist))
    return entropy
```
- **Propósito**: Mide la complejidad/aleatoriedad de la textura
- **Interpretación**: Valores altos = textura más compleja

### 📊 Salida esperada
- Archivo Excel: `../image/resultados/analisis_texturas.xlsx`
- Visualización con métricas superpuestas en cada imagen
- Reporte en consola con todos los valores calculados

---

## 🔬 Bloque 4: Análisis de Texturas GLCM

### 📝 Descripción
Implementa análisis avanzado de texturas usando la Matriz de Co-ocurrencia de Niveles de Gris (GLCM), que analiza las relaciones espaciales entre píxeles.

### 🔧 Funcionalidad
- **Análisis GLCM**: Calcula 8 características avanzadas de textura
- **Matriz de co-ocurrencia**: Analiza relaciones espaciales entre píxeles
- **Exportación completa**: Guarda todos los resultados en Excel

### 📚 Librerías utilizadas
```python
import cv2                           # Para carga de imágenes
import numpy as np                   # Para cálculos matemáticos
from skimage.feature import graycomatrix  # Para matriz GLCM
from skimage.feature import graycoprops   # Para propiedades GLCM
from skimage import img_as_ubyte     # Para conversión de tipo
import matplotlib.pyplot as plt      # Para visualización
import pandas as pd                  # Para manejo de datos
```

### ⚙️ Métricas GLCM calculadas

#### 1. **Contraste**
```python
contrast = graycoprops(glcm, prop='contrast')[0, 0]
```
- **Propósito**: Mide la diferencia local en la imagen
- **Interpretación**: Valores altos = mayor variación local

#### 2. **Homogeneidad**
```python
homogeneity = graycoprops(glcm, prop='homogeneity')[0, 0]
```
- **Propósito**: Mide la uniformidad de la textura
- **Interpretación**: Valores altos = textura más uniforme

#### 3. **Disimilitud**
```python
dissimilarity = graycoprops(glcm, prop='dissimilarity')[0, 0]
```
- **Propósito**: Mide la variación entre píxeles vecinos
- **Interpretación**: Valores altos = mayor variación

#### 4. **Energía**
```python
energy = graycoprops(glcm, prop='energy')[0, 0]
```
- **Propósito**: Mide la uniformidad de la distribución
- **Interpretación**: Valores altos = distribución más uniforme

#### 5. **Correlación**
```python
correlation = graycoprops(glcm, prop='correlation')[0, 0]
```
- **Propósito**: Mide la dependencia lineal entre píxeles
- **Interpretación**: Valores altos = mayor correlación espacial

#### 6. **Media de la GLCM**
```python
mean_glcm = np.mean(glcm)
```
- **Propósito**: Valor promedio de la matriz GLCM
- **Interpretación**: Característica estadística básica

#### 7. **Desviación Estándar de la GLCM**
```python
std_dev_glcm = np.std(glcm)
```
- **Propósito**: Dispersión de valores en la matriz GLCM
- **Interpretación**: Medida de variabilidad

#### 8. **Entropía de la GLCM**
```python
glcm_flat = glcm.flatten()
glcm_flat = glcm_flat[glcm_flat > 0]
entropy_glcm = -np.sum(glcm_flat * np.log(glcm_flat))
```
- **Propósito**: Complejidad de la matriz de co-ocurrencia
- **Interpretación**: Valores altos = mayor complejidad espacial

### 🔧 Parámetros GLCM
- **Distancia**: `distances=[1]` - Analiza píxeles adyacentes
- **Ángulo**: `angles=[0]` - Dirección horizontal (0°)
- **Simétrico**: `symmetric=True` - Matriz simétrica
- **Normalizado**: `normed=True` - Valores normalizados

### 📊 Salida esperada
- Archivo Excel: `../resultados_glcm.xlsx`
- 8 métricas de textura por cada imagen
- Reporte detallado en consola

---

## 🎯 Resumen de Aplicaciones

### 🔍 **Análisis Básico vs GLCM**

| Característica | Análisis Básico | Análisis GLCM |
|----------------|-----------------|---------------|
| **Complejidad** | Baja | Alta |
| **Información espacial** | No | Sí |
| **Métricas** | 4 | 8 |
| **Tiempo de cómputo** | Rápido | Moderado |
| **Aplicación** | Análisis general | Análisis detallado |

### 📈 **Interpretación de Resultados**

- **Imágenes con alta entropía**: Texturas complejas, muchos detalles
- **Imágenes con alto contraste**: Diferencias marcadas entre regiones
- **Imágenes con alta homogeneidad**: Texturas uniformes y suaves
- **Imágenes con alta correlación**: Patrones regulares y estructurados

---

## 🚀 Recomendaciones de Uso

1. **Para análisis rápido**: Usar métricas básicas (Bloque 3)
2. **Para análisis detallado**: Usar GLCM (Bloque 4)
3. **Para comparación visual**: Usar visualizaciones de los Bloques 1 y 2
4. **Para análisis estadístico**: Combinar ambos enfoques

---

## 📝 Notas Técnicas

- **Formato de imágenes**: PNG recomendado para preservar calidad
- **Resolución**: Las métricas son independientes del tamaño de imagen
- **Normalización**: Todas las métricas están normalizadas para comparación
- **Exportación**: Archivos Excel para análisis posterior en otras herramientas

---

*Documentación generada para el proyecto de Taller de Seguimiento de Imágenes*
