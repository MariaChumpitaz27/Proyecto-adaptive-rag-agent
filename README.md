# Adaptive Agentic RAG with LangGraph

## Descripción

Implementación de un **Adaptive Agentic RAG (Retrieval-Augmented Generation)** utilizando **LangGraph**, **LangChain**, **OpenAI** y **Google Generative AI Embeddings**, con **ChromaDB** como base de datos vectorial.

El agente decide automáticamente si una consulta debe responderse utilizando una **base de datos vectorial** (documentos propios) o mediante una **búsqueda web** (Tavily), evalúa la relevancia de los documentos recuperados, genera una respuesta y verifica que dicha respuesta esté fundamentada en el contexto recuperado antes de entregarla.

Proyecto desarrollado en **Google Colab** como parte del curso de AI Engineering.

## Tecnologías

- Python 3.12 (entorno de Google Colab)
- LangChain / LangChain Community
- LangGraph
- OpenAI GPT-4o-mini
- Google Generative AI Embeddings (`gemini-embedding-001`)
- ChromaDB
- Tavily Search API

## Estructura

```
adaptive-rag-agent/
│
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    └── adaptive_rag_agentic.ipynb
```

## Requisitos

Antes de ejecutar el notebook es necesario contar con:

- Una cuenta de OpenAI con saldo disponible para utilizar la API.
- Una API Key de Google AI Studio (Gemini).
- Una API Key de Tavily para la búsqueda web.

## Configuración de las API Keys

Este proyecto utiliza los **Secretos de Google Colab**, por lo que las claves **no se almacenan en el código**.

Crear los siguientes secretos en el panel de Colab (ícono de llave 🔑):

| Nombre | Descripción |
|---------|-------------|
| `OPENAI_API_KEY` | API Key de OpenAI |
| `GOOGLE_API_KEY` | API Key de Google AI Studio |
| `TAVILY_API_KEY` | API Key de Tavily |

Dentro del notebook las claves se cargan mediante:

```python
from google.colab import userdata
import os

os.environ["OPENAI_API_KEY"] = userdata.get("OPENAI_API_KEY")
os.environ["GOOGLE_API_KEY"] = userdata.get("GOOGLE_API_KEY")
os.environ["TAVILY_API_KEY"] = userdata.get("TAVILY_API_KEY")
```

## Instalación de dependencias

Ejecutar la primera celda del notebook:

```bash
pip install -U langchain_community tiktoken langchain-openai langchain-google-genai chromadb langchain langgraph tavily-python --quiet
```

## Ejecución

1. Abrir `notebooks/adaptive_rag_agentic.ipynb` en Google Colab.
2. Configurar los Secretos de Colab (ver sección anterior).
3. Ejecutar las celdas en orden, de arriba hacia abajo.
4. Al finalizar, el agente responderá consultas utilizando el flujo Adaptive RAG.

## Flujo del sistema

El agente sigue el siguiente flujo, orquestado con LangGraph:

1. **Recepción de la consulta** del usuario.
2. **Enrutamiento** (Router): decide si la pregunta va a la base vectorial o a búsqueda web.
3. **Recuperación de documentos** (Retriever), si se enrutó a la base vectorial.
4. **Evaluación de relevancia** de cada documento recuperado.
5. **Reescritura de la consulta** (Transform Query), solo si ningún documento fue relevante.
6. **Generación de la respuesta** (Generate), usando el contexto recuperado o el resultado de Tavily.
7. **Verificación de alucinaciones**: confirma que la respuesta esté respaldada por los documentos.
8. **Validación de la respuesta**: confirma que realmente responde la pregunta del usuario.

Si la respuesta no está fundamentada, el sistema vuelve a generar. Si no responde la pregunta, reformula la consulta y reintenta.

## Ejemplo

**Pregunta:**
> What's new in the 2025 outlook, which stock should I watch?

**Respuesta:**
> In the 2025 outlook, the focus is on the potential for continued US economic strength, particularly with a rate-cutting cycle that may benefit smaller US companies. Investors are advised to watch Taiwanese equities, which are expected to thrive due to the ongoing demand for chips, and Indian markets, which may see elevated equity valuations driven by a growing middle class. Caution is advised regarding emerging markets, especially China, due to economic uncertainties and potential trade challenges.

**Pregunta (fuera del dominio de los documentos):**
> What is the capital of France?

**Respuesta:**
> The capital of France is Paris. It is known as the "City of Light" and is a major center of culture, commerce, and history.

En el segundo caso, el router detectó que la pregunta no estaba relacionada con los documentos indexados y activó la búsqueda web con Tavily automáticamente.

## Resultados

Durante la ejecución, el agente:

- Selecciona la fuente de información adecuada (vectorstore o web) sin intervención manual.
- Recupera documentos y descarta los que no son relevantes para la pregunta.
- Reformula la consulta automáticamente si no encuentra información relevante.
- Genera una respuesta utilizando el contexto recuperado.
- Verifica que la respuesta esté respaldada por los documentos antes de entregarla al usuario.

## Referencia

Proyecto basado en el artículo [Building an Adaptive RAG System with LangGraph, OpenAI, and Tavily](https://levelup.gitconnected.com/building-an-adaptive-rag-system-with-langgraph-openai-and-tavily-c4ee39d2f021).

## Autora

María Emilia Chumpitaz Huamaní
Curso: AI Engineering — Agentic RAG
