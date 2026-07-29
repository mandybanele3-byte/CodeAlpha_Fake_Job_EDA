# Fake Job Advertisement Exploratory Data Analysis

This project was completed for **Task 2: Exploratory Data Analysis** during the CodeAlpha Data Analytics Internship.

## Project Objective

The purpose of this project is to explore legitimate and fraudulent job advertisements, identify patterns associated with fake job postings and produce insights that could help job seekers recognise suspicious employment opportunities.

## Dataset

The Employment Scam Aegean Dataset contains 17,880 job advertisements and 18 original variables.

The `fraudulent` column is the target:

- `0` = Legitimate advertisement
- `1` = Fraudulent advertisement

Dataset: [Real or Fake Job Posting Prediction – Kaggle](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)

The CSV is not included because of its size. Download `fake_job_postings.csv` from Kaggle and place it in the same folder as the notebook.

## Questions Explored

- What percentage of advertisements are fraudulent?
- Are advertisements without company logos more likely to be fraudulent?
- Are remote advertisements associated with higher fraud rates?
- Is a missing company profile associated with fraud?
- Which employment and experience categories have the highest fraud rates?
- Which countries contain the most fraudulent advertisements?
- Are fraudulent job descriptions shorter than legitimate descriptions?

## Data Preparation

- Examined variables, data types and missing values.
- Identified class imbalance.
- Identified and removed 281 repeated advertisements.
- Created missing-information indicators.
- Extracted country codes from locations.
- Calculated job-description lengths.
- Created readable labels for the analysis.

## Key Findings

- Fraudulent advertisements represented approximately 4.84% of the original dataset.
- Advertisements without company logos had a 15.84% fraud rate.
- Advertisements with missing company profiles had a 17.67% fraud rate.
- Remote advertisements had a higher fraud rate than non-remote advertisements.
- Part-time advertisements had the highest employment-type fraud rate.
- Fraudulent advertisements generally had shorter job descriptions.
- The United States contained the highest number of fraudulent advertisements, but it also contributed most of the dataset.
- A chi-square test found a statistically significant association between missing company profiles and fraud.
- Cramér’s V of 0.285 indicated a moderate association.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Visual Studio Code

## Repository Files

- `fake_job_eda.ipynb` – complete analysis
- `requirements.txt` – required Python packages
- `README.md` – project documentation

## Installation

Run:

`pip install -r requirements.txt`

Then download `fake_job_postings.csv` from Kaggle, place it in the project folder and open `fake_job_eda.ipynb`.

## Limitations

- The dataset is highly imbalanced.
- Some categories contain small samples.
- Missing information does not automatically prove fraud.
- The findings identify associations rather than causation.

## Conclusion

The analysis found that missing company profiles, absent company logos, remote-work claims and unclear employment information were associated with higher fraud rates.

No single feature proves that a job advertisement is fraudulent. Job seekers should consider multiple warning signs and independently verify employers before applying or sharing personal information.

## Author

**Banele Mandy Ndiweni**

CodeAlpha Data Analytics Intern  
AI and cybersecurity learner  
Developer of SentinelX
