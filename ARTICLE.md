# Un asistente de BI que muestra su evidencia: RAG con BM25 y FLAN-T5 en el navegador

**Richard Alexis Podesta Condori — Inteligencia de Negocios, Unidad 3 — Universidad Privada de Tacna**

Una respuesta sobre ETL, calidad de datos o modelado dimensional puede sonar convincente y aun así ser incorrecta. Contexto BI explora una alternativa: recuperar primero documentos pertinentes y mostrar la evidencia junto con la respuesta. La aplicación separa un modo extractivo inmediato de un modo RAG con un modelo generativo real.

## Alcance del prototipo

El corpus contiene ocho fragmentos didácticos originales en inglés sobre almacenes de datos, ETL/ELT, calidad, RAG, BM25, esquema estrella, indicadores y despliegue responsable. No contiene datos de estudiantes ni clientes. El objetivo es demostrar la arquitectura y sus límites, no sustituir una plataforma documental de producción.

La aplicación usa JavaScript y funciona en un sitio estático. La inferencia generativa se ejecuta mediante Transformers.js y un modelo ONNX alojado en Hugging Face. El primer uso descarga los pesos; no requiere una clave API y la pregunta no se envía a un servicio de generación remoto. Los proveedores de archivos sí reciben las solicitudes de descarga habituales del navegador.

## Recuperación léxica con BM25

La función `tokenize` normaliza mayúsculas, acentos y palabras vacías. `retrieve` calcula un ranking BM25 con frecuencia de términos, frecuencia documental inversa y normalización de longitud. Devuelve hasta tres fragmentos con puntuación positiva.

BM25 no utiliza embeddings y no reconoce automáticamente equivalencias semánticas. Por eso se recomienda preguntar en inglés, el idioma del corpus. Si no hay coincidencias se muestra una abstención; no se llama al modelo para inventar una respuesta sin contexto.

## Dos modos, dos comportamientos explícitos

En el modo extractivo se seleccionan oraciones de los documentos recuperados y se conservan identificadores como `[S2]`. Este modo no se anuncia como generación neuronal.

En el modo generativo se construye un prompt con los fragmentos delimitados, la pregunta y una instrucción para responder solo con el contexto. FLAN-T5-small produce una respuesta mediante inferencia WebAssembly en el navegador. Los identificadores que se muestran junto a esa salida indican qué documentos se suministraron; no certifican que cada afirmación esté sustentada. Si la descarga o la inferencia fallan, la interfaz muestra el error y propone elegir el modo extractivo, sin simular una generación exitosa.

```js
const hits = retrieve(question, corpus, 3);
const prompt = promptFor(question, hits);
const result = await generator(prompt, {
  max_new_tokens: 120,
  do_sample: false
});
```

## Pruebas reproducibles

La suite de Node.js valida normalización, recuperación esperada para ETL y calidad de datos, top-k, pregunta vacía, consulta sin coincidencias, construcción del prompt, citas extractivas e IDs únicos del corpus. Son pruebas funcionales del recuperador y del contexto, no una evaluación de precisión del modelo.

Para reproducir:

```sh
npm test
npm start
```

Abrir `http://localhost:4173`, consultar “What is the difference between ETL and ELT?”, inspeccionar `[S2]` y luego cambiar a modo generativo. El modelo debe cargarse antes de grabar el video para evitar incluir toda la descarga.

## Publicación automatizada

La configuración de GitLab CI/CD ejecuta los tests antes de construir `public/` y publicar GitLab Pages. Un pipeline fallido no debe producir un despliegue nuevo. El estado remoto y su URL se verifican por separado: la existencia del YAML o una ejecución local no bastan como evidencia de publicación.

## Límites y mejoras

El corpus pequeño y en un único idioma simplifica la explicación, pero limita la cobertura. BM25 puede perder sinónimos. FLAN-T5-small es compacto y puede generar respuestas incompletas o incorrectas. La instrucción del prompt no garantiza protección contra inyección. Este prototipo no procesa documentos privados ni permite subir archivos arbitrarios.

Una siguiente iteración incorporaría fragmentación de documentos, recuperación híbrida, evaluación con preguntas y respuestas de referencia y verificación de afirmaciones. Para documentos sensibles, el control de acceso y la política de retención deben diseñarse antes de ampliar el corpus.

## Recursos

- Repositorio: https://github.com/RichiPodesta1113/upt-u3-rag-asistente
- Transformers.js: https://huggingface.co/docs/transformers.js/en/pipelines
- Modelo: https://huggingface.co/Xenova/flan-t5-small
- RAG original: https://arxiv.org/abs/2005.11401
- GitLab Pages: https://docs.gitlab.com/user/project/pages/

El estudiante grabará el video explicativo. Los enlaces definitivos de despliegue y pipeline se agregarán después de su verificación.
