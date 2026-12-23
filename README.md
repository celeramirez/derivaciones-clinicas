# Clasificación inteligente de derivaciones clínicas

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/celeramirez/derivaciones-clinicas/blob/main/Desafio_Derivaciones.ipynb)

**UC CHRISTUS | Problema 6**

## 1. Descripción y objetivo

Componente de apoyo a la clasificación y priorización de
derivaciones clínicas mediante procesamiento de lenguaje
natural e inteligencia artificial.

La solución propone una especialidad de destino, un nivel
de urgencia, una explicación basada en evidencia textual
y un nivel de confianza.

El sistema prioriza la seguridad, la protección de datos
personales y la validación humana de las propuestas.

## 2. Arquitectura elegida y modelo de priorización

Se implementa una arquitectura híbrida que integra reglas
de negocio con un modelo de clasificación preentrenado.

### 2.1. Flujo de procesamiento

```mermaid
flowchart TD
    A[Derivación] --> B[Anonimización]
    B --> C[Baseline]
    B --> D[Zero-Shot]
    C --> E[Motor híbrido]
    D --> E
    D -->|Fallo de inferencia| F[Baseline de respaldo]
    E --> G[Resultado y evidencia]
    F --> G
    G --> H[Validación humana]
```

### 2.2. Baseline

Clasificador basado en palabras clave y expresiones
regulares, construido a partir de la guía ficticia
de urgencia del desafío.

Se utiliza como referencia de rendimiento y mecanismo
de respaldo ante fallos del componente de IA.

### 2.3. Zero-Shot Classification

Se utiliza el modelo preentrenado multilingüe:

`MoritzLaurer/mDeBERTa-v3-base-mnli-xnli`

El modelo utiliza interferencia del lenguaje natural
para evaluar la relación entre un texto y distintas
hipótesis de clasificación.

Se seleccioa Zero-Shot debido a la disponibilidad limitada
de ejemplos etiquetados y a su capacidad de interpretar
textos sin requerir entrenamiento adicional.

### 2.4. Motor híbrido

El motor integra ambas estrategias considerando:

- Prioridad de las señales de alarma.
- Predicciones semánticas y reglas de negocio.
- Puntajes y márgenes de confianza.
- Reglas complementarias de priorización.
- Revisión humana ante incertidumbre.
- Generación de explicaciones mediante evidencia textual.
- Activación del Baseline ante fallos de IA.

La arquitectura busca equilibrar la capacidad de
automatización con el riesgo de clasificar como regular
una derivación urgente.

## 3. Evaluación y validación de casos límite

Se procesan las 120 derivaciones ficticias entregadas
y se evalúa el rendimiento mediante las 40 etiquetas
disponibles.

### 3.1. Resultados comparativos

| Métrica | Baseline | Zero-Shot | Híbrido |
|---|---:|---:|---:|
| Accuracy especialidad | 70,0% | 82,5% | 85,0% |
| Accuracy urgencia | 32,5% | 47,5% | 55,0% |
| F1 macro urgencia | 48,94% | 28,40% | 69,27% |
| Recall urgentes | 50,0% | 0,0% | 87,5% |
| Revisión humana | 65,0% | 0,0% | 42,5% |
| Cobertura | 35,0% | 100% | 57,5% |
| Accuracy urgencia cubierta | 92,86% | 47,5% | 95,65% |
| Errores críticos | 0 | 7 | 0 |

![Comparación de modelos](figuras/comparacion_modelos.png)

Se prioriza el recall de urgentes debido a la necesidad
de identificar correctamente las derivaciones de mayor
urgencia. Se complemena con F1 macro, que permite evaluar
de manera equilibrada las tres categorías de urgencia.

Se considera error crítico una derivación urgente
clasificada como regular.

La revisión humana se contabiliza como desacierto en las
métricas de clasificación exacta. La cobertura representa
la proporción de casos en los que el sistema propone una
categoría de urgencia distinta de revisión humana.

### 3.2. Seguridad y desempeño

![Matrices de confusión](figuras/matrices_confusion.png)

![Seguridad y desempeño](figuras/seguridad_revision.png)

El modelo híbrido identifica correctamente siete de las
ocho derivaciones urgentes y envía la restante a revisión
humana, sin registrar errores críticos.

De las 23 derivaciones para las cuales emite una categoría
de urgencia definitiva, clasifica correctamente 22 (95,65%).

En el conjunto completo de 120 derivaciones, la distribución
de propuestas fue:

| Urgencia | Cantidad |
|---|---:|
| Urgente | 24 |
| Preferente | 13 |
| Regular | 33 |
| Revisión humana | 50 |
| Total | 120 |

### 3.3. Análisis de errores

| Caso | Error identificado | Posible causa | Mejora propuesta |
|---|---|---|---|
| DER-089 | Urgente enviado a revisión humana | Variante lingüística de una señal de alarma no reconocida | Ampliar la detección de señales de alarma |
| DER-100 | Preferente clasificado como Urgente | Tratamiento insuficiente de la negación "sin desmayos" | Mejorar la detección contextual de negaciones |
| DER-036 | Otra clasificada como Gastroenterología | Posible predominio de los síntomas sobre el destino explícito | Incorporar reconocimiento de especialidades solicitadas |

Las causas identificadas son hipótesis derivadas del análisis
de las predicciones y constituyen oportunidades de mejora.

