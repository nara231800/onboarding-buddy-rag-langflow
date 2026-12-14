 **Onboarding Buddy AI — RAG Virtual Assistant**

Asisten virtual ini berbasis *Retrieval-Augmented Generation (RAG)* yang dibangun menggunakan **Langflow**, **Google Gemini**, dan **DataStax Astra DB**. Sistem ini diharapkan dapat membantu karyawan baru memahami panduan perangkat lunak internal dan SOP perusahaan secara mandiri melalui tanya jawab interaktif yang akurat dan bebas halusinasi.

## Fitur Utama
- *Automated Knowledge Ingestion (Flow 1):* Memecah dokumen panduan PDF menjadi potongan teks terstruktur (*chunking*) dan menyimpannya dalam bentuk vektor ke database Astra DB.
- *Semantic Retrieval & QA (Flow 2):* Mencari konteks paling relevan dari database vektor berdasarkan pertanyaan pengguna dan menghasilkan jawaban terstruktur.
- *Strict Grounding Guardrails:* Prompt dirancang agar AI hanya menjawab berdasarkan dokumen resmi dan menolak pertanyaan di luar cakupan secara sopan tanpa mengarang informasi.

## Tech Stack
- **Workflow Orchestrator:** Langflow
- **LLM:** Google Gemini (`gemini-3.5-flash-lite`, Temperature `0.02`)
- **Embedding Model:** Google Generative AI Embeddings (`models/gemini-embedding-001`, 3072 dimensions)
- **Vector Database:** DataStax Astra DB

## Arsitektur Sistem
![Workflow Canvas](assets/workflow-canvas.png)

1. **Flow 1 (Knowledge Ingestion):**
   `Read File (PDF)` $\rightarrow$ `Split Text (Chunk Size: 1000, Overlap: 200)` $\rightarrow$ `Astra DB (Vector Store - 3072 dim)`
2. **Flow 2 (Query & Response Generation):**
   `Chat Input` $\rightarrow$ `Astra DB (Semantic Search)` $\rightarrow$ `Parser` $\rightarrow$ `Prompt Template` $\rightarrow$ `Language Model (Gemini)` $\rightarrow$ `Chat Output`

## Kira-kira beginilah Contoh Hasil di Playground
![Playground Demo](assets/playground-demo.png)

## Cara Menjalankan Proyeknya Secara Lokal
1. Instal dan jalankan **Langflow** di komputer lokal (`langflow run`).
2. Unduh file workflow dari folder [`flow/onboarding-buddy-rag-flow.json`](flow/onboarding-buddy-rag-flow.json).
3. Di dashboard Langflow, klik **New Flow** $\rightarrow$ **Import** $\rightarrow$ pilih file `.json` tersebut.
4. Tambahkan **Global Variables** di menu *Settings*:
   - `GOOGLE_API_KEY`: API Key dari Google AI Studio.
   - `ASTRA_DB_APPLICATION_TOKEN`: Application Token dari DataStax Astra DB (gunakan collection dengan dimensi `3072`).
5. Unggah dokumen PDF pada komponen **Read File** di Flow 1, klik **Run (`▶`)** pada **Astra DB**, lalu uji tanya jawab melalui **Playground**.
