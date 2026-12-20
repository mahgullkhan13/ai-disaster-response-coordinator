
# AI Disaster Response Coordinator

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?logo=gradio&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

A multimodal AI prototype that integrates natural language processing, computer vision, speech recognition and large language models to generate structured emergency incident assessments.

## Problem Statement

During disasters, emergency information may arrive through multiple sources, including written reports, images and audio recordings. Manually analysing these different sources can make incident assessment and prioritisation challenging.

This project explores how multimodal artificial intelligence can combine these information sources into a unified, structured incident assessment to support emergency response decision-making.

## Project Overview

Developed as a final-year Computer Science project at the University of London, the AI Disaster Response Coordinator integrates multiple pre-trained AI models into a unified multimodal processing pipeline.

The system extracts information from text, images and audio, combines the extracted information and generates structured incident assessments using a large language model.

The prototype was developed and evaluated across three emergency scenarios:

- Flood
- Fire
- Earthquake

## Key Features

- Multimodal text, image and audio processing
- Automated speech recognition using Whisper
- Image caption generation using BLIP
- Multimodal information fusion
- LLM-based incident analysis using TinyLlama
- Incident severity and priority assessment
- Structured output generation
- Output validation and safety checks
- Interactive Gradio web interface
- Missing-modality testing
- Human-review mechanisms

## System Architecture

```mermaid
flowchart TD
    A[Text Input] --> D[Multimodal Information Fusion]
    B[Audio Input] --> E[Whisper - Speech Recognition]
    C[Image Input] --> F[BLIP - Image Captioning]
    E --> D
    F --> D
    D --> G[TinyLlama - Incident Analysis]
    G --> H[Output Validation and Safety Checks]
    H --> I[Structured Incident Assessment]
```

## Technologies and AI Models

| Technology | Purpose |
|---|---|
| Python | Core programming and pipeline implementation |
| PyTorch | Deep learning model execution |
| OpenAI Whisper | Audio transcription and speech recognition |
| BLIP | Image understanding and caption generation |
| TinyLlama-1.1B-Chat | Incident analysis and structured response generation |
| Hugging Face Transformers | Pre-trained model integration |
| Gradio | Interactive user interface |
| Google Colab | Development and experimentation environment |

## Implementation

The project combines several AI components into an integrated processing pipeline:

1. Process textual emergency incident reports.
2. Transcribe audio recordings using Whisper.
3. Generate descriptive image captions using BLIP.
4. Combine information extracted from the available input modalities.
5. Generate an incident assessment using TinyLlama.
6. Apply output validation and safety checks.
7. Present the assessment through an interactive Gradio interface.

## Evaluation

The prototype was evaluated across Flood, Fire and Earthquake scenarios, including cases with missing input modalities.

The evaluation focused on:

- Multimodal information processing
- Structured output validity
- Incident assessment generation
- Behaviour when input modalities are unavailable
- Safety validation and human-review requirements

The evaluation identified limitations in reliable structured output generation, highlighting the importance of output validation and human oversight in safety-critical AI applications.

## Repository Structure

```text
ai-disaster-response-coordinator/
│
├── AI_Disaster_Response_Coordinator.ipynb
├── sample_data/
│   ├── Sample images
│   ├── Sample audio recordings
│   └── README.md
├── .gitignore
└── README.md
```

## Getting Started

The project was developed and tested using Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mahgullkhan13/ai-disaster-response-coordinator/blob/main/AI_Disaster_Response_Coordinator.ipynb)

1. Open the project notebook in Google Colab.
2. Upload the required image and audio files from the `sample_data` directory.
3. Run the notebook cells sequentially.
4. Allow the required dependencies and pre-trained models to install and initialise.
5. Run the multimodal processing pipeline.
6. Execute the Gradio interface section to launch the interactive prototype.

> **Important:** Upload the required sample files before executing notebook cells that reference them to avoid file-not-found errors.

## Sample Data

Representative image and audio inputs for Flood, Fire and Earthquake scenarios are provided in the `sample_data` directory to support reproducibility and demonstration.

## Limitations and Future Improvements

- Improve structured output reliability.
- Evaluate more capable language models.
- Expand the emergency scenario dataset.
- Improve robustness when input modalities are missing.
- Strengthen output validation and safety mechanisms.
- Conduct broader quantitative performance evaluation.

## Disclaimer

This system is an academic research prototype developed as part of a final-year Computer Science project.

It is intended for research, experimentation and demonstration purposes only. It is not designed or validated for operational use in real-world emergency response.

## Author

**Mahgull Khan**

Computer Science Graduate | University of London

[LinkedIn](https://www.linkedin.com/in/mahgull-asif-khan/)
