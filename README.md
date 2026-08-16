<div align="center">
<h1>Artificial Neural Network Classification</h1>

<p>
  A Deep Learning classification project using
  <b>PyTorch</b> to classify different varieties of dates.
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-red?style=for-the-badge&logo=pytorch">
  <img src="https://img.shields.io/badge/Scikit--Learn-Preprocessing-orange?style=for-the-badge&logo=scikit-learn">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas">
</p>

</div>

<hr>

<h2>Overview</h2>

<p>
This project implements a <b>Multi-Class Classification</b> model using an
<b>Artificial Neural Network (ANN)</b> built with PyTorch.
The model is trained to classify different varieties of dates based on
their extracted physical and image-based features.
</p>

<p>
The dataset contains <b>898 samples</b> and <b>35 columns</b>, including
multiple numerical features and a target column named <b>Class</b>.
</p>

<hr>

<h2>Dataset</h2>

<p>
The project uses the <b>DateFruit Dataset</b>.
The target variable is:
</p>

<pre><code>Class</code></pre>

<p>The dataset contains 7 different classes:</p>

<table>
<tr>
<th>Class</th>
<th>Class Name</th>
</tr>
<tr>
<td>1</td>
<td>BERHI</td>
</tr>
<tr>
<td>2</td>
<td>DEGLET</td>
</tr>
<tr>
<td>3</td>
<td>DOKOL</td>
</tr>
<tr>
<td>4</td>
<td>IRAQI</td>
</tr>
<tr>
<td>5</td>
<td>ROTANA</td>
</tr>
<tr>
<td>6</td>
<td>SAFAVI</td>
</tr>
<tr>
<td>7</td>
<td>SOGAY</td>
</tr>
</table>

<hr>

<h2>Data Preprocessing</h2>

<p>
The dataset is first separated into input features and the target class.
The categorical target values are converted into numerical labels using
<b>LabelEncoder</b>.
</p>

<p>
The dataset is then divided into training and testing sets using an
<b>80/20 split</b>.
</p>

<p>
Feature scaling is performed using <b>StandardScaler</b> before feeding
the data into the neural network.
</p>

<hr>

<h2>Model Architecture</h2>

<p>
The Artificial Neural Network is implemented using PyTorch.
The model contains two hidden layers with ReLU activation.
</p>

<table>
<tr>
<th>Layer</th>
<th>Configuration</th>
</tr>

<tr>
<td>Input Layer</td>
<td>34 Features</td>
</tr>

<tr>
<td>Hidden Layer 1</td>
<td>64 Neurons + ReLU</td>
</tr>

<tr>
<td>Hidden Layer 2</td>
<td>64 Neurons + ReLU</td>
</tr>

<tr>
<td>Output Layer</td>
<td>7 Classes</td>
</tr>
</table>

<h3>Architecture</h3>

<div align="center">

<pre>
Input Features
      │
      ▼
┌─────────────────┐
│  Linear Layer   │
│    34 → 64      │
└────────┬────────┘
         │
       ReLU
         │
         ▼
┌─────────────────┐
│  Linear Layer   │
│    64 → 64      │
└────────┬────────┘
         │
       ReLU
         │
         ▼
┌─────────────────┐
│  Output Layer   │
│     64 → 7      │
└────────┬────────┘
         │
         ▼
    7 Classes
</pre>

</div>

<hr>

<h2>Training</h2>

<p>
The neural network is trained for <b>100 epochs</b> using mini-batches
with a batch size of <b>32</b>.
</p>

<table>
<tr>
<th>Parameter</th>
<th>Value</th>
</tr>

<tr>
<td>Epochs</td>
<td>100</td>
</tr>

<tr>
<td>Batch Size</td>
<td>32</td>
</tr>

<tr>
<td>Optimizer</td>
<td>Adam</td>
</tr>

<tr>
<td>Loss Function</td>
<td>Cross Entropy Loss</td>
</tr>

<tr>
<td>Activation Function</td>
<td>ReLU</td>
</tr>
</table>

<p>
During training, the loss decreased from approximately
<b>1.68</b> in the first epoch to approximately <b>0.031</b>
by the 100th epoch.
</p>

<hr>

<h2>Model Evaluation</h2>

<p>
After training, the model was evaluated on the test dataset containing
<b>180 samples</b>.
</p>

<div align="center">

<h2>93.33%</h2>

<p><b>Test Accuracy</b></p>

</div>

<table>
<tr>
<th>Metric</th>
<th>Result</th>
</tr>

<tr>
<td>Total Test Samples</td>
<td>180</td>
</tr>

<tr>
<td>Correct Predictions</td>
<td>168</td>
</tr>

<tr>
<td>Accuracy</td>
<td><b>93.33%</b></td>
</tr>
</table>

<hr>

<h2>Project Workflow</h2>

<div align="center">

<pre>
Dataset
   ↓
Data Exploration
   ↓
Feature / Target Separation
   ↓
Label Encoding
   ↓
Train-Test Split
   ↓
Feature Scaling
   ↓
PyTorch Tensors
   ↓
TensorDataset & DataLoader
   ↓
ANN Model
   ↓
Training
   ↓
Model Evaluation
   ↓
93.33% Accuracy
</pre>

</div>

<hr>

<h2>Technologies Used</h2>

<table>
<tr>
<th>Technology</th>
<th>Purpose</th>
</tr>

<tr>
<td>Python</td>
<td>Programming Language</td>
</tr>

<tr>
<td>Pandas</td>
<td>Data Loading and Analysis</td>
</tr>

<tr>
<td>NumPy</td>
<td>Numerical Operations</td>
</tr>

<tr>
<td>Scikit-learn</td>
<td>Label Encoding, Train-Test Split and Feature Scaling</td>
</tr>

<tr>
<td>PyTorch</td>
<td>Neural Network Development and Training</td>
</tr>
</table>

<hr>

<h2>Key Learning</h2>

<ul>
<li>Building a Multi-Class Classification model</li>
<li>Implementing an ANN using PyTorch</li>
<li>Label Encoding</li>
<li>Feature Scaling using StandardScaler</li>
<li>Working with PyTorch Tensors</li>
<li>Using TensorDataset and DataLoader</li>
<li>Training a neural network with Cross Entropy Loss</li>
<li>Using the Adam optimizer</li>
<li>Evaluating classification accuracy</li>
</ul>

<hr>

<h2>Project Structure</h2>

<pre>
ANN-Classification/
│
├── ANN Classification.ipynb
├── DateFruit_Dataset.csv
└── README.md
</pre>

<hr>

<h2>Conclusion</h2>

<p>
This project demonstrates a complete workflow for building a
<b>Multi-Class Artificial Neural Network classifier using PyTorch</b>.
The model achieved a test accuracy of <b>93.33%</b> after training for
100 epochs, showing that the ANN was able to effectively learn patterns
from the given fruit features.
</p>

<hr>

<div align="center">

<h3>Artificial Neural Network Classification</h3>

<p>
Built with Python & PyTorch
</p>

</div>
