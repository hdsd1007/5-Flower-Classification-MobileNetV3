# 🌺 Fine-Tuning MobileNetV3-Large for 5-Flower Classification

---

## Introduction

This repository documents the process of fine-tuning a pre-trained **MobileNetV3-Large** model for the classification of five distinct flower types. The project leverages a dataset available on the Hugging Face platform and outlines the steps from dataset preparation to model training and evaluation. The fine-tuned model achieved a high validation accuracy, demonstrating its effectiveness for this specific classification task.

---

## Dataset

The dataset used for this project is the **`miladfa7/5-Flower-Types-Classification-Dataset`**, available on Hugging Face. The data was split into training and validation sets with an 80% and 20% ratio, respectively. The training set was used to update the model's weights, while the validation set was used to evaluate its performance on unseen data during training.

---

## Model Architecture and Fine-Tuning

The pre-trained **MobileNetV3-Large** model was used as the base architecture. To adapt the model for classifying 5 flower types, a fine-tuning approach was implemented:

-   **Feature Heads:** Out of the 17 available feature heads, the first 13 were **frozen** to retain their pre-trained knowledge. The remaining 4 feature heads were unfrozen and trained on the new dataset. This technique helps to leverage the powerful feature extraction capabilities of the pre-trained model while allowing it to learn features specific to the flower images.
-   **Classifier Head:** The final classifier head of the model was modified. The `out_features` parameter was changed from its original value of `1000` to **`5`**, corresponding to the five different flower classes in our dataset.

---

## Training Details

The fine-tuning process was executed with the following key parameters:

-   **Epochs:** The model was trained for **32 epochs**.
-   **Batch Size:** A batch size of **32** was used during training.

---

## Results

Upon completion of the training, the model's performance was evaluated on the validation set. The fine-tuned model achieved a validation accuracy of approximately **97%**. This high score indicates that the model is highly effective at classifying the five flower types and generalizes well to images it has not seen before.

---

## How to Reproduce

The code for this project is available in the **`5_FlowerClassification_FineTuned_Model.ipynb`** Jupyter Notebook. The notebook contains all the necessary steps, including:
-   Loading the dataset from Hugging Face.
-   Splitting the data into training and validation sets.
-   Loading the MobileNetV3-Large model and modifying the classifier head.
-   Freezing the initial layers.
-   Training the model.
-   Evaluating the final performance.