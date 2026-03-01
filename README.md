Student Dropout Prediction using ANN 🎓
This project implements an Artificial Neural Network (ANN) to predict student dropout rates based on demographic, financial, and academic performance data. The model is built using TensorFlow/Keras and achieves high accuracy in identifying students at risk.

📊 Dataset Overview
The dataset contains 10,000 student records with the following features:

Academic: Attendance Rate, Study Hours per Day, GPA, Semester GPA, CGPA, Assignment Delay Days.

Socio-Economic: Family Income, Parental Education, Scholarship status, Part-Time Job.

Demographic: Age, Gender, Department, Semester.

Target: Dropout (1 = Yes, 0 = No).

🛠️ Data Preprocessing
To prepare the data for the Neural Network, the following steps were performed:

Imputation: Missing values in Family_Income, Study_Hours_per_Day, and Stress_Index were filled with the mean. Missing Parental_Education was filled with the mode.

Encoding: Categorical features (Gender, Scholarship, etc.) were transformed using One-Hot Encoding with drop_first=True.

Feature Selection: Irrelevant columns like Student_ID were dropped to prevent overfitting.

Scaling: All numerical inputs were standardized using StandardScaler to ensure faster convergence.

🧠 Model Architecture
The ANN is a deep sequential model with the following structure:

Input Layer: 24 features.

Hidden Layer 1: 10 neurons, ReLU activation.

Hidden Layer 2: 8 neurons, ReLU activation.

Dropout Layer: 30% rate to prevent overfitting.

Hidden Layer 3: 6 neurons, ReLU activation.

Output Layer: 1 neuron, Sigmoid activation (for probability output).

🚀 Training Details
Optimizer: Adam

Loss Function: Binary Crossentropy

Batch Size: 10

Early Stopping: Configured to monitor val_loss with a patience of 20 epochs and restore_best_weights=True.

📈 Performance Visualization
The model includes plots for:

Training vs. Validation Loss: Monitoring convergence.

Accuracy Curves: Evaluating model learning over epochs.

💻 Installation & Usage
Clone the repository:

Bash
git clone https://github.com/your-username/student-dropout-prediction.git
Install dependencies:

Bash
pip install tensorflow pandas scikit-learn matplotlib seaborn kagglehub
Run the Notebook: Open Untitled8.ipynb in Jupyter or Google Colab to train the model.
