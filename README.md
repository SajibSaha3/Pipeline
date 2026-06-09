<header>
  <h1>Titanic Survival Prediction Pipeline</h1>
  <p>Machine Learning Pipeline Documentation</p>
</header>
  <h2>Project Overview</h2>
    <p>
        This project builds an end-to-end Machine Learning pipeline for predicting
        Titanic passenger survival using the Titanic dataset. The workflow includes
        data cleaning, preprocessing, feature transformation, model training, and
        hyperparameter tuning using Scikit-Learn.
    </p>
</div>

<div class="card">
    <h2>Objectives</h2>
    <ul>
<li>Clean and preprocess Titanic data.</li>
<li>Transform categorical and numerical features.</li>
<li>Build a reusable ML pipeline.</li>
<li>Train a Decision Tree model.</li>
<li>Optimize model performance using GridSearchCV.</li>
    </ul>
</div>

<div class="card">
    <h2>Dataset</h2>

<h3>Load Dataset</h3>
<pre><code>import seaborn as sns

df = sns.load_dataset("titanic")
</code></pre>
<h3>Target Variable</h3>
    <ul>
<li><strong>survived</strong></li>
    </ul>

<h3>Features Used</h3>
    <ul>
<li>sex</li>
<li>age</li>
<li>fare</li>
<li>class</li>
<li>who</li>
<li>adult_male</li>
<li>alone</li>
<li>embark_town</li>
    </ul>
</div>

<div class="card">
<h2>Data Preprocessing</h2>
<h3>Data Cleaning</h3>
    <ul>
<li>Remove unnecessary columns.</li>
<li>Handle missing values.</li>
<li>Convert boolean columns to numeric values.</li>
    </ul>

<h3>Feature Encoding</h3>

<pre><code>from sklearn.preprocessing import OrdinalEncoder

OrdinalEncoder()</code></pre>

<h3>Feature Scaling</h3>
<pre><code>from sklearn.preprocessing import StandardScaler

StandardScaler()</code></pre>
</div>

<div class="card">
    <h2>Pipeline Workflow</h2>

    <ol>
<li>Load Dataset</li>
<li>Clean Data</li>
<li>Handle Missing Values</li>
<li>Encode Categorical Features</li>
<li>Scale Numerical Features</li>
<li>Split Data into Train/Test Sets</li>
<li>Train Model</li>
<li>Perform Hyperparameter Tuning</li>
<li>Evaluate Performance</li>
    </ol>
</div>

<div class="card">
<h2>Model</h2>
<h3>Algorithm</h3>
<p>Decision Tree Classifier</p>
</div>

<div class="card">
<h2>Libraries Used</h2>

<pre><code>pandas
numpy
seaborn
scikit-learn
xgboost
</code></pre>
</div>

<div class="card">
<h2>Project Structure</h2>
<pre><code>pipeline.ipynb
│
├── Data Loading
├── Data Cleaning
├── Feature Engineering
├── Data Preprocessing
├── Pipeline Creation
├── Model Training
└── Hyperparameter Tuning
</code></pre>
</div>

<div class="card">
<h2>Key Features</h2>

    <ul>
<li>Automated preprocessing pipeline</li>
<li>Feature scaling and encoding</li>
 <li>Decision Tree Classification</li>
<li>Grid Search Hyperparameter Optimization</li>
<li>Reusable Scikit-Learn Pipeline</li>
    </ul>
</div>

<div class="card">
<h2>Future Improvements</h2>

    <ul>
<li>Add confusion matrix and classification report.</li>
<li>Compare multiple ML models.</li>
<li>Save trained model using Joblib.</li>
<li>Create deployment-ready API.</li>
<li>Implement model monitoring.</li>
    </ul>
</div>

<div class="card">
<h2>Conclusion</h2>

<p>
        This project demonstrates a complete machine learning workflow using
        Scikit-Learn Pipelines and GridSearchCV. It follows best practices
        for preprocessing, model training, and hyperparameter optimization
        while maintaining clean and reusable code.
</p>
</div>

<div class="footer">
    © 2026 Titanic Survival Prediction Pipeline Documentation
</div>
