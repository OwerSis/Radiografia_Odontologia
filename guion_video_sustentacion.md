# Guion Detallado para el Video de Sustentación (≤ 10 minutos) y Glosario Técnico Completo

**Proyecto:** Clasificación Supervisada de Hallazgos Clínicos en Radiografías Panorámicas Dentales mediante el Proceso KDD  
**Autor(a):** Sheyla Maryori [Apellidos]  
**Curso:** Inteligencia Artificial — Escuela Profesional de Odontología, Universidad Nacional del Altiplano  
**Duración objetivo:** **8 minutos 30 segundos a 9 minutos** *(margen seguro por debajo del límite estricto de 10 minutos)*.

---

## 0. Checklist Rápido Antes de Grabar

1. **Pestañas / ventanas abiertas en tu computadora:**
   - El informe compilado: `informe_clasificacion_radiografias.pdf`
   - El notebook ejecutado: `Clasificacion_Radiografias_KDD.ipynb` (en Jupyter / VS Code / Google Colab)
   - El explorador de archivos mostrando las carpetas `recortes/` (con las 4 subcarpetas de clases) e `imagenes/`
2. **Regla de oro de la rúbrica (4 puntos):**
   - **Duración ≤ 10:00 exactos** (si pasas de 10 minutos descuentan 2 puntos).
   - **Audio claro** y voz firme (prueba 10 segundos antes de grabar).
   - **Permisos públicos:** Al subir el video a Google Drive (o YouTube como *No Listado*) y la carpeta de recursos a Drive, configura **"Cualquier persona con el enlace puede ver"**. Pruébalo en una ventana de incógnito antes de pegar los enlaces en la primera página del `.tex` y recompilar el PDF.

---

# PARTE I: GUION MINUTO A MINUTO

## Bloque 1 — Presentación y Problema Clínico (0:00 – 1:00)
**En pantalla:** Página 1 y 2 de `informe_clasificacion_radiografias.pdf` (Título, Resumen e Introducción).

> **Qué decir:**  
> *"Buenos días/tardes, docente y compañeros. Mi nombre es Sheyla Maryori [Apellidos], estudiante de la Escuela Profesional de Odontología de la Universidad Nacional del Altiplano. En este video voy a sustentar mi proyecto de Clasificación Supervisada para el curso de Inteligencia Artificial, titulado 'Clasificación Supervisada de Hallazgos Clínicos en Radiografías Panorámicas Dentales mediante el Proceso KDD'.*
>
> *El problema que abordamos es altamente relevante en nuestra carrera: interpretar radiografías panorámicas toma tiempo y depende mucho de la experiencia visual del clínico. Un sistema de apoyo diagnóstico automático tiene aplicaciones directas en la práctica clínica diaria, en la formación de estudiantes de odontología, en la teleodontología para zonas rurales del altiplano donde faltan especialistas, en auditorías de seguros dentales y en investigación epidemiológica.*
>
> *Nuestro objetivo fue implementar y comparar tres algoritmos obligatorios —Árbol de Decisión, Random Forest y Red Neuronal Artificial— sobre una misma partición 80–20 para clasificar cuatro hallazgos odontológicos: Obturaciones (Fillings), Implantes (Implant), Caries (Cavity) y Dientes Impactados (Impacted Tooth)."*

---

## Bloque 2 — Metodología KDD y Fase 1: Selección (1:00 – 2:10)
**En pantalla:** Figura 1 (`fig1_flujo_kdd.png`), Tabla 1 y Figura 2 (`fig2_muestras_clases.png`) en el PDF o Notebook.

