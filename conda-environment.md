# 📘 Conda Environment Setup & Usage Guide (`eda_s2026`)

## 1. 📌 Overview

A **Conda environment** is an isolated workspace that contains:

- A specific version of Python
- Project-specific libraries and dependencies

This allows developers to:

- Avoid conflicts between different projects
- Manage dependencies efficiently
- Keep the global system clean

---

## 2. ⚙️ Environment Creation

To create a new Conda environment named `eda_s2026`, run:

conda create --name eda_s2026 python=3.10

Activate the environment:

conda activate eda_s2026

---

## 3. 📦 Installing Required Packages

Install necessary libraries inside the environment:

conda install matplotlib seaborn scipy scikit-learn jupyter ipykernel pandas

Alternatively, `pip` can be used:

pip install pandas

⚠️ All installations should be done **after activating the environment** to ensure packages are not installed globally.

---

## 4. 🧠 Registering Environment with Jupyter

To use the environment in Jupyter Notebook:

python -m ipykernel install --user --name eda_s2026

This allows selecting `eda_s2026` as a kernel inside notebooks.

---

## 5. 💻 Using the Environment in VS Code

### Step 1: Open Project Folder

Open your project in VS Code.

### Step 2: Select Python Interpreter

- Press `Ctrl + Shift + P`
- Search: `Python: Select Interpreter`
- Choose:
    
    Python 3.10 ('eda_s2026': conda)
    

### Step 3: Verify Environment

Run:

import sys  
print(sys.executable)

Expected output should point to:

.../envs/eda_s2026/bin/python

---

## 6. 📂 Environment Location

The environment is stored outside the project directory.

Typical locations:

- **Linux:**
    
    ~/miniconda3/envs/eda_s2026
    
- **Windows:**
    
    C:\Users\<username>\miniconda3\envs\eda_s2026
    

To list all environments:

conda info --envs

---

## 7. 🧪 Example Usage

import pandas as pd  
import matplotlib.pyplot as plt  
  
data = pd.DataFrame({"x": [1, 2, 3], "y": [4, 5, 6]})  
data.plot(x="x", y="y")  
plt.show()

---

## 8. ⚠️ Best Practices

- Always activate the environment before installing packages:
    
    conda activate eda_s2026
    
- Avoid installing packages globally
- Use a separate environment for each project
- Use stable Python versions (e.g., 3.10 or 3.11)

---

## 9. 🔄 Environment Lifecycle Commands

|Task|Command|
|---|---|
|Activate environment|`conda activate eda_s2026`|
|Deactivate environment|`conda deactivate`|
|List environments|`conda info --envs`|
|Remove environment|`conda remove --name eda_s2026 --all`|

---

## 10. 🧠 Conceptual Understanding

- **Project Folder** → Contains your code
- **Conda Environment** → Contains dependencies
- **VS Code Interpreter** → Connects both

This separation ensures modular, clean, and scalable development.

---

## 11. 🚀 Conclusion

Using a Conda environment like `eda_s2026` enables:

- Isolated development
- Reproducibility
- Efficient dependency management

It is an essential practice in data science, machine learning, and modern software development.