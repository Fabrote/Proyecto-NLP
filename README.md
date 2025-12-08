"# Proyecto-NLP" 

# TP NLP 2025 – RAG + Agente ReAct

Este repo contiene el trabajo práctico de NLP para una tienda ficticia de electrodomésticos.  
El proyecto tiene dos grandes partes:

- **Ejercicio 1 – Sistema RAG**  
  - Fuente vectorial (Chroma + embeddings en español, búsqueda híbrida BM25 + denso y rerank).  
  - Fuente tabular (Pandas + filtros generados por LLM).  
  - Fuente de grafos (Neo4j + queries Cypher generadas por LLM).  
  - Clasificador de intención: modelo clásico (TF-IDF + Regresión Logística) vs clasificador LLM.

- **Ejercicio 2 – Agente ReAct con LangChain**  
  - Agent ReAct que decide entre las herramientas:
    - `doc_search` → RAG sobre documentos.  
    - `table_search` → consultas tabulares dinámicas.  
    - `graph_search` → consultas a Neo4j.  
    - `analytics_tool` → SQL + gráficos con `matplotlib` sobre ventas.

---

## Requisitos rápidos

- Python 3.10+  
- Librerías principales: `pandas`, `numpy`, `chromadb`, `rank_bm25`, `neo4j`,  
  `matplotlib`, `langchain`, `langchain-core`, `langchain-google-genai`,  
  `google-generativeai`  
- Credenciales de:
  - **Gemini API** (variable `GOOGLE_API_KEY`)  
  - **Neo4j** (URI, usuario y contraseña)

---

## Cómo ejecutarlo

1. Abrir el notebook principal (por ejemplo `Trabajo_Practico_NLP_2025.ipynb`) en Google Colab.  
2. Montar Google Drive si es necesario y ajustar las rutas de los datasets en la sección de **configuración**.  
3. Cargar las variables de entorno de Gemini y Neo4j.  
4. Ejecutar las celdas en orden:
   - Construcción de las tres fuentes de datos.  
   - Clasificador de intención.  
   - Pipeline RAG.  
   - Definición de tools y agente ReAct.  
   - Celdas de pruebas (Ejercicio 1 y Ejercicio 2).

Las capturas y salidas relevantes usadas en el informe están generadas desde estas celdas de prueba.

---

## Notas

- Se usan modelos Gemini de la familia `gemini-2.5-flash` / `flash-lite`; al trabajar con cuenta gratuita puede aparecer error **429 (quota exceeded)**. En ese caso basta con volver a ejecutar al día siguiente o bajar la cantidad de pruebas.  
