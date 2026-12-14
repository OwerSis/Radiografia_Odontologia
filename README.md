# Clasificación Supervisada de Hallazgos Clínicos en Radiografías Panorámicas Dentales (Proceso KDD)

**Universidad Nacional del Altiplano — Escuela Profesional de Odontología**  
**Curso:** Inteligencia Artificial  
**Autor(a):** Zheyla Maryori Mamani CHoque


---

## Descripción del Proyecto

Este repositorio contiene el flujo completo de **Minería de Datos bajo la metodología KDD (*Knowledge Discovery in Databases*)** aplicado a la clasificación supervisada de cuatro hallazgos odontológicos en radiografías panorámicas dentales:
- **`Fillings`** (Obturaciones / curaciones): 3,054 recortes
- **`Implant`** (Implantes dentales): 1,045 recortes
- **`Cavity`** (Caries): 313 recortes
- **`Impacted Tooth`** (Diente impactado / retenido): 254 recortes

A partir de 1,269 imágenes panorámicas crudas (`train/`, `valid/`, `test/`), el preprocesamiento eliminó **614 copias aumentadas** (previniendo fuga de datos entre pacientes) y **4 cajas delimitadoras degeneradas**, consolidando **655 radiografías panorámicas únicas** y **4,666 regiones de interés (ROIs) válidas**. Cada ROI fue transformado en un vector de **45 características radiómicas** (intensidad/radiopacidad, contraste local, textura GLCM, gradientes Sobel, micro-textura LBP y geometría anatómica) y evaluado sobre una partición estricta **80–20 estratificada y agrupada por paciente** (`StratifiedGroupKFold`, 3,733 entrenamiento / 933 prueba, **0 pacientes compartidos**).

---

## Resultados Comparativos (Conjunto de Prueba 20 %, n = 933)

| Modelo | Acc. Train | **Acc. Test** | Precision (Macro) | Recall (Macro) | **F1 (Macro)** | **F1 (Weighted)** |
|---|---:|---:|---:|---:|---:|---:|
| Árbol de Decisión (Gini, `max_depth=9`) | 91.03 % | 84.14 % | 78.27 % | 75.60 % | 76.81 % | 83.97 % |
| Random Forest (300 árboles, `max_depth=16`) | 99.06 % | 88.96 % | 86.92 % | 80.42 % | 83.38 % | 88.73 % |
| **Red Neuronal MLP (`45–64–32–4`, ReLU, Adam)** | **93.57 %** | **91.21 %** | **89.33 %** | **84.06 %** | **86.41 %** | **91.04 %** |

---

## Estructura del Repositorio

- `Clasificacion_Radiografias_KDD.ipynb` — Notebook completo y ejecutado con las 5 fases KDD.
- `dataset_radiografias_features.csv` — Dataset tabular generado (`4,666 × 45` características radiómicas + clase).
- `informe_clasificacion_radiografias.tex` / `.pdf` — Informe académico en LaTeX y PDF compilado.
- `presentacion_sustentacion.html` — Diapositivas interactivas en HTML para el video de sustentación (abrir en cualquier navegador; soporta teclado `←`/`→`, notas `[N]`, temporizador 10 min y zoom interactivo en las figuras).
- `guion_video_sustentacion.md` — Guion minuto a minuto (≤ 10 min) y glosario detallado de términos técnicos.
- `imagenes/` — Las 11 figuras de resultados en alta resolución (incluyendo `fig10_importancia_variables.png` y el árbol completo `fig11_arbol_decision_completo.png`).
- `recortes/` — Los 4,666 recortes individuales (ROIs) organizados en subcarpetas por clase.
- `train/`, `valid/`, `test/` — Radiografías panorámicas originales y archivos `_annotations.csv`.
- `resultados_resumen.json` — Exportación exacta de métricas y matrices de confusión.
