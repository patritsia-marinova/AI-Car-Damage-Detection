# AI Car Damage Detection – Machine Learning for Insurance Claims

**Project Status: Completed**

## Project Overview

During Semester 4 of my ICT studies at Fontys University of Applied Sciences, specialising in **AI & Machine Learning**, I developed a machine learning solution for vehicle damage classification within the insurance industry.

The project was explored as a potential start-up solution, with the Bulgarian insurance company **Bul Ins** as the intended first client.

The objective was to investigate to what extent machine learning can recognise visible vehicle damage from photographs and potentially support insurance claims handlers during the initial assessment process.

Through domain research and a stakeholder interview with Bul Ins, I identified several manual activities within the claims process, including data entry, document handling, and repeated information checks. This motivated me to investigate how artificial intelligence could support greater operational efficiency.

The project focused on supervised image classification using the CarDD dataset, covering six vehicle damage categories:

- Dent
- Scratch
- Crack
- Glass shatter
- Lamp broken
- Tire flat

The final model achieved **62.4% accuracy on a balanced test set**, demonstrating the potential of machine learning for vehicle damage classification while highlighting important limitations related to data quality, model reliability, and real-world implementation.

## Project Objectives

1. Understand the insurance claims process and identify opportunities for AI-supported automation.
2. Define the business problem, stakeholders, and data requirements.
3. Explore and prepare vehicle damage image datasets for classification.
4. Develop and compare machine learning models using k-NN and SVM.
5. Investigate the influence of image preprocessing and class imbalance on model performance.
6. Evaluate classification errors through visual and statistical analysis.
7. Assess the feasibility and limitations of applying machine learning within motor insurance claims handling.

## Methodology & Development

The project followed an iterative machine learning development approach, supported by the Agile Machine Learning Development (AMD) methodology, supervisor feedback, and task management using Trello.

### 1. Business & Domain Understanding

I started by researching the Bulgarian insurance industry and investigating Bul Ins's claims-handling process.

I developed a project proposal, conducted a stakeholder interview, and defined the data requirements, including image quality, damage labels, class representation, dataset selection criteria, and legal considerations.

I also investigated ethical considerations related to data privacy, dataset bias, transparency, sustainability, and responsible AI implementation.

### 2. Data Preparation & Initial Modelling

I explored the CarDD vehicle damage dataset, which contains 4,000 photographs and 8,740 individual damage annotations.

My exploratory data analysis revealed significant class imbalance, with 3,595 scratch annotations compared with 319 tire-flat annotations.

I developed an initial **k-Nearest Neighbors (k-NN)** classification model using entire vehicle photographs, achieving **39.4% accuracy**.

Following supervisor feedback, I introduced individual damage cropping to allow the model to focus more directly on damaged regions. This improved the initial accuracy to **45.7%**.

To obtain a fairer evaluation across damage categories, I subsequently introduced a balanced test set containing 63 samples per category, resulting in 378 test samples.

Under this evaluation approach, the k-NN model achieved **28.0% accuracy**.

### 3. SVM Model Development

I developed a **Support Vector Machine (SVM)** classifier as an alternative to k-NN, using the same balanced test set to support a consistent comparison.

The standard SVM model achieved **48.1% accuracy**.

After introducing balanced class weights to address unequal class representation during training, accuracy increased to **62.4%**.

These experiments demonstrated the importance of algorithm selection, data preparation, class imbalance, and consistent evaluation methods.

### 4. Model Evaluation & Error Analysis

Rather than focusing exclusively on improving classification accuracy, I investigated the reasons behind incorrect predictions.

I analysed 142 misclassified samples and identified recurring confusion between visually similar damage categories, particularly cracks, dents, and scratches.

Following supervisor feedback, I expanded the analysis using box plots, histograms, visual comparisons, and category-specific statistical tests.

The investigation focused on:

- Image brightness and colourfulness.
- Damage region size and shape.
- Differences between correctly and incorrectly classified images.
- Class-specific model performance.
- Overlapping damage annotations.
- Dataset and model limitations.

The results provided additional insights into model behaviour and helped identify potential explanations for classification errors.

## Model Performance

| Version | Model | Evaluation Approach | Accuracy |
| --- | --- | --- | ---: |
| V1–V2 | Initial k-NN | Original test set | 39.4% |
| V3 | k-NN with cropped damage regions | Original test set | 45.7% |
| V4 | k-NN | Balanced test set | 28.0% |
| V5 | Standard SVM | Balanced test set | 48.1% |
| V5 | SVM with balanced class weights | Balanced test set | **62.4%** |
| V6 | SVM error analysis | Evaluation of V5 | — |
| V7 | SVM visual and statistical error analysis | Evaluation of V5 | — |

The weighted SVM achieved an improvement of **34.4 percentage points** compared with k-NN under the same balanced evaluation conditions.

The results from the original and balanced test sets should not be directly compared because of differences in class representation.

Versions V6 and V7 focused on investigating model behaviour rather than training new classification models.

## Key Findings

