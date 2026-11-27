# Zero-Day-Attack-Detection

## Project Overview

This project presents an AI-based network intrusion detection system designed to identify **unseen or zero-day-style cyber attacks** using deep learning.

The system uses the **UNSW-NB15 network intrusion dataset** and an **image-based CNN Autoencoder** to learn the characteristics of normal network traffic. During testing, the **Worms** attack category is treated as an unseen attack category to simulate a zero-day-style detection scenario.

> **Note:** The UNSW-NB15 dataset does not provide verified real-world zero-day attacks. Therefore, Worms is treated as an unseen category for experimental zero-day-style evaluation.

## Objectives

- Detect abnormal network traffic using deep learning.
- Simulate detection of an unseen attack category.
- Convert network traffic features into 2D feature representations.
- Use a CNN Autoencoder for anomaly detection.
- Identify suspicious traffic using reconstruction error.
- Provide an explainable AI (XAI) visualization of detected anomalies.

## Dataset

The project uses the **UNSW-NB15** network intrusion dataset.

The dataset contains normal network traffic and multiple attack categories, including:

- Fuzzers
- Analysis
- Backdoors
- DoS
- Exploits
- Generic
- Reconnaissance
- Shellcode
- Worms

For the zero-day-style experiment, **Worms** is treated as the unseen attack category.

## Methodology

The overall workflow is:

**UNSW-NB15 Dataset → Data Preprocessing → Feature Encoding → Feature Scaling → 2D Feature Images → CNN Autoencoder → Reconstruction Error → Threshold → Anomaly Detection → XAI Explanation**

### 1. Data Preprocessing

- Network traffic data is loaded from the UNSW-NB15 dataset.
- Normal traffic is selected for model training.
- Categorical features such as protocol, service, and state are encoded.
- Missing and infinite values are handled.
- Features are standardized using feature scaling.

### 2. Image-Based Feature Representation

The processed network features are converted into a 2D representation.

Each feature vector is reshaped into a square feature map and treated as a single-channel image.

This allows convolutional neural networks to process the network traffic features using spatial feature extraction.

### 3. CNN Autoencoder

A CNN Autoencoder is trained primarily on **normal network traffic**.

The model learns to reconstruct normal traffic patterns.

When an input is significantly different from the patterns learned during training, its reconstruction error becomes higher.

### 4. Anomaly Detection

The reconstruction error is calculated using **Mean Squared Error (MSE)**.

A threshold is calculated from the reconstruction errors of normal validation traffic.

- Reconstruction error ≤ threshold → Normal
- Reconstruction error > threshold → Possible anomaly/attack

The threshold used in the experiment is based on the **95th percentile of normal validation reconstruction errors**.

## Zero-Day-Style Experiment

The **Worms** attack category is excluded from the normal-traffic training process and treated as an unseen category during evaluation.

This tests whether the model can identify traffic that it has not specifically learned as an attack class.

This is a **zero-day-style simulation**, rather than proof of detection of a real-world zero-day attack.

## Explainable AI (XAI)

The project uses a **reconstruction-error heatmap** to explain why a network sample was considered anomalous.

The heatmap highlights regions of the feature representation where the reconstruction error is higher.

This provides a visual explanation that can help a security analyst understand which parts of the input contributed more strongly to the anomaly score.

## Results

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Worms detection rate
- Reconstruction-error distribution

The experimental results and visualizations are included in the project notebook and presentation.

## Technology Stack

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- UNSW-NB15 Dataset
- CNN Autoencoder
- Explainable AI (XAI)

## Project Structure

```text
Zero-Day-Attack-Detection/
│
├── Zero-Day-Attack-Detection.ipynb
├── README.md
├── LICENSE
├── .gitignore
│
└── screenshots/
    ├── feature_image.png
    ├── training_loss.png
    ├── confusion_matrix.png
    ├── threshold_graph.png
    └── xai_heatmap.png
```

## Project Links

### Google Colab
[Open the Project in Google Colab](PASTE_YOUR_COLAB_LINK_HERE)

### Project Website
[Open the Project Website](PASTE_YOUR_GITHUB_PAGES_LINK_HERE)

## Limitations

- The UNSW-NB15 dataset is a benchmark dataset and may not represent all real-world network environments.
- The experiment does not contain a verified real-world zero-day attack.
- Converting tabular network features into a 2D image representation may not preserve all semantic relationships between features.
- Anomaly detection may produce false positives or miss attacks that closely resemble normal traffic.
- The selected unseen category represents a zero-day-style experimental scenario.

## Future Scope

Future improvements could include:

- Testing on real-time network traffic.
- Evaluating multiple unseen attack categories.
- Using more advanced CNN or Transformer architectures.
- Applying adversarial training to improve robustness.
- Developing a real-time alerting and response system.
- Integrating the system with an enterprise Security Operations Center (SOC).

## Conclusion

This project demonstrates an image-based deep learning approach for network anomaly detection using a CNN Autoencoder. By learning normal network traffic and identifying samples with high reconstruction error, the system can detect potentially unseen attack behavior.

The project combines **deep learning, cybersecurity, anomaly detection, and explainable AI** to provide a practical experimental framework for zero-day-style attack detection.

## Project Links
https://colab.research.google.com/drive/1EYrmRH2C3O_-N3EQAokqUbXzRi8lztw8?authuser=1
