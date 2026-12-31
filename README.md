### Hola, soy Alvaro Vera (`Alvav2`) 👋

Estudiante de últimos ciclos de **Ingeniería de Sistemas** con formación técnica previa en **Administración de Negocios Bancarios y Financieros**.

Me enfoco en diseñar y construir software confiable de principio a fin, combinando **Desarrollo de Software**, **Inteligencia Artificial Aplicada** (NLP, RAG y Visión por Computadora) y **Seguridad Informática Aplicada**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alvaro%20Vera%20Velasquez-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alvaro-vera-velasquez/)
[![Hugging Face Demo](https://img.shields.io/badge/Hugging%20Face-BANDINO%20Demo-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/spaces/zeuqsalev/bandino)

---

### Áreas de enfoque

- **Desarrollo de Software y Sistemas:** Aplicaciones web y móviles (Python, TypeScript, Kotlin/Android), compiladores e intérpretes propios (Python y C++17), gráficos/DSP (OpenGL, SFML, FFT), bases de datos SQL, contenedores Docker y pruebas automatizadas con CI.
- **Inteligencia Artificial Aplicada (NLP, RAG & Computer Vision):** Asistentes conversacionales con recuperación híbrida (FAISS + BM25), embeddings semánticos sin truncamiento (SBERT), *entity resolution* no supervisado y modelos de visión desplegados offline en Android (TensorFlow Lite).
- **Seguridad Informática Aplicada:** Seguridad por diseño en sistemas con IA y APIs (guardrails anti-prompt-injection, redacción en tiempo real de PII, control de acceso RBAC/ACL, JWT/PBKDF2, protección anti-XXE y validación formal de consultas).

---

### Stack técnico

- **Lenguajes:** `Python` · `TypeScript` · `C++17` · `Kotlin` · `SQL (SQLite / SQL Server / MySQL)`
- **Desarrollo de Software (Web, Móvil y Sistemas):** `FastAPI` · `Flask` · `React` · `Node.js / Express` · `HTML5 / CSS3` · `Android (Kotlin / CameraX / ViewBinding)` · `APIs REST` · `Compiladores (AST / BNF)` · `CMake` · `OpenGL / SFML`
- **Ingeniería, Seguridad y Calidad:** `Git` · `GitHub Actions (CI)` · `Docker` · `JUnit 4` · `unittest / pytest` · `CTest` · `JWT / PBKDF2 / RBAC` · `Guardrails & PII Redaction`
- **IA y Ciencia de Datos:** `PyTorch` · `TensorFlow / TFLite` · `Scikit-learn` · `Sentence-Transformers` · `FAISS` · `BM25` · `UMAP` · `Pandas` · `NumPy` · `OpenCV`

---

### Proyectos destacados

| Proyecto | Descripción | Tecnologías | Enlaces |
| :--- | :--- | :--- | :--- |
| **[BANDINO (`banca_chatbot`)](https://github.com/Alvav2/banca_chatbot)** | Asistente conversacional bancario híbrido que separa consultas normativas mediante RAG híbrido (FAISS + BM25) de operaciones deterministas con JWT/PBKDF2, RBAC/ACL, guardrails anti-prompt-injection, redacción PII, caché semántica y CI. | `Python` `FastAPI` `FAISS` `BM25` `SQLite` `Docker` | [Repo](https://github.com/Alvav2/banca_chatbot) · [Demo en vivo](https://huggingface.co/spaces/zeuqsalev/bandino) |
| **[Señales Perú (`peru-traffic-sign-recognition-edge`)](https://github.com/Alvav2/peru-traffic-sign-recognition-edge)** | Sistema 100 % offline para reconocer 169 señales de tránsito del Perú (MTC) entrenado con MobileNetV2 (Top-1 97.65 %, Top-5 99.61 % en 1,530 vistas) exportado a TFLite e integrado en app Android nativa en Kotlin + CameraX con suavizado temporal y pruebas JUnit. | `Kotlin` `TensorFlow Lite` `CameraX` `Python` `MobileNetV2` | [Repo](https://github.com/Alvav2/peru-traffic-sign-recognition-edge) · [APK v1.0.0](https://github.com/Alvav2/peru-traffic-sign-recognition-edge/releases/tag/v1.0.0) |
| **[NaturalSQL / FormalQL (`naturalsql-formalql`)](https://github.com/Alvav2/naturalsql-formalql)** | Motor Text-to-SQL en español basado en un DSL formal propio (`FormalQL`) y un compilador de 4 fases (AFD léxico, parser AST, resolvedor de esquema/valores y analizador semántico) con traducción híbrida (reglas + Ollama opcional), carga CSV/XML anti-XXE y ejecución en solo lectura. | `Python` `Compiladores` `Flask` `SQLite` `Ollama` | [Repo](https://github.com/Alvav2/naturalsql-formalql) |
| **[SimilitudNLP (`similitud_nlp`)](https://github.com/Alvav2/similitud_nlp)** | Aplicación web local para comparar documentos (`.txt`, `.pdf`, `.docx`) mediante 6 métricas NLP léxicas y embeddings SBERT por ventanas deslizantes con solapamiento, matriz interactiva, exportación CSV y pruebas unitarias. | `Python` `Flask` `SBERT` `Scikit-learn` `PyMuPDF` | [Repo](https://github.com/Alvav2/similitud_nlp) |
| **[Semantic Product Clustering (`semantic-product-clustering`)](https://github.com/Alvav2/semantic-product-clustering)** | Categorización y detección de productos duplicados sobre 30,993 títulos de e-commerce (UCI PriceRunner) usando Sentence-BERT, K-Means, DBSCAN, grafos de similitud coseno y UMAP con partición estricta sin fuga de datos (`cluster_id`). | `Python` `SBERT` `Scikit-learn` `UMAP` `SciPy` | [Repo](https://github.com/Alvav2/semantic-product-clustering) |
| **[Spanish Mini-Compiler (`spanish-compiler-cpp`)](https://github.com/Alvav2/spanish-compiler-cpp)** | Compilador e intérprete modular en C++17 para un lenguaje imperativo en español: lexer AFD, análisis sintáctico/semántico con tabla de símbolos y evaluación aritmética posfija (Shunting-Yard) con CMake y CTest. | `C++17` `CMake` `CTest` `Compiladores` | [Repo](https://github.com/Alvav2/spanish-compiler-cpp) |
| **[Real-Time Audio Spectrum (`realtime-audio-spectrum`)](https://github.com/Alvav2/realtime-audio-spectrum)** | Visualizador de espectro de audio en tiempo real con FFT real, ventana de Hann y 160 bandas logarítmicas (`40 Hz–18 kHz`) en Python (con modo `--demo`) + variante reactiva en C++ / SFML. | `Python` `NumPy` `DSP/FFT` `C++` `SFML` | [Repo](https://github.com/Alvav2/realtime-audio-spectrum) |
| **[OpenGL Sorting Visualizer (`opengl-sorting-visualizer`)](https://github.com/Alvav2/opengl-sorting-visualizer)** | Visualizador comparativo simultáneo (4 cuadrantes) de Bubble, Insertion, Selection y QuickSort iterativo en C++17 y OpenGL/FreeGLUT con motor algorítmico desacoplado y 24 pruebas CTest. | `C++17` `OpenGL` `FreeGLUT` `CMake` | [Repo](https://github.com/Alvav2/opengl-sorting-visualizer) |

---

### Contacto

- **LinkedIn:** [linkedin.com/in/alvaro-vera-velasquez](https://www.linkedin.com/in/alvaro-vera-velasquez/)
