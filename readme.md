# Análisis de Eficiencia de Hardware IA

Este proyecto contiene el análisis exploratorio de datos sobre hardware de Inteligencia Artificial, evaluando rendimiento, eficiencia energética y emisiones de CO2.

# Objetivos Principales

Cuantificación: Medir la eficiencia energética de distintos tipos de chips (GPU, TPU, NPU).

Visualización: Identificar tendencias históricas y proyecciones sobre el consumo eléctrico del hardware de IA.

Impacto: Estimar las emisiones de CO₂ basadas en el TDP (Thermal Design Power) y los mix energéticos globales.

## Estructura del Proyecto
├── data/                    # Dataset de entrada (raw data)
│   ├── green_quantum_data_centers_2.csv
│   └── ml_hardware.csv
├── notebooks/               # Notebooks de análisis 
│   └── analisis_completo.ipynb
├── requirements.txt         # Dependencias del entorno de ejecución
├── .gitignore               # Archivos excluidos del control de versiones
└── README.md                # Documentación del proyecto

## Configuración
1. Asegúrate de tener Python instalado.
2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt

Para ejecutar los análisis, se requiere un entorno de Python 3.10 o superior. Se recomienda el uso de un entorno virtual (venv o conda).

Estructura de archivos: Asegúrese de que los archivos CSV mencionados se encuentren en el directorio /data antes de iniciar analisis_completo.ipynb.
   