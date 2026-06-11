# Industrial-Visual-Inspection-RAG
An end-to-end Multimodal Edge-AI pipeline using YOLOv8, FAISS, and Local LLM for smart manufacturing quality control.

#  Multimodal Edge-AI System: Smart Manufacturing Quality Control

This repository demonstrates an end-to-end Multimodal Artificial Intelligence pipeline designed for automated quality control in industrial manufacturing settings. The system integrates Computer Vision, Vector Databases, and Large Language Models (LLM) to not only detect surface defects on steel but also provide instant, actionable handling instructions for factory operators.

## System Architecture

1. **Computer Vision (YOLOv8):** A custom-trained YOLOv8 model (exported to ONNX for edge deployment efficiency) detects and classifies physical anomalies on steel surfaces (e.g., crazing, inclusion, patches, scratches).
2. **Retrieval-Augmented Generation (FAISS Vector DB):** Once a defect is classified, the specific class signature triggers a similarity search within a local FAISS Vector Database to retrieve the exact Standard Operating Procedure (SOP) handling document.
3. **Generative AI (Local LLM):** A localized LLM synthesizes the dense technical SOP into a concise, urgent, and actionable alert for the operator's dashboard.
4. **Interactive Dashboard (Gradio):** The entire pipeline is wrapped in a user-friendly web interface for seamless interaction.

##  Technology Stack
* **Object Detection:** Ultralytics YOLOv8, ONNX Runtime
* **Vector Database:** LangChain, FAISS, HuggingFace Sentence Transformers
* **Language Model:** Localized Lightweight LLM (e.g., Qwen/Flan-T5) via HuggingFace Pipelines
* **Deployment UI:** Gradio

##  Key Features
* **Real-time Processing:** Capable of analyzing raw image uploads and returning augmented insights within seconds.
* **Edge-Ready:** Utilizes ONNX format and lightweight local LLMs to simulate a system that can run entirely on factory-floor hardware without relying on external cloud APIs, ensuring data privacy and low latency.
* **Actionable Output:** Bridges the gap between mere detection and operational action by providing immediate context to the operator.
