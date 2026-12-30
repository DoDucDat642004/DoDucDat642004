# Đỗ Đức Đạt · AI Engineer

Ho Chi Minh City, Vietnam

I build AI tools for Vietnamese and English speakers. My work spans training vision-language models, retrieving evidence for answers, and running inference on mobile devices.

## Selected projects

### [BiCap · English and Vietnamese image captions](https://github.com/DoDucDat642004/bicap-image-captioning)

A single SwinV2 encoder feeds two language decoders. On 4,392 COCO validation images, the V6.3 checkpoint improved harmonic CIDEr from **1.3910 to 1.5215** over the V5.2 baseline. The zero-shot score on 3,600 Crossmodal-3600 images was **0.5309**.

[Training results](https://github.com/DoDucDat642004/bicap-image-captioning/blob/main/results/scst-v6.3/README.md) · [Android / ONNX Runtime](https://github.com/DoDucDat642004/bicap-android) · [iOS / Core ML](https://github.com/DoDucDat642004/bicap-ios)

On a Mac, the FP32 Core ML export reproduced both reference captions on a test image. The smaller variants exceeded the vision error tolerance, so I recommend FastAPI for the iPhone XS Max. Physical-device parity is still pending.

### [Vietnam Traffic Law AI](https://github.com/DoDucDat642004/vietnam-traffic-law-ai)

[Try the live demo](https://huggingface.co/spaces/doducdat642004/LuatGiaoThongDuongBoAI) with **“Biển báo P.102 có ý nghĩa gì?”** and inspect the cited source. The system combines text search, vector retrieval and a graph of legal references. The offline suite covers 82 cases, including fine extraction and traffic-sign lookup.

### [FreshFood · Organic grocery checkout and product retrieval](https://github.com/DoDucDat642004/freshfood)

NestJS and MongoDB replica-set transactions handle stock deductions, coupons and idempotent payment webhooks alongside a Next.js storefront. A FastAPI assistant indexes the product catalog with FAISS and answers shopping queries through Gemini.

### [Face analysis](https://github.com/DoDucDat642004/face-analysis)

An OpenVINO detector and a SORT-based tracker process images, recorded video and camera streams. [Run a sample](https://github.com/DoDucDat642004/face-analysis#usage) to inspect the pipeline's output.

## More engineering projects

- [ML training pipeline](https://github.com/DoDucDat642004/ml-training-pipeline) · Model selection with scikit-learn, XGBoost and CatBoost, served through Flask.
- [Travela](https://github.com/DoDucDat642004/travela-platform) · Tour booking in Laravel and MySQL with a local Chroma and Ollama assistant.
- [SmartKids](https://github.com/DoDucDat642004/smartkids) · Class booking, LiveKit classrooms and a conversational tutor.
- [Hospital management](https://github.com/DoDucDat642004/hospital-management) · ASP.NET Core billing with concurrent payment tests against SQL Server 2022.
