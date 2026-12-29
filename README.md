# Đỗ Đức Đạt — AI Engineer

AI Engineer in Ho Chi Minh City, Vietnam building **multimodal vision-language systems**, **domain-grounded Graph-RAG architectures**, **on-device neural inference pipelines**, and **sandboxed agentic developer tooling**.

## Flagship AI Engineering Systems

| System | Domain & Stack | Engineering Highlights & Verified Benchmarks |
| :--- | :--- | :--- |
| **[bicap-image-captioning](https://github.com/DoDucDat642004/bicap-image-captioning)** | Vision-Language · PyTorch · SwinV2-Large · LoRA · SCST · FastAPI · ONNX · Core ML | Bilingual EN/VI captioning with 344-token structured visual memory & 8,000-piece SentencePiece; SCST V6.3 reached **1.5215 harmonic CIDEr (+9.38% vs CE)** on COCO val & **0.5309** zero-shot XM3600, with 5-graph ONNX/Core ML parity gates. |
| **[vietnam-traffic-law-ai](https://github.com/DoDucDat642004/vietnam-traffic-law-ai)** · **[Live Space](https://huggingface.co/spaces/doducdat642004/LuatGiaoThongDuongBoAI)** | Legal Graph-RAG · Qdrant · OpenVINO · Gemini · FastAPI · Streamlit | Hybrid vector + legal-graph retrieval across 2024–2025 Vietnamese traffic statutes & decrees (Nghị định 168/2024, 336/2025, QCVN 41:2024) using OpenVINO `768-d` Vietnamese bi-encoders, RRF reranking, extractive VND fine calculation, and **82/82** regression tests. |
| **[local-mcp-server](https://github.com/DoDucDat642004/local-mcp-server)** | Agent Infrastructure · Python · Model Context Protocol (v1 & v2) · OpenAI Secure Tunnel | 10-tool stdio JSON-RPC MCP server enforcing POSIX `O_NOFOLLOW` `dir_fd` traversal, hard-link (`st_nlink == 1`) & Windows reparse-point containment, atomic writes, and allowlisted `mypy` verification (**6/6** macOS & Linux matrix CI tests). |
| **[face-analysis](https://github.com/DoDucDat642004/face-analysis)** | Multi-Task CV · YOLOv11n OpenVINO · TorchScript EfficientNet-B0 · Kalman/SORT Re-ID | Real-time image/video/stream pipeline uniting face detection, illumination-invariant appearance Re-ID tracking, spatial-attention Emotion & Gender-Race-Age inference, SSRF-safe HTTP fetching, and normalized analytics in a `< 47 MB` Zero-LFS repo (**28/28** tests). |
| **[travela-rag-assistant](https://github.com/DoDucDat642004/travela-rag-assistant)** | Microservice RAG · FastAPI · Ollama · LangChain · ChromaDB · SentenceTransformers | Local LLM travel assistant with schema-verified 14-column MySQL `tbl_tours` synchronization, generation-invalidated TTL caching, versioned HTTP API v1 (`/health`, `/chat`), and XSS-safe embeddable widget (**8/8** tests). |
| **[bicap-ios](https://github.com/DoDucDat642004/bicap-ios)** & **[bicap-android](https://github.com/DoDucDat642004/bicap-android)** | On-Device Edge AI · SwiftUI / Apple Core ML · Kotlin / Camera2 / ONNX Runtime | Native mobile clients for SwinV2-BiCap V6.3 implementing Pillow-identical `384×384` bicubic RGB preprocessing (`0.0` host raster error), SHA-256 bundle verification, KV-cached beam search, and offline-only privacy routing. |

## Additional Production & ML Engineering Repositories

- **[ml-training-pipeline](https://github.com/DoDucDat642004/ml-training-pipeline)** — Modular `scikit-learn` / `XGBoost` / `CatBoost` `GridSearchCV` training pipeline and `mtime`-cached Flask prediction service with strict feature-contract validation (**6/6** CI tests).
- **[freshfood](https://github.com/DoDucDat642004/freshfood)** — Full-stack NestJS 11 + MongoDB replica-set transactional platform, Next.js 16 storefront/admin portal, and FastAPI + Gemini + FAISS product RAG assistant (**87.8%** backend line coverage across **62** automated tests).
- **[smartkids](https://github.com/DoDucDat642004/smartkids)** — Interactive learning platform with NestJS 11 transactional booking locks, Next.js 16 role-routed portals, LiveKit WebRTC classrooms, and Gemini conversational AI tutor (**92** automated tests).

## Core Technical Focus

- **Multimodal & Computer Vision**: PyTorch, `timm` (SwinV2, EfficientNet), LoRA fine-tuning, SCST reinforcement learning, SentencePiece, TorchScript, ONNX Runtime, OpenVINO, Apple Core ML.
- **RAG & Agentic Systems**: Qdrant, ChromaDB, FAISS, Vietnamese bi-encoder & cross-encoder retrieval, Reciprocal Rank Fusion (RRF), Knowledge Graph expansion, Model Context Protocol (MCP) tool servers, Ollama, Gemini API.
- **Backend, Edge & Verification**: Python (FastAPI, `asyncio`, Pydantic v2), Swift (`BiCapCore`), Kotlin, TypeScript (NestJS 11, Next.js 16), Docker, GitHub Actions CI.
