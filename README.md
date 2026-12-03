# Análisis de actimetría: perfil de actividad diaria en pacientes con Trastorno Límite de la Personalidad (TLP)

Procesamiento de registros de actimetría de ~2 semanas para describir el **patrón de actividad a lo largo del día** y compararlo **antes y después de una intervención terapéutica**. Proyecto realizado en el Instituto Nacional de Psiquiatría.

> ⚠️ **Los datos de este repositorio son un ejemplo** Se eliminaron y modificaron datos por confidencialidad.

![Perfil de actividad pre vs post](../Figures/actividad_pre_vs_post.png)

## Objetivo

Obtener, para cada participante, el perfil promedio de actividad en 24 horas antes y después de la terapia, de forma que los días con distinta intensidad total sean comparables.

## Datos

- **Fuente original:** actimetría de muñeca, actividad registrada cada minuto durante ~2 semanas, en dos momentos (pre y post terapia).
- **En este repositorio:** dos archivos Excel (`Data/`) con la actividad pre y post. 
- **Días válidos:** se seleccionaron revisando actogramas; solo se usan los días con registro completo de 24 h.

## Métodos

1. Selección de días válidos (revisión de actogramas).
2. Máximo de actividad de cada día.
3. Porcentaje de actividad de cada minuto respecto al máximo de su día.
4. Promedio de esos porcentajes entre los días válidos (1440 valores por participante).
5. Gráfica del cambio de porcentaje de actividad a lo largo del día, para pre y post.

**Herramientas:** Python (pandas, NumPy, Matplotlib), Jupyter.

## Estructura del repositorio

```
├── notebooks/
│   └── Participante01.ipynb   
├── data/
│   ├── README.md                                   
│   ├── Excels_ActimetrìaTLP_Participante01Pre.xlsx       
│   └── Excels_ActimetrìaTLP_Participante01Post.xlsx      
├── Figures/                                        
└── requirements.txt
```

El mismo procedimiento se aplicó a cada participante del estudio; aquí se muestra uno como ejemplo.

## Cómo reproducirlo

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Participante01.ipynb
```



## Autor

**Eder Raziel Sánchez Calderón** · [www.linkedin.com/in/eder-raziel-sánchez-calderon-832417186]
