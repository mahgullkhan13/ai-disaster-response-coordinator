
# AI Disaster Response Coordinator

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![Qwen](https://img.shields.io/badge/Qwen2.5--1.5B-615CED)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?logo=gradio&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

A multimodal AI prototype that integrates natural language processing, computer vision, speech recognition and large language models to generate structured emergency incident assessments.

## Problem Statement

During disasters, emergency information may arrive through multiple sources, including written reports, images and audio recordings. Manually analysing these different sources can make incident assessment and prioritisation challenging.

This project explores how multimodal artificial intelligence can combine these information sources into a unified, structured incident assessment to support emergency response decision-making.

## Project Overview

Originally developed as a final-year Computer Science project at the University of London, the AI Disaster Response Coordinator integrates multiple pre-trained AI models into a unified multimodal processing pipeline.

The system extracts information from text, images and audio, combines the extracted information and generates structured incident assessments using a large language model.

The original prototype was developed and evaluated across three emergency scenarios:

- Flood
- Fire
- Earthquake

The prototype was subsequently extended through further model experimentation and interface development.

## Key Features

- Multimodal text, image and audio processing
- Automated speech recognition using Whisper
- Image caption generation using BLIP
- Multimodal information fusion
- LLM-based incident analysis using Qwen2.5-1.5B
- Incident severity classification and priority assessment
- Colour-coded severity indicators
- Structured emergency assessment generation
- Downloadable incident summary reports
- Automated output validation and safety checks
- System status and human-review indicators
- Interactive Gradio web interface
- Missing-modality testing

## System Architecture

```mermaid
flowchart TD
    A[Text Input] --> D[Multimodal Information Fusion]
    B[Audio Input] --> E[Whisper - Speech Recognition]
    C[Image Input] --> F[BLIP - Image Captioning]
    E --> D
    F --> D
    D --> G[Qwen2.5-1.5B - Incident Analysis]
    G --> H[Output Validation and Safety Checks]
    H --> I[Structured Incident Assessment]
    I --> J[Gradio Interface]
    J --> K[Downloadable Incident Summary]
```


## Application Demonstration

### Interactive Gradio Interface

The application supports written incident reports, audio recordings and image inputs through an interactive web interface.

![Gradio Interface](screenshots/gradio-interface.png)

### Multimodal Incident Assessment

Example earthquake scenario demonstrating audio transcription, image captioning, severity classification and structured incident assessment.

![Earthquake Assessment](screenshots/earthquake-assessment.png)

### Missing-Modality Testing

Example of audio processing and low-severity classification when no image is supplied.

![Low Severity Assessment](screenshots/low-severity-assessment.png)

### Complete Application Interface

The interface includes AI processing results, emergency assessments, downloadable incident summaries, system status and human-review indicators.

![Full Application Interface](screenshots/full-interface.png)

> These screenshots demonstrate prototype behaviour and do not establish the factual accuracy or operational reliability of generated assessments.


## Technologies and AI Models

| Technology | Purpose |
|---|---|
| Python | Core programming and pipeline implementation |
| PyTorch | Deep learning model execution |
| OpenAI Whisper | Audio transcription and speech recognition |
| BLIP | Image understanding and caption generation |
| Qwen2.5-1.5B | Incident analysis and structured response generation |
| Hugging Face Transformers | Pre-trained model integration |
| Gradio | Interactive web interface |
| Google Colab | Development and experimentation environment |

## Implementation

The project combines several AI components into an integrated processing pipeline:

1. Process textual emergency incident reports.
2. Transcribe audio recordings using Whisper.
3. Generate descriptive image captions using BLIP.
4. Combine information extracted from the available input modalities.
5. Generate an incident assessment using Qwen2.5-1.5B.
6. Apply output validation and safety checks.
7. Display the assessment through an interactive Gradio interface.
8. Provide a downloadable incident summary and human-review status.

## Structured Incident Assessment

The application presents the generated assessment through the following components:

- Incident summary
- Severity level
- Priority recommendation
- Reasoning
- System validation status
- Human-review requirement
- Downloadable incident summary

The interface uses colour-coded severity indicators to visually communicate the model's assessment.

## Model Iteration

The initial academic prototype utilised TinyLlama-1.1B-Chat for incident analysis and structured response generation.

As part of continued development, the language model was subsequently upgraded to Qwen2.5-1.5B to explore an alternative approach to incident analysis and structured output generation.

This iterative development process provided opportunities to investigate language model behaviour, output consistency, hallucinations and the challenges associated with safety-critical AI applications.


## Evaluation and Results

### Evaluation Methodology

The Qwen2.5-1.5B-based prototype was evaluated using a dataset of 12 test cases covering three simulated disaster scenarios:

- Flood
- Fire
- Earthquake

The dataset included four severity categories: Low, Medium, High and Critical.

The evaluation assessed severity classification, structured output validity and the system's handling of different input modalities.

### Quantitative Results – Qwen2.5-1.5B

| Evaluation Metric | Result |
|---|---:|
| Total test cases | 12 |
| Correct severity predictions | 6/12 |
| Severity accuracy | 50% |
| Valid outputs | 12/12 |
| Valid output rate | 100% |
| Human-review cases | 0/12 |
| Human-review rate | 0% |

**Key Finding:** Although all 12 generated assessments passed the structural output validation checks, only six matched the expected severity classification. This demonstrates that valid output formatting does not necessarily indicate correct emergency assessment.

### Missing-Modality Evaluation

The system was additionally tested using seven different combinations of audio, image and text inputs.

| Evaluation Metric | Result |
|---|---:|
| Total test conditions | 7 |
| Valid outputs | 7/7 |
| Valid output rate | 100% |
| Correct severity predictions | 0/7 |
| Severity accuracy | 0% |
| Human-review cases | 0/7 |

These results highlight the limitations of severity classification when one or more input modalities are unavailable.

### Initial Model Selection – TinyLlama vs Qwen

TinyLlama-1.1B-Chat was initially explored for incident analysis and structured response generation.

The initial evaluation identified the following limitations:

- Severity accuracy: 0%
- Human-review rate: 91.67%

The language model was subsequently replaced with Qwen2.5-1.5B-Instruct and evaluated using the 12-case test dataset.

The recorded Qwen results demonstrated higher severity accuracy and improved structured output validity compared with the initial TinyLlama evaluation.

The two model evaluations should be interpreted within the limitations of the available test results.

## Failure Analysis and Engineering Insights

Testing identified several challenges associated with using small language models for safety-critical incident assessment.

| Challenge | Observed Limitation |
|---|---|
| Severity misclassification | Incorrect severity predictions despite valid output formatting |
| LLM hallucinations | Generation of incident details not fully supported by input evidence |
| Factual grounding | Inconsistencies between extracted information and generated assessments |
| Missing modalities | Reduced severity classification reliability when input sources were unavailable |
| Output validation | Structurally valid responses could still contain incorrect assessments |
| Human oversight | The evaluation highlighted the need for human-review mechanisms when model confidence or factual reliability is insufficient |

### Key Engineering Lessons

- Structured output validation and factual accuracy must be evaluated separately.
- Multimodal information fusion requires reliable grounding in the available evidence.
- Missing input modalities can significantly affect severity classification.
- Automated validation alone is insufficient for safety-critical applications.
- Human oversight is essential when AI-generated assessments may influence emergency response decisions.
- Model upgrades should be supported by systematic comparative evaluation.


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

- Improve factual grounding and reduce language model hallucinations.
- Improve structured output reliability.
- Reduce incorrect severity classifications and false emergency alerts.
- Strengthen output validation and human-review mechanisms.
- Evaluate and compare alternative language models.
- Expand the emergency and non-emergency scenario dataset.
- Improve robustness when input modalities are missing.
- Conduct broader quantitative performance evaluation.
- Explore deployment and computational optimisation.

## Disclaimer

This system is an academic research prototype originally developed as part of a final-year Computer Science project.

It is intended for research, experimentation and demonstration purposes only. It is not designed or validated for operational use in real-world emergency response.

All real-world emergency response decisions must remain under qualified human supervision.

## Author

**Mahgull Khan**

Computer Science Graduate | University of London