> **Qué decir:**  
> *"Para garantizar un trabajo ordenado y reproducible, seguimos las cinco fases del proceso KDD: Selección, Preprocesamiento, Transformación, Minería de Datos y Evaluación.*
>
> *En la Fase 1 de Selección, partimos de un conjunto de radiografías panorámicas de 512 por 256 píxeles distribuidas originalmente en tres carpetas (`train`, `valid` y `test`) con archivos `_annotations.csv` que contienen las coordenadas rectangulares —o bounding boxes— de cada hallazgo. En total había 1,269 archivos de imagen y 9,283 recuadros anotados.*
>
> *Aquí detectamos un primer reto técnico muy interesante: el dataset original estaba pensado para detección de objetos tipo YOLO, donde una misma radiografía tiene múltiples hallazgos mezclados a la vez, como se ve en la Figura 2. Para convertirlo en un problema limpio de clasificación supervisada compatible con Árboles, Random Forest y Redes Neuronales, trabajamos a nivel de regiones de interés individuales o ROIs."*

---

## Bloque 3 — Fase 2: Preprocesamiento y Limpieza (2:10 – 3:25)
**En pantalla:** Celda de Fase 2 en `Clasificacion_Radiografias_KDD.ipynb` y rápidamente la carpeta `recortes/` con las 4 subcarpetas.

> **Qué decir:**  
> *"En la Fase 2 de Preprocesamiento y Limpieza realizamos una auditoría estricta. Primero verificamos que no existían valores nulos ni coordenadas fuera de rango.*
>
> *Segundo —y este fue un hallazgo crítico— descubrimos que los 1,075 archivos de `train/` correspondían en realidad a solo 461 radiografías únicas, porque el dataset original incluía 614 copias duplicadas por aumentación de datos (radiografías volteadas en espejo horizontal o de cabeza). Si dejábamos esas copias repetidas antes de hacer nuestra partición 80–20, el mismo paciente podría aparecer en entrenamiento y prueba, causando fuga de datos o data leakage. Por eso eliminamos las 614 copias aumentadas y nos quedamos con una sola versión canónica derecha por cada una de las **655 radiografías panorámicas únicas**.*
>
> *Tercero, detectamos y eliminamos 4 cajas delimitadoras corruptas con ancho o alto menor a 5 píxeles —incluso una de altura cero—, obteniendo exactamente **4,666 recortes válidos**. Todos estos 4,666 recortes los guardamos ordenados por clase en la carpeta `recortes/` para respaldo visual."*

---

## Bloque 4 — Fase 3: Transformación, Ingeniería de Características y Partición 80–20 (3:25 – 5:10)
**En pantalla:** Celda de extracción de características en el Notebook, Tabla 2 y 3 del PDF, y Figuras 3, 4, 5 y 6 (`fig3_distribucion_clases.png`, `fig4_violines_variables.png`, `fig5_correlacion.png`, `fig6_pca_espacio.png`).

> **Qué decir:**  
> *"En la Fase 3 de Transformación resolvimos una pregunta clave: ¿cómo lee un Árbol de Decisión o un Random Forest una imagen recortada? En lugar de aplanar píxeles crudos —que pierden significado clínico—, extrajimos para cada uno de los 4,666 recortes un **vector numérico de 45 características radiómicas** agrupadas en 6 bloques, exportado en `dataset_radiografias_features.csv`:*
> 1. *Intensidad y radiopacidad (13 variables): media de gris, percentiles y proporción de píxeles radiopacos y radiolúcidos.*
> 2. *Contraste local y perfil vertical (8 variables): diferencia de brillo respecto al entorno inmediato y entre centro y borde.*
> 3. *Textura GLCM (5 variables): contraste, homogeneidad, energía, correlación y entropía de tonos de gris.*
> 4. *Gradientes de Sobel y orientación de bordes (8 variables): fuerza y dirección de contornos verticales, horizontales e inclinados.*
> 5. *Micro-textura LBP (3 variables) y geometría/ubicación anatómica (8 variables): relación de aspecto y distancia al centro de la arcada.*
>
> *En la Figura 4 vemos que estas variables tienen total sentido odontológico: las caries son oscuras con radiopacidad casi cero; los implantes tienen la mayor radiopacidad y contraste de textura; y los dientes impactados destacan por su relación de aspecto cercana a 1 (inclinados) y su ubicación posterior en la arcada. La Figura 6 con PCA muestra que en 2 dimensiones las clases aún se solapan, lo que anticipa que necesitaremos modelos no lineales.*
>
> *Finalmente, aplicamos la **partición obligatoria 80–20** usando `StratifiedGroupKFold` agrupado por identificador de radiografía: quedaron **3,733 muestras en entrenamiento (80.0 %, 520 radiografías)** y **933 muestras en prueba (20.0 %, 135 radiografías)**, con **cero pacientes compartidos** y proporciones idénticas de clases (Figura 3). Además, aplicamos `StandardScaler` ajustado exclusivamente sobre el entrenamiento para la Red Neuronal."*

