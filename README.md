# Trabajo Práctico N°1: Análisis y Preprocesamiento de Datos

**Laboratorio de Ciencia de Datos - UNLu**  
**Alumna:** Carolina Ponce

## 📋 Descripción

Este proyecto corresponde al primer trabajo práctico de la materia Laboratorio de Ciencia de Datos, enfocado en el análisis exploratorio y preprocesamiento de datos utilizando el dataset de Diagnóstico de Diabetes (Pima Indians).

## 🎯 Objetivo

Realizar un análisis exhaustivo y preprocesamiento de datos médicos para predecir si una paciente tiene o tendrá diabetes, aplicando técnicas de ciencia de datos aprendidas en el curso.

## 📊 Dataset

**Dataset:** Pima Indians Diabetes Database  
**Fuente:** National Institute of Diabetes and Digestive and Kidney Diseases  
**Descripción:** Información médica de mujeres de la comunidad Pima (Arizona, EE.UU.)

### Variables

| Variable | Descripción | Tipo |
|----------|-------------|------|
| Pregnancies | Número de embarazos | Numérica (int) |
| Glucose | Concentración de glucosa en plasma (mg/dL) | Numérica (float) |
| BloodPressure | Presión arterial diastólica (mm Hg) | Numérica (float) |
| SkinThickness | Grosor del pliegue cutáneo del tríceps (mm) | Numérica (float) |
| Insulin | Insulina sérica a las 2 horas (mu U/ml) | Numérica (float) |
| BMI | Índice de masa corporal (peso/altura²) | Numérica (float) |
| DiabetesPedigreeFunction | Función de historial familiar de diabetes | Numérica (float) |
| Age | Edad (años) | Numérica (int) |
| Outcome | Diagnóstico (1 = diabetes, 0 = sin diabetes) | Categórica (binaria) |

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**
- **pandas** - Manipulación y análisis de datos
- **numpy** - Operaciones numéricas
- **matplotlib** - Visualización de datos
- **seaborn** - Visualización estadística
- **scikit-learn** - Preprocesamiento y modelado

## 📁 Estructura del Proyecto

```
.
├── TP1_Carolina_Ponce.ipynb    # Notebook principal con el análisis
└── README.md                    # Este archivo
```

## 🚀 Cómo Ejecutar

1. Asegúrate de tener Python 3.x instalado
2. Instala las dependencias necesarias:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Abre el notebook en Jupyter o VS Code:
   ```bash
   jupyter notebook TP1_Carolina_Ponce.ipynb
   ```

## 📝 Contenido del Análisis

### Parte 1: Carga y Exploración de Datos
- Configuración del entorno
- Carga del dataset
- Exploración inicial de los datos

### Parte 2: Análisis Exploratorio
- Análisis descriptivo
- Visualización de distribuciones
- Detección de valores atípicos
- Análisis de correlaciones

### Parte 3: Preprocesamiento
- Tratamiento de valores faltantes
- Normalización y estandarización
- Preparación de datos para modelado



---
**Carolina Ponce**  


*Proyecto académico - Laboratorio de Ciencia de Datos- Universidad Nacional de Luján*
