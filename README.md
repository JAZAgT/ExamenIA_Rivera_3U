# Examen de Tercera Unidad — Inteligencia Artificial (SIS070)

**Tema:** Variantes Transformer (BERT, GPT-2, ViT), Inferencia en CPU y Diagnóstico de Fine-Tuning
**Alumno:** Rivera Cruz, Zahir Jadil — Código: 022101099H
**Docente:** Monzón Condori, Luis Alvaro
**Universidad Andina del Cusco — EPIS**

## Contenido del repositorio

| Archivo / carpeta | Descripción |
|---|---|
| [`notebook/Examen_Unidad3_Transformers_CPU_SIS070.ipynb`](notebook/Examen_Unidad3_Transformers_CPU_SIS070.ipynb) | Cuaderno del examen, **ejecutado realmente en CPU** (sin entrenamiento, según las reglas de la prueba). |
| [`Examen_Unidad3_Transformers_SIS070.docx`](Examen_Unidad3_Transformers_SIS070.docx) | Documento Word original del examen, con las 9 respuestas completadas en los recuadros indicados por el docente. |
| [`Informe_Examen_Unidad3_Transformers_SIS070.docx`](Informe_Examen_Unidad3_Transformers_SIS070.docx) | Informe aparte en formato APA 7 con carátula institucional, capturas de evidencia, y el desarrollo completo de las 9 preguntas. |
| `capturas/` | Capturas reales de Visual Studio Code mostrando la ejecución del cuaderno. |

## Resultados reales obtenidos

**Celda 1 — Identificación:** código `022101099H`, último dígito **9**.

**Celda 2 — Comparación de arquitecturas (AutoConfig):**

| Modelo | Capas | hidden_size | Cabezas | Extra |
|---|---|---|---|---|
| BERT (BETO, `dccuchile/bert-base-spanish-wwm-cased`) | 12 | 768 | 12 | — |
| GPT-2 | 12 | 768 | 12 | — |
| ViT-Base (`google/vit-base-patch16-224`) | 12 | 768 | 12 | img: 224, parche: 16 |

**Celda 3 — Tokenización e inferencia con `prajjwal1/bert-tiny` (CPU, `torch.no_grad()`):**

- Frase asignada (dígito 9 → grupo 7-9): *"El ajuste fino adapta un modelo preentrenado a una tarea específica."*
- Tokens (incluyendo `[CLS]` y `[SEP]`): **27**
- `len(outputs.hidden_states)`: **3**
- `hidden_states[0].shape` y `hidden_states[-1].shape`: **(1, 27, 128)**

### Nota técnica real (no simulada)

Al ejecutar la Celda 3 se encontró una incompatibilidad real entre el repositorio `prajjwal1/bert-tiny` de Hugging Face (antiguo, su `config.json` no declara `model_type`) y la versión reciente de `transformers`, que ya no infiere ese campo automáticamente. Se corrigió agregando explícitamente `"model_type": "bert"` al `config.json` cacheado localmente, tras lo cual la celda se ejecutó sin errores. Este ajuste y su justificación están documentados en el informe (sección 2, "Entorno de Ejecución").

## Respuestas (resumen)

| # | Respuesta |
|---|---|
| 1 | c) 196 parches — (224/16)² = 14² = 196 |
| 2 | b) BERT: atención bidireccional sin máscara causal; GPT-2: máscara causal |
| 3 | d_k = 768 / 12 = 64 |
| 4 | Ver tabla de resultados reales arriba |
| 5 | len = 3 por incluir la capa de embeddings (índice 0) + 2 capas Transformer |
| 6 | a) Indica qué tokens son reales y cuáles son padding |
| 7 | a) Learning rate demasiado alto → catastrophic forgetting |
| 8 | Exp. B: overfitting (train loss 0.06 vs val loss 0.79); el costo de la autoatención escala O(n²) con la longitud de secuencia |
| 9 | Preferible congelar capas / feature extraction sin GPU potente; riesgos: privacidad (memorización/filtrado de datos) y sesgo heredado del modelo base |

El desarrollo completo de cada respuesta, con su justificación, está en [`Informe_Examen_Unidad3_Transformers_SIS070.docx`](Informe_Examen_Unidad3_Transformers_SIS070.docx).