- Cropping individual damage regions improved the initial k-NN classification results.
- Class imbalance significantly influenced model predictions and evaluation results.
- SVM outperformed k-NN under the same balanced evaluation conditions.
- Balanced class weights improved overall SVM classification performance.
- Correctly classified scratches tended to have longer and thinner damage regions.
- Darker dents and less colourful broken-lamp images were more frequently misclassified.
- Overlapping damage was associated with lower classification accuracy across several damage categories.
- Overall accuracy alone was insufficient to explain model performance and reliability.

## Limitations

The evaluation identified several limitations that should be considered when interpreting the results:

- Significant imbalance between damage categories in the training data.
- Visual similarities between cracks, dents, and scratches.
- Multiple damage types appearing within individual cropped regions.
- Loss of visual detail when resizing images to 32 × 32 pixels.
- Limitations of raw pixel-based image classification.
- Potential data leakage when crops from the same photograph appear in both training and test sets.
- Limited validation using real insurance claim photographs.

These limitations highlight the importance of further validation before applying the model within a real insurance environment.

## Tools & Technologies

| Area | Tools & Methods |
| --- | --- |
| Programming & Data Analysis | Python, Pandas, NumPy, Jupyter Notebook |
| Machine Learning | Scikit-learn, k-NN, Support Vector Machines (SVM) |
| Computer Vision & Data Preparation | Image preprocessing, damage cropping, resizing, dataset splitting |
| Data Visualisation | Matplotlib, Seaborn, Box Plots, Histograms |
| Statistical Analysis | Descriptive Statistics, Distribution Analysis, Mann–Whitney Test |
| Model Evaluation | Accuracy, Precision, Recall, Confusion Matrices, Class-wise Performance, Error Analysis |
| Business Analysis | Domain Research, Stakeholder Interviews, Data Requirements |
| Project Management | AMD Methodology, Trello, Iterative Development |
| Responsible AI | Ethical Assessment, Data Privacy, Bias Analysis, Human Oversight |

## My Contribution

This was an **individual project**, in which I was responsible for the research, development, evaluation, and documentation.

My work included:

- Conducting domain research and interviewing Bul Ins to understand the business environment.
- Defining project objectives, research questions, data requirements, and dataset selection criteria.
- Performing exploratory data analysis and investigating dataset limitations.
- Preparing vehicle damage images for supervised machine learning.
- Developing and comparing k-NN and SVM classification models.
- Investigating class imbalance and implementing balanced evaluation methods.
- Conducting visual and statistical error analysis.
- Applying supervisor feedback to improve experiments and support evidence-based decisions.
- Investigating ethical considerations and responsible AI implementation.
- Documenting and presenting the development process, results, limitations, and recommendations.

Through this project, I gained practical experience in **machine learning, computer vision, statistical analysis, model evaluation, and translating business problems into AI solutions**.

## Repository Structure

| Folder | Contents |
| --- | --- |
| [**01 – Business & Domain Understanding**](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/tree/main/01%20%E2%80%93%20Business%20%26%20Domain%20Understanding) | Project proposal, insurance domain research, stakeholder interview, and data requirements |
| [**02 – Model Development & Iterations**](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/tree/main/02%20%E2%80%93%20Model%20Development%20%26%20Iterations) | k-NN baseline, image preprocessing, balanced evaluation, SVM development, and model comparisons |
| [**03 – Model Evaluation & Error Analysis**](https://github.com/patritsia-marinova/AI-Car-Damage-Detection/tree/main/03%20%E2%80%93%20Model%20Evaluation%20%26%20Error%20Analysis) | Exploratory data analysis, error analysis notebooks, statistical comparisons, model pipeline, and final presentation |

Each folder contains supporting evidence and documentation demonstrating the development process, experimental results, and conclusions.

## Business Value & Recommendations

The results demonstrate that machine learning has the potential to support the initial classification and sorting of vehicle damage within motor insurance claims handling.

However, with a classification accuracy of 62.4% and several identified limitations, the model is not sufficiently reliable for fully automated insurance decisions.

A potential application would be to assist claims handlers with preliminary damage classification while maintaining human oversight and verification.

Recommendations for potential future development include:

- Separating training and test data at photograph level to reduce the risk of data leakage.
- Improving the handling of overlapping damage annotations.
- Exploring more advanced image classification techniques, such as Convolutional Neural Networks (CNNs).
- Evaluating performance using real insurance claim photographs.
- Validating the business value of automated damage classification with insurance stakeholders.

These recommendations are outside the scope of this completed project.

## Final Project Outcome

The project successfully translated a real-world insurance business problem into a supervised machine learning classification task.

Through iterative development, I established the business context, investigated data requirements, prepared image data, developed multiple classification models, and evaluated their performance using quantitative, visual, and statistical methods.

The best-performing model achieved **62.4% accuracy across six vehicle damage categories**, compared with a random-guessing baseline of approximately 16.7%.

More importantly, the project demonstrated that developing a machine learning solution involves more than achieving high accuracy. It requires understanding the business problem, evaluating data quality, investigating prediction errors, acknowledging limitations, and considering the responsible application of AI within real-world processes.

This project strengthened my skills in **AI, Machine Learning, Computer Vision, Data Analytics, Business Analysis, and Evidence-Based Decision-Making**.

**Project Status: Completed – November 2026**
