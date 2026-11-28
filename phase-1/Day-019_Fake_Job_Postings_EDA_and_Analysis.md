
Day-019: Fake Job Postings Dataset

Three Findings:
1. I compared required_experience with fraudulent to understand how fake and genuine job postings are distributed across experience levels.
2. I compared employment_type with fraudulent to explore which employment categories had more fake postings.
3. I compared required_education and telecommuting with fraudulent to look for differences between fake and genuine job postings.

One Data Quality Issue:
The required_experience column contained missing values. Since it was a categorical column, using mean() was not possible. I handled the missing values using "Unknown".

Three-Line Reflection:
What I built: I built an EDA notebook and created Seaborn countplots to compare genuine and fraudulent job postings.

What broke: My attempt to fill missing values with mean() failed because required_experience contained text instead of numerical values.

What I learned: I learned how to handle missing categorical values and use countplot() with hue to compare two groups.
