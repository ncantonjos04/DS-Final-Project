The codebase for this project is contained in this repository: https://github.com/ncantonjos04/DS-Final-Project 

Please download it as a ZIP file. Then, extract all files in order to open the folder. Submitting the project folder in this Codebench folder was not working since the file size was too large. 

# Project Documentation

**CS 439 – Introduction to Data Science | Fall 2026 | Nadine Angela Cantonjos**

## 1. Overview

This project uses Python and Jupyter Notebook to construct socioeconomic, food accessibility, and combined datasets, conduct exploratory data analysis, train multiple linear regression models, evaluate PCA, and predict food insecurity in one county. 

EDIT: In order to make the project run from CodeBase for graders, PostgreSQL was removed from the notebook. Intially I had used it but I took it out before submission for this purpose. Data is now processed in memory with **pandas** and saved as CSV files; PostgreSQL is no longer required. I made this adjustment after the announcement that the project is to be run from CodeBench and also writing the project report, so any mention of PostgreSQL in the report was applicable to my intial run of the notebook on VSCode. On Codebench, PostgreSQL is not used, rather Pandas dataframes are used.

## 2. Requirements

- Python 3
- A Python notebook environment (CodeBench, Jupyter Notebook, or Visual Studio Code with the Python and Jupyter extensions)
- The raw data files listed below, kept in the `raw_data/` folder

## 3. Project structure

Run the notebook from the project root. Do not change any filenames.

```text
DS - Final Project/
├── project.ipynb
├── README.md
├── raw_data/
│   ├── MMG2026_Data_To_Share/
│   │   └── MMG2026_2024_Data_To_Share.xlsx
│   ├── DP03_2024.csv.csv
│   ├── ACSDP5Y2024.DP04_2026-12-07T231102/
│   │   └── DP04_2024.csv.csv
│   └── 2025-food-environment-atlas-data.xlsx
├── processed_data/
│   ├── socioeconomic_dataset.csv
│   ├── food_accessibility_dataset.csv
│   └── combined_dataset.csv
└── figures/
```

## 4. Setting up Python dependencies

If running NOT on codebench, here are your instructions on creating a **virtual environment** and **installing required libraries**:

Open the project folder in your notebook environment.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate virtual environment:

Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
source .venv/bin/activate
```

Install the required packages in your local or CodeBench environment:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter ipykernel
```

## 5. Instructions here on running the notebook

1. Open `project.ipynb` in your notebook environment.
2. Ensure the project root contains the `raw_data/` folder with the proper data files.
3. Install the dependencies in that environment, select its Python kernel if prompted, then restart the kernel and run all cells from top to bottom.

The notebook uses pandas DataFrames for joins and does not request database credentials. It writes the generated socioeconomic, food accessibility, and combined datasets to `processed_data/` as CSV files and data visualizations to `figures/` as png images.