---

## Bloque 5 — Fase 4: Minería de Datos — Los 3 Modelos Obligatorios (5:10 – 6:45)
**En pantalla:** Celdas de Fase 4 del Notebook y Figura 7 (`fig7_tuning_modelos.png`).

> **Qué decir:**  
> *"En la Fase 4 de Minería de Datos calibramos los hiperparámetros usando validación cruzada interna de 4 particiones únicamente dentro del 80 % de entrenamiento, sin tocar nunca el conjunto de prueba, como muestra la Figura 7:*
>
> - *Primero, en el **Árbol de Decisión**, comparamos los criterios de impureza **Gini** versus **Entropía** variando la profundidad de 3 a 15. Seleccionamos **Gini** con profundidad máxima 9 y mínimo 8 muestras por hoja (111 hojas en total), porque obtuvo el mejor F1-macro en validación cruzada (0.7671 frente a 0.7627 de Entropía) con menor costo computacional.*
> - *Segundo, en **Random Forest**, evaluamos desde 25 hasta 400 árboles y varias profundidades. Elegimos **300 estimadores**, criterio Gini, profundidad máxima 16, mínimo 2 muestras por hoja y `max_features='sqrt'`. Al promediar 300 árboles diversos mediante bagging, se reduce notablemente la varianza y se controla el sobreajuste.*
> - *Tercero, en la **Red Neuronal Artificial (MLP)**, comparamos distintas arquitecturas ocultas y seleccionamos la topología **45 → 64 → 32 → 4**, con activación **ReLU** en las capas ocultas, **Softmax** en la salida, optimizador **Adam**, regularización L2 ($\alpha = 0.001$) y parada temprana (*early stopping*). Como se observa en el panel derecho de la Figura 7, la pérdida de entropía cruzada bajó suavemente hasta 0.1286 en **50 épocas**, alcanzando un 90 % de exactitud en validación interna sin sobreentrenarse."*

---

## Bloque 6 — Fase 5: Evaluación Comparativa e Interpretación Clínica (6:45 – 8:25)
**En pantalla:** Tabla 5, Tabla 6, Figura 8 (`fig8_matrices_confusion.png`), Figura 9 (`fig9_comparativa_modelos.png`), Figura 10 (`fig10_importancia_variables.png`) y Figura 11 (`fig11_arbol_decision_completo.png`).

