# 03 – Model Evaluation & Error Analysis

## Overview

This folder contains the evaluation and error analysis of my **AI Car Damage Detection** project, focusing on understanding model behaviour, investigating misclassifications, and identifying dataset limitations.

Following the development and comparison of k-NN and SVM models, I continued investigating the best-performing SVM model, which achieved **62.4% accuracy** using balanced class weights.

The objective of this stage was to understand why certain damage categories are incorrectly classified and support conclusions through visualisations, statistical comparisons, and evidence-based analysis.

## Activities & Evidence

### 1. [Exploratory Data Analysis](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/blob/main/03%20%E2%80%93%20Model%20Evaluation%20%26%20Error%20Analysis/Exploratory_Data_Analysis.pdf)

Expanded my exploratory data analysis by examining the distribution of individual damage annotations rather than only analysing entire vehicle photographs.

The analysis revealed a significant imbalance between damage categories, with 3,595 scratch annotations compared with 319 tire-flat annotations.

These findings helped me understand how unequal class representation and multiple damage annotations within individual photographs could influence model performance.

### 2. [SVM – Model Evaluation & Error Analysis (V6)](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/blob/main/03%20%E2%80%93%20Model%20Evaluation%20%26%20Error%20Analysis/SVM-With%20error%20analysis.ipynb)

Following feedback from Bas, I investigated 142 incorrect predictions out of 378 test samples to better understand the limitations of the SVM classification model.

The analysis focused on:

- Confusion between visually similar damage categories, particularly cracks, dents, and scratches.
- Differences between correctly and incorrectly classified images.
- Class-specific classification performance.
- The influence of overlapping damage regions.
- Potential explanations for incorrect predictions.

Approximately 40% of the test crops overlapped with another annotated damage. The analysis showed that overlapping damage was associated with lower classification accuracy across several damage categories.

### 3. [SVM – Visual & Statistical Error Analysis (V7)](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/blob/main/03%20%E2%80%93%20Model%20Evaluation%20%26%20Error%20Analysis/SVM-With_error_graphs.ipynb)

Following feedback from Hans, I expanded the error analysis by introducing box plots, histograms, and category-specific statistical comparisons using the Mann–Whitney test.

I investigated the relationship between classification performance and different image characteristics, including brightness, colourfulness, damage region size, and shape.

The analysis identified several patterns:

- **Scratches:** Correctly classified scratches tended to have longer and thinner damage regions, with a median aspect ratio of 2.3 compared with 1.5 for incorrectly classified scratches.
- **Dents:** Correctly classified dents had a median brightness of 67%, compared with 50% for incorrectly classified dents.
- **Broken lamps:** Correctly classified lamp damage had a median colourfulness of 13%, compared with 8% for incorrectly classified examples.

These findings helped identify potential explanations for classification errors. However, the relatively small test groups mean that these results should be interpreted as observed patterns rather than definitive causal relationships.

### 4. [Model Development Pipeline](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/blob/main/03%20%E2%80%93%20Model%20Evaluation%20%26%20Error%20Analysis/Pati_model_pipeline_versions.png)

Created a visual representation of the machine learning development process, illustrating the progression across different model versions.

The pipeline is divided into three main stages:

- **Data Preparation (V1–V4):** Data exploration, image preprocessing, damage cropping, and balanced test set creation.
- **Model Training (V4–V5):** Baseline development, algorithm comparison, and balanced class weights.
- **Model Evaluation (V6–V7):** Error analysis, visualisations, and statistical comparisons.

The diagram demonstrates how experimental results and supervisor feedback influenced subsequent development decisions.

### 5. [Car Damage Challenge Presentation](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/blob/main/03%20%E2%80%93%20Model%20Evaluation%20%26%20Error%20Analysis/Car_Damage_Challenge_Presentation.pdf)

Created a presentation summarising the project methodology, model development, evaluation results, and conclusions.

The presentation is structured around the HBO-i professional activities:

- Analyse
- Design
- Realise
- Evaluate
- Advise

It explains the reasoning behind the different model versions, compares classification performance, discusses the causes of prediction errors, and presents recommendations for further development.

The presentation also addresses the main research question and introduces the objectives for Sprint 3.

## Key Findings & Limitations

The evaluation identified several limitations related to both the dataset and the machine learning approach:

- Significant class imbalance influences model training and prediction behaviour.
- Visually similar damage categories remain difficult to distinguish.
- Overlapping damage regions can make individual damage classification more challenging.
- Resizing images to 32 × 32 pixels may result in the loss of important visual details.
- Raw pixel-based classification limits the model's ability to recognise complex damage shapes and patterns.
- Crops originating from the same photograph may appear in both training and test sets, introducing a potential risk of data leakage.
- The quality of CarDD images may not fully represent photographs submitted during real insurance claims.

## Outcome

This phase helped me develop a deeper understanding of **machine learning evaluation, statistical analysis, model interpretability, and evidence-based decision-making**.

The best-performing SVM model achieved **62.4% accuracy** on a balanced test set containing six damage categories, compared with a random-guessing baseline of approximately 16.7%.

Although the results demonstrate the potential of machine learning for vehicle damage classification, the current model is not sufficiently reliable for fully automated insurance decisions.

A potential application would be to support the initial sorting and assessment of insurance claims while maintaining human oversight and verification.

## Final Conclusion & Recommendations

This project demonstrated the potential of machine learning to classify visible vehicle damage from photographs and support motor insurance claims handling.

The final SVM model achieved **62.4% accuracy** on a balanced test set. Although the results demonstrate the feasibility of the classification approach, the evaluation identified several limitations that would need to be addressed before implementation in a real insurance environment.

Based on the findings, recommendations for potential future development include:

- Separating training and test data at photograph level to prevent potential data leakage.
- Improving the handling of overlapping damage annotations.
- Exploring more advanced image classification techniques, such as Convolutional Neural Networks (CNNs).
- Evaluating model performance using real insurance claim photographs.
- Maintaining human oversight when using AI-generated predictions in insurance processes.

These recommendations represent potential opportunities for future development and are outside the scope of this completed project.

Throughout this project, I gained practical experience in translating a business problem into a machine learning task, developing and comparing classification models, evaluating their performance, and investigating their limitations through statistical and visual analysis.

**Project Status: Completed**
**Project Status: Sprint 2 Completed – Further Development Planned**
