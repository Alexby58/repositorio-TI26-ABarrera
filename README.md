# repositorio-TI26-ABarrera

**Proyecto Integrador de Machine Learning — Universidad del Valle (Univalle)**  
**Asignatura:** Inteligencia Artificial / Aprendizaje Automático (LI22)  
**Estudiante:** Alex Bryam Barrera Alarcón  
**Escenario Asignado (Fila 13):** Predicción de ventas comerciales y optimización de inventario  
**Dataset:** `retail_store_inventory.csv` (73,100 registros, 15 variables originales)  

---

## Estructura del Repositorio

```text
repositorio-TI26-Barrera/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   └── retail_store_inventory.csv
│   └── processed/
│       └── retail_inventory_processed.csv
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_prepocessing.ipynb
│   ├── 03_supervised_model.ipynb
│   ├── 04_unsupervised_model.ipynb
│   ├── 05_reinforcement_learning.ipynb
│   ├── 06_model_comparison.ipynb
└── docs/
    ├── figures/
    ├── informe_final.pdf
    └── presentacion.pdf
```

## Resumen de Resultados Obtenidos

| Enfoque | Algoritmo | Configuración Óptima / Entorno | Métricas Principales |
| :--- | :--- | :--- | :--- |
| **Aprendizaje Supervisado** | K-Nearest Neighbors (KNN Regressor) | $K = 21$, distancia Euclidiana, pesos por distancia | $R^2 = 0.9192$, $	ext{RMSE} = 30.93$, $	ext{MAE} = 25.38$ |
| **Aprendizaje No Supervisado** | Clustering Jerárquico Aglomerativo | Enlace `ward` (y comparación con `average` $c=0.5648$), $k = 2$ clústeres | Silhouette Score = $0.1434$ (Perfiles de Alta vs. Moderada Rotación) |
| **Aprendizaje por Refuerzo** | Deep Q-Network (DQN) | Simulador de inventario de 60 días, 5 acciones de reposición, 350 episodios | Beneficio Neto: **$72,754.40** (+47.2% vs. Heurística, +395.5% vs. Aleatoria) |

## Instrucciones de Ejecución

1. Clonar el repositorio y compartir acceso con `efrainf.luna@gmail.com`.
2. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Ejecutar los notebooks en orden secuencial del `01_EDA.ipynb` al `06_model_comparison.ipynb`.