> **Qué decir:**  
> *"En la Fase 5 evaluamos los tres modelos sobre las mismas 933 muestras de prueba nunca vistas (Tabla 5 y Figura 9). Los resultados muestran una progresión clarísima:*
> - *El **Árbol de Decisión** alcanzó **84.14 % de exactitud** y **76.81 % de F1-score macro**.*
> - ***Random Forest** dio un salto importante a **88.96 % de exactitud** y **83.38 % de F1-score macro**, logrando además el mejor F1 en Caries (74.14 %).*
> - *La **Red Neuronal MLP** fue claramente el **mejor modelo global**, alcanzando **91.21 % de exactitud**, **89.33 % de precisión macro**, **84.06 % de sensibilidad macro**, **86.41 % de F1-score macro** y **91.04 % de F1-score ponderado**.*
>
> *Además, algo fundamental: la Red Neuronal tuvo la **menor brecha de sobreajuste** entre entrenamiento y prueba (93.57 % vs. 91.21 %, solo 2.36 puntos de diferencia), mientras Random Forest tuvo una brecha de 10.10 puntos.*
>
> *En las matrices de confusión de la Figura 8 vemos que la Red Neuronal clasifica correctamente el 95.7 % de las obturaciones, el 88.2 % de los dientes impactados (con F1 de 90.0 %) y el 86.1 % de los implantes. Los principales errores ocurren entre caries y obturaciones, debido a lesiones pequeñas o con bajo contraste. Como prueba clínica adicional, verificamos que al aplicar pesos balanceados al MLP, la sensibilidad en caries sube de 66.1 % a **82.3 %** y en dientes impactados a **90.2 %**, útil si se busca un modo de tamizaje preventivo.*
>
> *Finalmente, en la Figura 10 vemos el Top 15 de características más discriminativas según Random Forest: la razón de bordes verticales/horizontales (`7.97 %`), la orientación de contornos (`7.43 %`), la proporción muy radiopaca (`7.23 %`) y el contraste centro–borde (`6.68 %`). Y en la Figura 11 presentamos el **Árbol de Decisión completo (criterio Gini, profundidad 9 y 111 hojas)** con todas sus ramas, donde ya desde los niveles superiores la regla `pct_muy_radiopaco <= 0.019` aísla un nodo con 95.9 % de pureza para Caries."*

---

## Bloque 7 — Conclusiones y Cierre (8:25 – 9:00)
**En pantalla:** Sección 4 (Conclusión) y volver brevemente a la Página 1 con los enlaces públicos.

> **Qué decir:**  
> *"En conclusión, demostramos que siguiendo rigurosamente el flujo KDD —eliminando duplicados para evitar fuga de datos, extrayendo 45 características radiómicas interpretables y evaluando sobre una partición 80–20 estricta— es posible clasificar hallazgos en radiografías panorámicas con más de 91 % de exactitud.*
>
> *El modelo más adecuado para este problema es la **Red Neuronal MLP (45–64–32–4)** por su precisión superior y su excelente generalización, complementada por Random Forest cuando se requiere inspeccionar la importancia de variables.*
>
> *Todo el código en Jupyter Notebook, el dataset tabular, las imágenes de resultados y los recortes se encuentran en la carpeta pública de Google Drive enlazada en la primera página del informe. Muchas gracias por su atención."*

---

# PARTE II: GLOSARIO DETALLADO DE TODOS LOS TÉRMINOS TÉCNICOS USADOS

Usa esta sección para estudiar antes de grabar y responder cualquier pregunta con total seguridad.

---

### A. Conceptos Generales y Metodología

1. **Clasificación Supervisada (Multiclase)**
   - **Qué es:** Es una rama del aprendizaje automático donde el algoritmo aprende a asignar una categoría (etiqueta) a cada ejemplo porque durante el entrenamiento se le muestran miles de ejemplos ya etiquetados por un experto. Es *multiclase* porque hay más de dos categorías posibles (aquí 4: `Fillings`, `Implant`, `Cavity`, `Impacted Tooth`).
   - **En nuestro proyecto:** Le damos al modelo 3,733 recortes con su etiqueta correcta para que aprenda patrones, y luego le pedimos que adivine la etiqueta de 933 recortes nuevos.

2. **Proceso KDD (*Knowledge Discovery in Databases*)**
   - **Qué es:** Metodología científica estándar (Fayyad et al., 1996) para extraer conocimiento útil a partir de datos crudos en **5 fases ordenadas**:
     1. *Selección:* elegir y comprender las fuentes de datos.
     2. *Preprocesamiento / Limpieza:* corregir errores, nulos, duplicados y ruido.
     3. *Transformación:* convertir los datos al formato numérico y escala adecuados para modelar.
     4. *Minería de Datos:* entrenar y ajustar los algoritmos (Árbol, Random Forest, Red Neuronal).
     5. *Interpretación y Evaluación:* medir el desempeño en datos nuevos y traducir los números a conclusiones clínicas.

