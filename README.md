# KidMood: Classroom Emotion Recognition (FER-2013)
**Team Member:** Jason Trimble  
**Course:** ITAI 1378: Computer Vision and AI  
**Project Tier:** Tier 2

## Tier Selection and Justification
This project is scoped as **Tier 2** because it uses a standard public dataset, a practical transfer-learning model, and a realistic evaluation plan. It is more advanced than a basic baseline CNN, but still achievable for one student within the course timeline using free tools such as Google Colab.

## Problem Statement
Teachers and caregivers cannot continuously monitor every student's emotional state during class or group activities. Missed signs of distress or escalating anger can reduce engagement, disrupt learning, and delay intervention.

## Solution Overview
KidMood is a computer vision system that classifies facial expressions into four emotions: **Happy, Sad, Angry, and Fear**. The system will use a pretrained image-classification backbone to produce an emotion label and confidence score from a face image or video frame, creating a simple mood signal for classroom awareness.

## Technical Approach
- **Technique:** Image classification for facial expression recognition
- **Model:** MobileNetV2 with transfer learning (backup option: ResNet50)
- **Framework:** TensorFlow / Keras in a Google Colab notebook
- **Why this approach:** Transfer learning is accurate enough for a proposal-stage project, trains quickly, and is feasible with limited compute.

## Dataset Plan
- **Source:** FER-2013 public dataset
- **Approximate size:** 35,000+ face images
- **Labels used:** Happy, Sad, Angry, Fear
- **Preparation:** normalize pixel values, resize images to match the model input, convert grayscale to 3-channel if needed, and apply light augmentation
- **Public link:** https://www.kaggle.com/datasets/msambare/fer2013

## Metrics
- **Primary metric:** Accuracy
- **Secondary metrics:** Macro F1-score, confusion matrix, per-class precision/recall
- **Speed target:** Less than 1 second per image in demo conditions

## Week-by-Week Plan
| Week | Task | Milestone |
|---|---|---|
| 10 (Oct 30) | Get dataset, set up environment | Dataset ready |
| 11 (Nov 6) | Train or fine-tune MobileNetV2 | Model working |
| 12 (Nov 13) | Test and improve | Good accuracy |
| 13 (Nov 20) | Create demo visuals | Demo ready |
| 14 (Nov 27) | Final testing and documentation | Everything done |
| 15 (Dec 4) | Present project | Presentation day |

## Resources Needed
- **Compute:** Google Colab (free) or local machine
- **Libraries:** TensorFlow, NumPy, scikit-learn, Matplotlib, pandas
- **Estimated cost:** $0
- **APIs:** None required

## Risks and Mitigation Table
| Risk | Probability | Mitigation |
|---|---|---|
| Accuracy too low | Medium | Use augmentation, tune learning rate, try ResNet50 |
| Class imbalance | Medium | Use class weights and macro F1-score |
| Fear confused with Sad | Medium | Review confusion matrix and adjust training |
| Demo instability | Low | Use prerecorded examples and screenshots |

## Repository Structure
```text
KidMood-Emotion-Recognition/
├── README.md
├── requirements.txt
├── AI_Usage_Log.md
├── notebooks/
│   └── 01_exploration.ipynb
├── data/
│   └── README.md
└── docs/
    └── proposal.pdf
```
