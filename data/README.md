# Dataset Notes

## Planned Dataset
This project will use the **FER-2013** dataset for facial expression recognition.

## Why this dataset
- Publicly available
- Large enough for a practical student project
- Common benchmark for facial expression classification
- Works well with a transfer-learning workflow

## Planned Labels
The project will focus on four labels:
- Happy
- Sad
- Angry
- Fear

## Planned Preparation
- Normalize pixel values
- Resize to match MobileNetV2 input size
- Convert grayscale images to 3-channel format if required
- Apply simple augmentation such as flips and small rotations