3. **Detección de Objetos vs. Clasificación de Imágenes**
   - **Detección de objetos (YOLO / SSD):** busca *dónde* están varios objetos dentro de una foto grande y dibuja cajas alrededor de cada uno.
   - **Clasificación supervisada:** recibe un solo elemento (un recorte o una fila de tabla) y decide a *qué clase pertenece*.
   - **Por qué importa decirlo:** El dataset original venía con cajas para detección de objetos; nosotros recortamos cada caja para convertirlo en un problema de clasificación supervisada compatible con los 3 modelos obligatorios.

---

### B. Limpieza, Imágenes y Características Radiómicas

4. **ROI (*Region of Interest* / Región de Interés) y *Bounding Box***
   - ***Bounding Box* (caja delimitadora):** rectángulo definido por cuatro coordenadas `(xmin, ymin, xmax, ymax)` en píxeles que encierra un hallazgo dentro de la radiografía.
   - **ROI:** es la imagen pequeña que resulta de recortar exactamente ese rectángulo. En nuestro proyecto generamos **4,666 ROIs** guardadas en `recortes/`.

5. **Aumentación de Datos (*Data Augmentation*)**
   - **Qué es:** Técnica que genera copias artificiales de imágenes (por ejemplo, volteándolas en espejo o de cabeza) para tener más fotos al entrenar redes convolucionales.
   - **Por qué eliminamos las 614 copias de `train/`:** Porque ya venían pre-generadas en `train/`. Si hubiéramos mezclado todo para hacer nuestra propia partición 80–20, la misma radiografía original habría quedado en entrenamiento y su copia en espejo en prueba.

6. **Fuga de Datos (*Data Leakage*)**
   - **Qué es:** Ocurre cuando información del conjunto de prueba se "cuela" accidentalmente en el entrenamiento. Es como estudiar exactamente con las preguntas y respuestas del examen final: sacas una nota artificialmente alta, pero en la realidad con pacientes nuevos el modelo falla.
   - **Cómo la evitamos en 3 niveles:**
     1. Eliminando las 614 copias aumentadas.
     2. Agrupando la partición 80–20 por paciente (`base_id`), de modo que ningún paciente esté en ambos conjuntos (solapamiento = 0).
     3. Ajustando el escalador (`StandardScaler`) y la validación cruzada **solo** sobre el 80 % de entrenamiento.

7. **Radiopacidad y Radiolucidez (Escala de Grises `0–255`)**
   - En una imagen digital en escala de grises, cada píxel es un número del `0` (negro absoluto) al `255` (blanco absoluto).
   - **Radiopaco (valores altos, cercanos a 255 / blanco):** estructuras densas que bloquean los rayos X (metal de **implantes**, amalgamas/resinas de **obturaciones**, esmalte denso).
   - **Radiolúcido (valores bajos, cercanos a 0 / oscuro):** tejidos blandos, aire o zonas desmineralizadas donde pasan fácilmente los rayos X (**caries**).

8. **Vector de Características Radiómicas (Ingeniería de Variables)**
   - **Qué es:** Es una fila ordenada de números (en nuestro caso, **45 números**) que resume las propiedades físicas, visuales y geométricas de una imagen médica.
   - **Por qué es mejor que usar píxeles crudos:** Los píxeles crudos cambian si el diente se mueve un poco y no tienen significado clínico; las variables radiómicas sí son interpretables para un odontólogo.

9. **Estadísticos de Intensidad (Percentiles, IQR, Asimetría y Curtosis)**
   - **Percentiles (`P10, P25, P75, P90`):** valores que dividen los brillos de los píxeles ordenados (por ejemplo, `P90` indica qué tan brillantes son el 10 % de píxeles más blancos del recorte).
   - **IQR (Rango Intercuartílico = `P75 − P25`):** mide la dispersión central de tonos de gris sin afectarse por píxeles extremos.
   - **Asimetría (*Skewness*):** indica si la distribución de grises se inclina hacia tonos claros o hacia tonos oscuros.
   - **Curtosis:** mide si los valores de gris están muy concentrados en un pico estrecho o muy repartidos.