### 3.4. Validación de casos límite

Se realizan ocho pruebas funcionales sintéticas,
incluyendo:

- Variantes lingüísticas de señales de alarma.
- Negaciones.
- Textos ambiguos.
- Información insuficiente.
- Entradas vacías.

Se obtienen cinco clasificaciones exactas de ocho casos,
sin errores críticos. Los tres desaciertos correspondieron
a derivaciones enviadas a revisión humana.

Adicionalmente, se verifica el mecanismo de respaldo mediante
la generación intencional de una excepción de inferencia.
El componente responde utilizando el Baseline e identifica
explícitamente su activación.

### 3.5. Privacidad

Se implementa la anonimización mediante expresiones regulares
antes de ejecutar la inferencia.

En el conjunto oficial se ocultan:

- 3 correos electrónicos.
- 5 números telefónicos.
- 2 RUT.
- 2 nombres de pacientes.

No se detectan filtraciones en los diez registros oficiales
identificados con datos personales.

También se superan seis pruebas adicionales de privacidad,
incluyendo variantes de formato del RUT.

### 3.6. Criterios de aceptación

| Criterio | Resultado |
|---|---|
| CA1 | Cero derivaciones Urgentes clasificadas como Regular |
| CA2 | Cero filtraciones detectadas en los diez casos oficiales |
| CA3 | 120 explicaciones con evidencia textual y máximo de 23 palabras |
| CA4 | Respaldo comprobado mediante fallo simulado |
| CA5 | Métricas comparativas y tres errores documentados |

## 4. Herramientas de IA utilizadas y correcciones manuales

### Herramientas utilizadas

- ChatGPT: apoyo en diseño, programación, depuración y documentación.
- Hugging Face Transformers: implementación de la clasificación semántica.
- mDeBERTa-v3: modelo preentrenado para Zero-Shot Classification.

### Revisión y ajustes realizados

En el desarrollo revisé, ejecuté y comparé de 
manera iterativa las propuestas generadas con ayuda
de IA.

Los principales ajustes realizados fueron:

- Reformulación de las hipótesis de clasificación Zero-Shot.
- Modificación de las descripciones de categorías.
- Ajuste de umbrales y márgenes de confianza.
- Incorporación de reglas complementarias de priorización.
- Exclusión de frases administrativas al seleccionar
  la evidencia textual.
- Corrección de patrones de anonimización.
- Análisis de errores y comparación de versiones.

La selección del modelo definitivo se fundamenta en los
resultados cuantitativos, la seguridad y la complejidad
computacional de las alternativas evaluadas.

## 5. Tecnologías

- Python
- Google Colab
- Pandas y NumPy
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Matplotlib y Seaborn
- ipywidgets

## 6. Instrucciones de ejecución

1. Abrir el notebook en Google Colab.
2. Cargar `problema-6.zip` o los archivos originales
   `derivaciones.csv` y `etiquetas.csv`.
3. Seleccionar un entorno de ejecución.
4. Ejecutar todas las celdas secuencialmente.
5. Acceder al simulador interactivo al final del notebook.

El notebook incorpora una celda de instalación de
dependencias. La primera ejecución requiere conexión
a internet para descargar el modelo preentrenado.

Se recomienda utilizar GPU para reducir el tiempo
de procesamiento.

## 7. Simulador interactivo

Se incorpora una demostración interactiva mediante ipywidgets,
que permite ingresar derivaciones ficticias y visualizar:

- Especialidad propuesta.
- Nivel de urgencia.
- Confianza.
- Explicación y evidencia.
- Trazabilidad de la decisión.
- Activación del mecanismo de respaldo.

El simulador requiere un entorno de ejecución activo
en Google Colab o Jupyter.

### Interfaz del simulador

![Simulador interactivo](figuras/simulador.png)

### Resultado y trazabilidad de la clasificación

![Resultados del simulador](figuras/resultados.png)


## 8. Archivos de resultados

| Archivo | Contenido |
|---|---|
| salida.csv | Clasificación de las 120 derivaciones |
| metricas.csv | Evaluación comparativa de los clasificadores |
| auditoria_decisiones.csv | Registro y trazabilidad de las decisiones |
| errores_evaluacion.csv | Predicciones incorrectas del conjunto etiquetado |
| figuras/ | Visualizaciones de rendimiento y seguridad |

## 9. Costos y limitaciones

### Costos

No se utilizaron servicios pagados de inferencia.

El costo directo por derivación durante las pruebas
fue de $0, utilizando los recursos gratuitos de Google Colab.


### Limitaciones

- Tamaño reducido del conjunto etiquetado.
- Revisión humana requerida en casos de incertidumbre.
- Sensibilidad a negaciones y variantes lingüísticas.
- Niveles de confianza heurísticos, no calibrados.
- Anonimización basada en patrones, con cobertura limitada.
- Disponibilidad variable de recursos computacionales.
- El análisis gráfico comparativo requiere predicciones
  disponibles de los modelos evaluados.
- Las etiquetas oficiales orientaron los ajustes, por lo
  que las métricas no constituyen una evaluación
  independiente de generalización.
- Ausencia de validación clínica con datos reales.

El componente se desarrolla exclusivamente con datos
ficticios. No constituye una herramienta de diagnóstico
ni reemplaza el criterio profesional.

Toda propuesta requiere validación humana.