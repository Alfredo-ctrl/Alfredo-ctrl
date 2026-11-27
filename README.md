# Alfredo Ramos Olivan

Estudiante de Ingeniería en IA (ICE, 2025–2028), en Juárez, Nuevo León. Me interesa la visión por computador y el machine learning aplicado a problemas reales: inspección de piezas, inventario en tienda, riesgo de crédito.

Tengo 32 repositorios públicos (verificado el 27 de noviembre de 2026, incluyendo este perfil). Abajo están los 4 proyectos que mejor muestran mi trabajo; el resto está en [github.com/Alfredo-ctrl?tab=repositories](https://github.com/Alfredo-ctrl?tab=repositories).

- LinkedIn: [linkedin.com/in/alfredo-ramos-olivan-07751a3a5](https://linkedin.com/in/alfredo-ramos-olivan-07751a3a5)
- Email: [alfredooliva765498@gmail.com](mailto:alfredooliva765498@gmail.com)
- GitHub: [github.com/Alfredo-ctrl](https://github.com/Alfredo-ctrl)

## Proyectos destacados

### inspeccion-industrial

Detección de defectos en piezas fundidas (impellers de bombas sumergibles). El problema: la inspección manual es lenta, y un falso negativo — dejar pasar una pieza fisurada — sale caro.

Qué hice: un pipeline en TensorFlow/Keras que evalúa 5 arquitecturas en progresión, de un MLP a una CNN propia y a fine-tuning de MobileNetV2 preentrenado en ImageNet (últimas 30 capas descongeladas, lr 1e-4), sobre el dataset de fundición de Kaggle (6,633 imágenes de entrenamiento, 715 de prueba). Incluye curvas de entrenamiento, matrices de confusión y una UI en Streamlit.

Límite: las cifras de precisión que publicaba antes no tenían un reporte de evaluación enlazado, así que las quité hasta tenerlo.

### peoyecto-retail

Inventario de anaqueles en tienda con visión por computador (proyecto de Samsung Innovation Campus, Equipo Bisontitos). Usa YOLOv8 preentrenado en COCO con un mapeo manual de clases COCO a productos de retail mexicano, API en FastAPI y un gemelo 3D en Three.js con datos reales de detección.

El repo se llama `peoyecto-retail` por un typo; pendiente renombrarlo a `proyecto-retail` (GitHub redirige el nombre viejo).

Límite: el detector es un modelo preentrenado, no entrenado en productos de la tienda. Las métricas de precisión y FPS que publicaba antes se retiraron porque no eran reproducibles.

### defect-vision-studio

Prototipo para inspeccionar piezas: clasifica OK/defectuosa y muestra dónde con un heatmap. Hoy el clasificador es una heurística de luminancia y varianza (sin modelo entrenado) y el heatmap es un blob gaussiano sobre el punto más oscuro, no Grad-CAM.

La UI web, el CLI y la API en FastAPI son trabajo real. El siguiente paso es entrenar un clasificador de verdad y ahí sí implementar Grad-CAM.

### ia-oculta

CLI en Node que detecta prompt injections ocultas, caracteres zero-width y payloads adversos en texto. Es el único repo con tests (3, y pasan).

## Lo que uso

Lo que mis repos demuestran, no una lista de deseos:

- **Python:** PyTorch, TensorFlow/Keras, scikit-learn, OpenCV, FastAPI
- **JavaScript:** Node.js, Three.js
- **Herramientas:** Git, Docker, Linux

## Otros proyectos

- [credit-risk-ml-pipeline](https://github.com/Alfredo-ctrl/credit-risk-ml-pipeline) — scoring de riesgo de crédito con scikit-learn (German Credit): preprocesado sin fuga, 4 modelos comparados con validación cruzada estratificada, PCA y K-Means.
- [neural-style-transfer-api](https://github.com/Alfredo-ctrl/neural-style-transfer-api) — transferencia de estilo con VGG19 servida por FastAPI con trabajos asíncronos.
- [vision-document-scanner](https://github.com/Alfredo-ctrl/vision-document-scanner) — escaneo de documentos con OpenCV: bordes Canny y homografía de 4 puntos (CLI).
- [signalforge-ai](https://github.com/Alfredo-ctrl/signalforge-ai) — detección de anomalías en series de tiempo con mediana y MAD; demo web local.
- [clusternebula](https://github.com/Alfredo-ctrl/clusternebula) — k-means en 3D con Three.js sobre archivos CSV.
- [repodoctor](https://github.com/Alfredo-ctrl/repodoctor) — CLI que audita repos: documentación, estructura y secretos.
- [promptframe](https://github.com/Alfredo-ctrl/promptframe) — workbench para armar prompts con estructura fija.
- [flowfixer](https://github.com/Alfredo-ctrl/flowfixer) — diagnósticos de errores comunes con pasos de resolución.
- [briefsmith](https://github.com/Alfredo-ctrl/briefsmith) — generador de especificaciones técnicas a partir de requisitos.
- [lifepilot](https://github.com/Alfredo-ctrl/lifepilot) — planificación diaria (web + CLI).
- [motionforge](https://github.com/Alfredo-ctrl/motionforge) — builder de animaciones GSAP con generación de código.
- [aura-motion-kit](https://github.com/Alfredo-ctrl/aura-motion-kit) — demo de micro-interacciones y motion en CSS/JS.
- [excel-maniobras-descarga](https://github.com/Alfredo-ctrl/excel-maniobras-descarga) — Excel con fórmulas para registrar maniobras de descarga (encargo real, LOBA).
- [conaempleo-showcase](https://github.com/Alfredo-ctrl/conaempleo-showcase) — referencia pública de la plataforma CONAEMPLEO (frontend bilingüe, multi-rol).
- [forge](https://github.com/Alfredo-ctrl/forge) — suite de 12 herramientas CLI en Python para trabajar con archivos (imagen, video, audio, PDF, CSV, QR…), con hub en [alfredo-ctrl.github.io/forge](https://alfredo-ctrl.github.io/forge/).