10. **Contraste Local y Puntaje Z respecto al Entorno (`contraste_entorno`, `zscore_entorno`)**
    - **Qué es:** Compara el brillo promedio del recorte dental contra un marco de 10 píxeles alrededor (el hueso o diente vecino).
    - **Por qué sirve:** Aunque una radiografía entera haya salido más oscura o más clara que otra, un implante siempre será mucho más blanco *que su entorno inmediato*, y una caries más oscura *que su entorno*.

11. **GLCM (*Gray-Level Co-occurrence Matrix* / Matriz de Co-ocurrencia de Niveles de Gris)**
    - **Qué es:** Herramienta clásica de análisis de textura (Haralick et al., 1973) que cuenta con qué frecuencia un píxel de tono de gris $i$ aparece al lado de un píxel de tono de gris $j$. De ella sacamos 5 medidas:
      - **Contraste GLCM:** qué tan bruscos son los saltos entre claros y oscuros (alto en implantes).
      - **Homogeneidad:** qué tan suaves y parecidos son los píxeles vecinos.
      - **Energía:** mide uniformidad / repetición de patrones.
      - **Correlación:** qué tan predecible es un tono de gris a partir de su vecino.
      - **Entropía GLCM:** qué tan compleja o desordenada es la textura de la imagen.

12. **Gradientes de Sobel y Orientación de Bordes (`grad_media`, `ori_0`, `ori_90`, `razon_bordes_vh`)**
    - **Gradiente de Sobel:** filtro matemático que calcula cuánto cambia el brillo en dirección horizontal ($G_x$) y vertical ($G_y$) para detectar los contornos o bordes de un objeto.
    - **Orientación de bordes (`0°, 45°, 90°, 135°`) y `razon_bordes_vh`:** indica si en el recorte predominan bordes verticales u horizontales/inclinados. Resultó ser la **variable #1 más importante del proyecto (7.97 %)** porque separa dientes/implantes verticales de piezas impactadas inclinadas y bordes horizontales de restauraciones.

13. **LBP (*Local Binary Patterns* / Patrones Binarios Locales)**
    - **Qué es:** Descriptor de micro-textura (Ojala et al., 2002) que compara cada píxel central con sus 8 píxeles vecinos (asignando `1` si el vecino es más claro y `0` si es más oscuro), formando un código binario de 8 bits. Detecta superficies lisas metálicas (`lbp_pct_plano`) frente a hueso esponjoso rugoso.

14. **Geometría y Ubicación Anatómica (`relacion_aspecto`, `dist_centro_x`)**
    - **Relación de aspecto (`ancho / alto`):** si es pequeña (~0.4), el recorte es alto y delgado (típico de un implante o diente vertical); si es cercana a `1.0` o mayor, el recorte es ancho o cuadrado (típico de un diente impactado inclinado u horizontal).
    - **Distancia horizontal al centro (`dist_centro_x`):** qué tan lejos está la pieza de la línea media facial; los dientes impactados suelen ser terceros molares en los extremos posteriores de la arcada.

---

### C. Partición, Escalamiento y Validación

15. **Partición 80–20 Estratificada y Agrupada (`StratifiedGroupKFold`)**
    - **80–20:** 80 % de los datos se usan para entrenar los modelos y 20 % se reservan intactos para medir qué tan bien predicen en casos nuevos.
    - **Estratificada:** garantiza que el 80 % y el 20 % tengan exactamente el mismo porcentaje de cada una de las 4 clases (p. ej. ~6.7 % de Caries en ambos).
    - **Agrupada por paciente (`base_id`):** obliga a que todos los dientes que provienen de la misma radiografía vayan juntos o a entrenamiento o a prueba, jamás divididos.

16. **Estandarización Z-score (`StandardScaler`)**
    - **Fórmula:** $z = \frac{x - \mu}{\sigma}$ (a cada dato se le resta su media y se divide entre su desviación estándar), dejando todas las variables con media `0` y desviación `1`.
    - **Por qué es obligatoria para la Red Neuronal:** Porque `media_gris` va de `0` a `255` mientras `pct_radiopaco` va de `0` a `1`. Sin estandarizar, las variables grandes dominarían los pesos de la Red Neuronal y el optimizador Adam no convergiría bien. (En Árboles y Random Forest no afecta porque solo buscan umbrales de corte).

