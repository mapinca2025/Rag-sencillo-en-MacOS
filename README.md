# RAG sencillo en macOS con LM Studio

## Descripción  

Este repositorio recopila recursos para implementar un sistema de Retrieval‑Augmented Generation (RAG) de forma local en macOS usando LM Studio como base. Un sistema RAG combina un modelo de lenguaje local con un mecanismo de recuperación de documentos para responder utilizando información almacenada en tus propios archivos. Según una guía de Digitaconnect, AnythingLLM facilita la implementación de RAG sin necesidad de habilidades de programación y funciona de forma local en Windows, macOS o Linux ([digitaconnect.com](https://digitaconnect.com/how-to-implement-rag-using-anythingllm-and-lm-studio/)).

## Recursos recomendados  

A continuación se proporcionan vídeos y tutoriales que explican cómo configurar un RAG local con LM Studio y AnythingLLM en macOS. Cada recurso incluye un breve resumen:

- **How to Implement RAG locally using LM Studio and AnythingLLM** (video, Fahd Mirza, 29 de mayo de 2024): este vídeo ofrece un paso a paso para implementar un pipeline RAG local con LM Studio y AnythingLLM de forma gratuita y sin conexión ([www.youtube.com](https://www.youtube.com/watch?v=i6nPw7tArvo#:~:text=may%202024%20%E2%80%A2%20,m%C3%A1s%20Transcripci%C3%B3n%20Sigue%20el)).

- **RAG in LM Studio – Easy Tutorial** (video, Fahd Mirza, 26 de agosto de 2024): muestra cómo actualizar LM Studio y utilizar la función de RAG con documentos propios ([www.youtube.com](https://www.youtube.com/watch?v=4Kcm9Tsojjc)).

- **How to implement a RAG system using AnythingLLM and LM Studio** (artículo, Digitaconnect, 30 de agosto de 2024): guía paso a paso para configurar AnythingLLM con LM Studio y destaca que es un proceso sencillo y sin necesidad de código ([digitaconnect.com](https://digitaconnect.com/how-to-implement-rag-using-anythingllm-and-lm-studio/)).

- **Building a Local RAG System with LM Studio and AnythingLLM** (tutorial, Atal Upadhyay, 4 de junio de 2025): tutorial detallado que explica cómo descargar e instalar LM Studio, descargar un modelo, cargarlo, iniciar el servidor local y configurar AnythingLLM ([atalupadhyay.wordpress.com](https://atalupadhyay.wordpress.com/2025/06/04/building-a-local-rag-system-with-lm-studio-and-anythingllm/#:~:text=Studio%20Step%201%3A%20Download%20and,Up%20AnythingLLM%20Step%201%3A%20Download)).

- **Local (Free) RAG with Question Generation using LM Studio, Nomic embeddings, ChromaDB and Llama 3.2 on a Mac mini M1** (artículo, Oscar Galvis en Medium, 13 de octubre de 2024): describe un proyecto que utiliza LM Studio en un Mac mini M1 junto con Nomic embeddings y ChromaDB para generar un RAG local que resume noticias y genera preguntas ([lomaky.medium.com](https://lomaky.medium.com/local-free-rag-with-question-generation-using-lm-studio-nomic-embeddings-chromadb-and-llama-3-2-9758877e93b4#:~:text=idea%20of%20just%20how%20scalable,this%20combination%20of%20technologies%20and)).

## Tabla de recursos

| Recurso | Tipo | Enlace |
|---|---|---|
| How to Implement RAG locally using LM Studio and AnythingLLM | Video | https://www.youtube.com/watch?v=i6nPw7tArvo |
| RAG in LM Studio – Easy Tutorial | Video | https://www.youtube.com/watch?v=4Kcm9Tsojjc |
| How to implement a RAG system using AnythingLLM and LM Studio | Guía | https://digitaconnect.com/how-to-implement-rag-using-anythingllm-and-lm-studio/ |
| Building a Local RAG System with LM Studio and AnythingLLM | Guía | https://atalupadhyay.wordpress.com/2025/06/04/building-a-local-rag-system-with-lm-studio-and-anythingllm/ |
| Local (Free) RAG con Question Generation usando LM Studio | Artículo | https://lomaky.medium.com/local-free-rag-with-question-generation-using-lm-studio-nomic-embeddings-chromadb-and-llama-3-2-9758877e93b4 |

## Uso

Estos recursos explican cómo instalar LM Studio, descargar un modelo compatible (por ejemplo Llama 2 o Llama 3), poner en marcha el servidor local y conectar AnythingLLM para realizar las búsquedas vectoriales y el almacenamiento de embeddings. En general, los pasos recomendados son:

1. **Instalar LM Studio**: descargar la versión para macOS desde lmstudio.ai, instalar la aplicación y ejecutarla.  
2. **Descargar un modelo**: en la pestaña *Discover* de LM Studio seleccionar y descargar un modelo compatible (por ejemplo, Llama 2 o Mistral) y cargarlo en la interfaz.  
3. **Iniciar el servidor local**: en la pestaña *Developer* de LM Studio iniciar el servidor (normalmente en `http://localhost:1234`) ([atalupadhyay.wordpress.com](https://atalupadhyay.wordpress.com/2025/06/04/building-a-local-rag-system-with-lm-studio-and-anythingllm/#:~:text=Studio%20Step%201%3A%20Download%20and,Up%20AnythingLLM%20Step%201%3A%20Download)).  
4. **Instalar y configurar AnythingLLM**: descargar la aplicación de escritorio de AnythingLLM, seleccionar LM Studio como proveedor de LLM en la configuración inicial y dejar que detecte el servidor local.  
5. **Crear un espacio de trabajo y cargar documentos**: subir tus documentos (PDF, TXT, DOCX, etc.) para que AnythingLLM genere embeddings y almacene los fragmentos en una base vectorial.  
6. **Consultar tus documentos**: usar la interfaz de chat de AnythingLLM o la API de LM Studio para hacer preguntas y obtener respuestas que integren el contexto de tus archivos.

Estos pasos te permitirán crear un sistema RAG local en macOS y trabajar con tus propios documentos de manera privada y sin conexión.
