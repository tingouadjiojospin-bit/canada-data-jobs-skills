# What Skills Do Canadian Data Jobs Ask For?

A skills analysis of **13,070 data job postings in Canada (2023)**: Data Analyst, Data Scientist, Data Engineer, Business Analyst,
Machine Learning Engineer and Software Engineer. It answers three questions: which skills are asked the most, can the role be
predicted from the skills alone, and how well does a given profile match each role?

**Tools:** Python, pandas, scikit-learn (Random Forest, Logistic Regression, GridSearchCV), text processing of skill lists, matplotlib

📓 **[Open the notebook](canada_data_jobs_skills.ipynb)**

## Key findings

- **SQL (60%) and Python (57%)** are the two skills asked in most postings. Then come cloud platforms, **AWS (28%)** and **Azure (27%)**, and **Spark (23%)**.
- **Each role has its own toolkit:**
  - Data Analyst: SQL 63%, Python 38%, Excel 38%, Tableau 30%, Power BI 26%
  - Data Scientist: Python 72%, SQL 59%, R 33%, AWS 21%
  - Data Engineer: SQL 68%, Python 65%, Azure 40%, AWS 39%, Spark 36%
  - Machine Learning Engineer: Python 76%, PyTorch 44%, TensorFlow 43%
- **Reposts are common:** 18% of the postings were the same job on several job sites (16,029 postings before cleaning, 13,070 after).
- **19% of postings allow remote work**, and Toronto has the most postings after the ones with no city.

![Skills by role](assets/skills_by_role.png)

![Top skills](assets/top_skills.png)

## Can the skills predict the role?

A classifier receives only the list of skills of a posting (214 skills, one column each) and has to guess the role among 6 roles.

| Model | 5-fold CV macro F1 |
|-------|--------------------|
| **Random Forest** | **0.516** |
| Logistic Regression | 0.437 |

After tuning (GridSearchCV on depth and leaf size), the Random Forest gets on the test set: **accuracy 64%** (a model that always answers "Data Engineer" gets 47%), **macro F1 0.55**.

![Confusion matrix](assets/role_confusion.png)

**Data Engineer** postings are easy to recognise (F1 0.81) because of their cloud and pipeline tools.
Data Analyst and Business Analyst postings are often confused: they ask for almost the same skills (SQL, Excel, Power BI, Tableau).
The same job title can mean quite different work in different companies.

## Skill match: how well does my profile fit?

For each posting, the match is the share of its skills that a profile has. With my current skills
(Python, SQL, Excel, Power BI, Tableau, pandas, NumPy, scikit-learn, matplotlib, Git, Docker, SQLite):

| Role | Postings where I have at least half of the skills |
|------|-----------------------------------------|
| Data Analyst | 57% |
| Business Analyst | 54% |
| Data Scientist | 43% |
| Machine Learning Engineer | 23% |
| Data Engineer | 15% |
| Software Engineer | 13% |

![My match](assets/my_match.png)

**Next skill to learn** (largest gain in matching postings):
- Data Analyst: **R** (+5.6 points)
- Data Scientist: **R** (+9.6 points), then AWS
- Data Engineer: **Azure** (+9.6 points), then AWS and Spark

You can change `MY_SKILLS` in the notebook to test your own profile.

## Method

1. **Cleaning:** keep Canadian postings, remove reposts (same title, company and location), parse the skill lists, merge "Senior" titles with their role, extract the city.
2. **Skill frequency:** share of postings asking for each skill, overall and by role.
3. **Co-occurrence:** pairs of skills asked together in Data Analyst postings, with lift.
4. **Classification:** one-hot skills, stratified train/test split (80/20), Logistic Regression and Random Forest compared with 5-fold cross-validation, the best one tuned with GridSearchCV and tested once.
5. **Skill match:** share of each posting's skills covered by a profile, and a greedy search for the skill that adds the most matching postings.

## Limitations

- Postings are from 2023 and come from Google Jobs search results, not from every Canadian job board.
- Skills were extracted automatically from the job descriptions by the dataset author, so some skills can be missed. 11% of postings have no skill listed.
- Salary is given for only 3% of postings, so it is not analysed.

## Data

[data_jobs dataset](https://huggingface.co/datasets/lukebarousse/data_jobs) by Luke Barousse (Apache 2.0 license).
The Canadian subset used here is in `data/canada_data_jobs.csv`.

## How to run

~~~bash
pip install -r requirements.txt
jupyter notebook canada_data_jobs_skills.ipynb
~~~

## Author

**Jospin Ngouadjio** - [GitHub](https://github.com/tingouadjiojospin-bit) · [LinkedIn](https://www.linkedin.com/in/jospin-ngouadjio-06255618a)