17. **PCA (*Principal Component Analysis* / Análisis de Componentes Principales)**
    - **Qué es:** Técnica estadística que comprime nuestras 45 variables en solo 2 ejes nuevos (`PC1` y `PC2`) que resumen la mayor cantidad posible de información (en nuestro caso, 40.06 % de la varianza) para poder **graficar** el dataset en un plano 2D (Figura 6).

18. **Validación Cruzada Interna (CV 4-fold) e Hiperparámetros**
    - **Hiperparámetros:** son los ajustes que elige el investigador *antes* de entrenar (ej. profundidad del árbol, número de árboles del bosque, cuántas neuronas tiene la red).
    - **Validación cruzada interna (4-fold):** divide el 80 % de entrenamiento en 4 bloques temporales; entrena con 3 y valida en 1, rotando 4 veces. Sirve para escoger los mejores hiperparámetros **sin hacer trampa mirando el 20 % de prueba**.

19. **Desbalanceo de Clases y Ponderación (`sample_weight='balanced'`)**
    - **Desbalanceo:** ocurre cuando una clase es mucho más frecuente que otras (aquí 65.5 % Obturaciones vs. 5.4 % Dientes Impactados).
    - **Ponderación balanceada:** le dice al algoritmo que equivocarse en una clase rara (como Caries) "cuesta más" que equivocarse en una clase común, aumentando la sensibilidad (*Recall*) en patologías minoritarias.

---

### D. Los Tres Modelos Obligatorios

20. **Árbol de Decisión (`DecisionTreeClassifier`)**
    - **Cómo funciona:** Aprende un conjunto de preguntas consecutivas de "sí / no" (ej. *¿`razon_bordes_vh <= 2.36`?*) que van dividiendo los datos hasta llegar a las **hojas** finales donde asigna una clase.
    - **Índice de Gini:** mide la "impureza" de un nodo ($G = 1 - \sum p_c^2$). Vale `0` cuando todas las muestras del nodo son de la misma clase (nodo puro). El árbol elige los cortes que más reducen Gini.
    - **Entropía de Shannon:** mide el desorden o incertidumbre ($H = -\sum p_c \log_2 p_c$). Es conceptualmente muy similar a Gini; en nuestra validación cruzada Gini fue ligeramente superior (0.7671 vs. 0.7627) y más rápido.
    - **`max_depth` (profundidad máxima = 9) y `min_samples_leaf` (8):** límites de poda para evitar que el árbol memorice cada ejemplo individual y sufra sobreajuste.

21. **Sobreajuste (*Overfitting*) vs. Generalización**
    - **Sobreajuste:** cuando un modelo memoriza los datos de entrenamiento (saca casi 100 % en train) pero falla al ver radiografías nuevas (baja mucho en test).
    - **Generalización:** capacidad de mantener un alto rendimiento en datos nunca vistos. Medimos esto con la **brecha Train–Test** (en nuestro proyecto, la Red Neuronal tuvo la menor brecha: solo `+2.36 %`).

22. **Random Forest (`RandomForestClassifier`)**
    - **Qué es:** Un "bosque" (ensamble) que entrena muchos árboles de decisión independientes (en nuestro caso, **300 árboles**) y decide la clase final por **votación mayoritaria**.
    - ***Bagging* (*Bootstrap Aggregating*):** cada árbol se entrena con una muestra aleatoria diferente (con reemplazo) del conjunto de entrenamiento.
    - **`max_features='sqrt'`:** en cada pregunta, cada árbol solo puede mirar $\sqrt{45} \approx 6$ características al azar. Eso hace que los 300 árboles sean diversos entre sí, reduciendo drásticamente los errores por varianza.
    - **Importancia de variables (*Feature Importance*):** mide cuánto contribuyó en promedio cada característica a reducir la impureza Gini a lo largo de los 300 árboles.

