# 🎌 Anime Feature Extraction Project

## 📌 About the Project

This project focuses on extracting meaningful information and creating new features from an anime dataset using Python.

The main objective is to understand how to work with real-world datasets, extract useful information from existing columns, perform data manipulation, and answer analytical questions using Pandas.

This project helped me explore practical concepts of data manipulation, string processing, feature extraction, and basic data analysis.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computing
- **Datetime** – Working with dates and time periods
- **Dateutil** – Calculating time differences

## 📂 Project Structure

```text
Anime-Feature-Extraction-Project/
│
├── FeatureExtraction.ipynb
├── anime (1).csv
└── README.md
```

## 📊 Dataset

The project uses an anime dataset containing information about the top 50 ranked anime.

The original dataset includes the following columns:

| Column | Description |
|---|---|
| Rank | Ranking of the anime |
| Title | Anime title and additional information |
| Score | Anime rating score |

## ⚙️ Project Workflow

### 1. Importing Libraries

Imported NumPy and Pandas to perform data manipulation and analysis.

### 2. Loading the Dataset

Loaded the CSV file into a Pandas DataFrame and explored the dataset using `head()`.

### 3. Episode Count Extraction

Created a custom Python function to extract the episode information available inside parentheses in the Title column.

- Extracted the episode count.
- Removed the text `eps`.
- Converted the extracted values into integers.
- Created a new column named `Episodes`.

### 4. Release Period Extraction

Created a custom function to extract the anime release period from the Title column.

Added a new column:

`Time Duration`

Example:

`Apr 2009 - Jul 2010`

### 5. Calculating Total Duration

Used Python's `datetime` and `dateutil.relativedelta` to calculate the duration of each anime in months.

Created a new column:

`Months`

### 6. Anime Data Analysis

Performed queries to answer different questions:

- Which anime has the highest score?
- What are the top 5 highest-scoring anime?
- Which anime has the highest episode count?
- What are the top 5 anime based on episode count?
- Which anime has the longest running duration?

Used Pandas operations such as filtering, sorting, and maximum-value selection.

## 🔍 Key Findings

Some interesting results from the dataset:

- **Highest-scoring anime:** Fullmetal Alchemist: Brotherhood (9.10).
- **Highest episode count:** Gintama (201 episodes).
- **Longest-running anime:** Ginga Eiyuu Densetsu (111 months).

These findings are based on the dataset included in this project.

## 🚀 How to Run the Project

### Option 1: Google Colab

1. Open the Jupyter Notebook.
2. Upload the CSV dataset.
3. Run the notebook cells sequentially.

### Option 2: Run Locally

Clone the repository:

```bash
git clone https://github.com/AnshuShree2004/Anime-Feature-Extraction-Project.git
```

Navigate to the project directory:

```bash
cd Anime-Feature-Extraction-Project
```

Install the required libraries:

```bash
pip install pandas numpy python-dateutil jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `FeatureExtraction.ipynb` and execute the cells.

**Note:** Update the CSV file path in the notebook according to your local directory.




