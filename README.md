# Contexto BI — RAG verificable en el navegador

Inteligencia de Negocios, Unidad 3 · Universidad Privada de Tacna. Autor: Richard Alexis Podesta Condori.

Dos modos claramente separados:
* **Extractivo**: BM25 recupera hasta tres fragmentos y selecciona oraciones con citas. Funciona sin modelo generativo.
* **RAG generativo**: los fragmentos y la pregunta alimentan FLAN-T5-small mediante Transformers.js/ONNX en el navegador. El primer uso descarga los pesos de Hugging Face. No usa claves API ni transmite la pregunta a un servicio de inferencia.

Corpus didáctico original en inglés (8 fragmentos sobre BI). Es una demostración léxica pequeña, no un buscador semántico ni un sistema de producción. El generador puede alucinar. Los IDs de contexto muestran documentos suministrados, no una validación automática de cada afirmación. No se ha evaluado contra un benchmark externo.

## Ejecución
Node.js >=20. `npm test` valida recuperación, abstención, límites top-k, corpus y construcción de contexto. `npm start` sirve http://localhost:4173. `npm run build` genera `public/`.

GitLab CI ejecuta tests antes de publicar GitLab Pages. Permisos y disponibilidad de runners pueden requerir intervención de la cuenta. No se afirma un despliegue exitoso hasta comprobar el pipeline y URL.

## Video (lo graba el estudiante, máximo 5 minutos)
1. Problema: respuestas de BI sin evidencia (30 s).
2. Abrir repositorio y explicar corpus y BM25 (60 s).
3. Consultar ETL vs. ELT y mostrar citas (45 s).
4. Cambiar a modo generativo; cargar el modelo antes de grabar para evitar la espera. Consultar la misma pregunta y contrastar (60 s).
5. Pregunta sin coincidencias y abstención (30 s).
6. Mostrar tests, pipeline y despliegue público (45 s).

Artículo en `ARTICLE.md` y versión web `article.html`. El enlace del video permanece pendiente hasta su publicación real.

## Referencias
https://huggingface.co/docs/transformers.js/en/pipelines
https://huggingface.co/Xenova/flan-t5-small
https://docs.gitlab.com/user/project/pages/
https://arxiv.org/abs/2005.11401