23. **Red Neuronal Artificial — Perceptrón Multicapa (`MLPClassifier`)**
    - **Qué es:** Modelo inspirado en neuronas biológicas organizado en capas conectadas por pesos matemáticos ajustables. Nuestra arquitectura **`45 → 64 → 32 → 4`** significa:
      - *Capa de entrada:* 45 valores (las 45 características radiómicas).
      - *Capa oculta 1:* 64 neuronas que combinan variables para detectar patrones intermedios.
      - *Capa oculta 2:* 32 neuronas que combinan esos patrones en conceptos más complejos.
      - *Capa de salida:* 4 neuronas (una por cada clase dental).
    - **Función de activación ReLU ($f(z) = \max(0, z)$):** introduce no linealidad en las capas ocultas (deja pasar valores positivos y apaga negativos), permitiendo aprender fronteras curvas complejas.
    - **Función Softmax (en la capa de salida):** convierte las salidas numéricas finales en **probabilidades que suman 100 %** entre las 4 clases.
    - **Entropía Cruzada (*Cross-Entropy Loss*):** función de error que mide qué tan lejos están las probabilidades predichas de la respuesta real (a menor pérdida, mejor aprende; bajó de 1.43 a 0.1286).
    - **Optimizador Adam:** algoritmo moderno que ajusta los pesos de las neuronas paso a paso de forma adaptativa para bajar el error rápidamente.
    - **Regularización $L_2$ (`alpha = 0.001`):** penaliza pesos demasiado grandes para prevenir sobreajuste.
    - **Épocas y Parada Temprana (*Early Stopping*):** una *época* es una pasada completa por todos los datos de entrenamiento. *Early stopping* detiene el entrenamiento automáticamente cuando la red deja de mejorar en un pequeño bloque de validación interna (se detuvo de forma óptima en **50 épocas**).

---

### E. Métricas de Evaluación

24. **Matriz de Confusión**
    - **Qué es:** Tabla cuadrada (aquí de $4 \times 4$) donde las **filas** son la clase real (diagnóstico verdadero) y las **columnas** son lo que predijo el modelo.
    - **Cómo se lee:** La **diagonal principal** muestra los aciertos; todo lo que está fuera de la diagonal muestra exactamente *con qué clase se confundió* el modelo (por ejemplo, cuántos implantes confundió con obturaciones).

25. **Exactitud (*Accuracy*)**
    - **Qué mide:** Porcentaje total de predicciones correctas sobre el total de 933 pruebas ($\text{Aciertos} / 933$).
    - **Cuidado:** Cuando hay clases desbalanceadas (65 % Obturaciones), la exactitud sola puede ser engañosa si el modelo ignorara las caries. Por eso se complementa con Precision, Recall y F1-macro.

26. **Precisión (*Precision*)**
    - **Qué mide:** De todas las veces que el modelo dijo *"esto es una Caries"*, ¿qué porcentaje **realmente** era una Caries? ($\frac{TP}{TP + FP}$). Controla las **falsas alarmas** (falsos positivos).

27. **Sensibilidad (*Recall*)**
    - **Qué mide:** De todas las Caries que **realmente existían** en el conjunto de prueba, ¿qué porcentaje logró detectar el modelo? ($\frac{TP}{TP + FN}$).
    - **Importancia en Odontología:** Es crítica en diagnóstico médico, porque un falso negativo significa dejar pasar una patología sin tratar.

28. **Puntaje F1 (*F1-score*) — Macro vs. Ponderado (*Weighted*)**
    - ***F1-score*:** es la media armónica entre *Precision* y *Recall* ($2 \cdot \frac{P \cdot R}{P + R}$). Solo es alto cuando **ambas** métricas son altas a la vez.
    - **Promedio Macro:** promedia el F1 de las 4 clases dándoles **exactamente el mismo peso (25 % a cada una)**, sin importar que Caries tenga menos muestras. Es la métrica más exigente y justa en datasets desbalanceados.
    - **Promedio Ponderado (*Weighted*):** promedia el F1 pesando cada clase según su cantidad de ejemplos reales.
