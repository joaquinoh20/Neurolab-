# NeuroLab Enterprise — Documento de sustentación
Curso PIAD-427 «Machine Learning y Deep Learning» · Semana 11

## 1. Qué se pidió y cómo se resolvió

| Requisito del encargo | Decisión de diseño | Dónde se ve / se prueba |
|---|---|---|
| Red neuronal con **N capas** | La arquitectura es **1 capa de Entrada + N capas ocultas (N ≥ 1) + 1 capa de Salida**. N lo fija el usuario (tope configurable, 20 por defecto). | Diseñador (M04); pruebas «Estructura…» |
| **1 entrada y 1 salida** | La Entrada y la Salida son capas fijas, únicas, que no se pueden borrar ni duplicar. En el lienzo (3D y 2D) siempre se dibuja **1 nodo de Entrada y 1 nodo de Salida**; el número real de variables/neuronas se indica en la etiqueta. Solo se editan sus propiedades (variables de entrada; neuronas y activación de salida). | Diseñador; `validateArch` |
| **Sin base de datos** | Cada entidad es una tabla CSV. Los datos viven en memoria/localStorage y se exportan/importan como CSV. No hay servidor ni SQL. | Configuración → Importar/Exportar; prueba «Almacén: ida y vuelta» |
| **Sistema web** | Un solo `index.html` (JavaScript sin framework). TensorFlow.js 4.22.0 entrena; three.js r128 dibuja en 3D. | Despliegue en Vercel (`vercel.json`) |
| **Redes en 3D** | Animación de retropropagación (pulso de la Entrada hacia la Salida) en 2D y 3D. Vista 3D (neuronas y bloques) con giro, zoom y color por pesos; vista 2D SVG de respaldo. Fases del proyecto como escalera 3D. | Diseñador, Entrenamientos, Evaluación, Inicio |
| **Login** `joaquinoh20` | Ingreso con usuario y contraseña. Solo se guarda un hash PBKDF2-SHA256 (100 000 iteraciones) con sal; la contraseña no aparece en ningún archivo. | Prueba «Credenciales…» |
| **Importar CSV desde Configuración** | Sección Configuración con 5 pestañas: Importar CSV, Exportar CSV, Límites, Apariencia (tema claro / oscuro / automático) y Mi cuenta. | Pruebas «Importación…» |
| **Cascada / semicascada** | Ver §4. | Pruebas «Cascada…» |
| **Detalle de capas fácil de ver** | Tabla de detalle por capa (rol, forma, parámetros, activación) con la capa seleccionada resaltada en la lista, en el lienzo 3D/2D y en la tabla. | Diseñador |
| **Costo por capa** | Cada capa que se agrega aumenta el costo, visible al instante: parámetros, capas, operaciones por muestra y memoria de pesos, cada uno contra su límite configurado (barra verde/ámbar/roja), más una columna de parámetros acumulados por capa. Si se supera un límite se avisa y el entrenamiento lo rechaza (422); la cantidad de capas ocultas se limita en el propio diseñador. | Diseñador → Detalle de capas |
| **Quitar «Sistema» de Administración** | Administración queda con Usuarios y roles, Auditoría y Pruebas. La retención pasó a Configuración → Límites. | Administración |
| **Quitar las guías** | Se eliminaron subtítulos, textos de ayuda, ejemplos guiados y avisos de bienvenida. Se mantienen errores de validación, estados y el módulo conceptual M03 «Fundamentos neuronales». | Toda la interfaz |

## 2. Modelo de datos (11 tablas CSV)
`users`, `projects`, `project_members`, `datasets`, `architectures`, `training_jobs`, `training_metrics`, `model_versions`, `audit_events`, `settings`, `objects`.
- Relaciones por identificadores (`project_id`, `created_by`, `dataset_id`, `architecture_id`, `job_id`).
- Al importar se valida el encabezado de cada tabla, las referencias entre tablas y que exista **al menos un administrador activo con usuario, hash y sal**.
- Las arquitecturas guardan `config_json`: `input` (forma), `layers` (ocultas) y `out`; GAN usa `generator`/`discriminator`.

## 3. Servicios (API interna `svc.*`)
Cada función se registra con método y ruta REST equivalente (por ejemplo `POST /api/v1/projects/{id}/training-jobs`), de modo que migrar a un backend real (FastAPI) conserva el contrato. Códigos usados: 401 (credenciales), 403 (permisos), 409 (estado/trazabilidad), 422 (validación), 429 (límite de tasa o bloqueo).

## 4. Lógica en semicascada
Fases y dependencias:

```
Proyecto → ( Datos ∥ Arquitectura ) → Entrenamiento → Evaluación → ( Modelo ∥ Reporte )
```
- Una fase se abre cuando se cumple lo que necesita de la anterior (p. ej. Entrenamiento exige un dataset y una arquitectura Feedforward; Evaluación/Modelo/Reporte exigen un entrenamiento terminado).
- «Semi» porque: (a) Datos y Arquitectura, y Modelo y Reporte, avanzan **en paralelo**; (b) las fases completadas se pueden **reabrir** para iterar.
- Estados por fase: completada, siguiente, disponible, bloqueada. Una fase bloqueada muestra qué falta y lleva al módulo que lo resuelve.
- Regla de negocio adicional: un modelo no pasa a «revisado» sin conclusiones escritas en Evaluación (409).

## 5. Seguridad y límites
- Roles por proyecto (propietario, editor, lector) y rol global (administrador). Acceso a proyectos ajenos → 403 y queda auditado.
- Bloqueo de 60 s tras 5 intentos fallidos de ingreso. Límite de 6 entrenamientos por minuto por usuario. Tope de épocas, parámetros, capas, filas y tamaño de archivo configurables.
- Auditoría de eventos relevantes (ingreso, creación, cambios de estado, importaciones).
- **Limitación honesta:** como no hay servidor, estos controles se aplican en el navegador. Demuestran el diseño, no sustituyen seguridad de servidor.

## 6. Entrenamiento y evaluación
- Familias: Feedforward (entrena con TF.js), RNN/CNN/GAN (se diseñan, validan y se exporta su código Keras).
- Compatibilidad red–dataset: la entrada debe igualar las variables del CSV; la salida igualar el número de clases (o 1 neurona si son 2 clases).
- Curvas de pérdida/exactitud, matriz de confusión, comparación de ejecuciones, versiones de modelo inmutables.
- El código Keras exportado sirve en VS Code, Visual Studio o Azure ML.

## 7. Evidencia de pruebas
El sistema trae 31 pruebas automáticas (Administración → Pruebas), ejecutadas sobre una copia de los datos de ejemplo sin tocar los del usuario. Última ejecución: **31 de 31 pasan**.
Cubren: validación de arquitecturas por familia, estados, permisos, CSV, seguridad, límites, trazabilidad, ida y vuelta de CSV, acceso, credenciales con hash, cascada (5) y estructura 1 Entrada + N + 1 Salida (3).
Además se verificó con navegador automatizado: ingreso, importación, exportación, creación de usuarios, cambio de contraseña, ruta en cascada, diseñador y ancho móvil de 390 px sin desborde.

## 8. Límites conocidos
- En el entorno de desarrollo no hubo acceso a internet, así que **el entrenamiento real con TensorFlow.js y el render WebGL real de three.js no se pudieron ejecutar ahí**; se probó la lógica con un three.js simulado. Conviene una primera corrida en el navegador con internet.
- El entrenamiento corre en el hilo principal del navegador (la interfaz puede sentirse pesada con redes grandes).
- No se exporta PDF: los reportes salen como CSV y el modelo como archivo JSON con pesos y código Keras.
