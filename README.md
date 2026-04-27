import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# -------------------------------
# Step 1: Generate Sample Data
# -------------------------------
np.random.seed(42)

students = [f"Student_{i}" for i in range(1, 21)]

data = {
    "Name": students,
    "Math": np.random.randint(40, 100, 20),
    "Science": np.random.randint(40, 100, 20),
    "English": np.random.randint(40, 100, 20),
    "Computer": np.random.randint(40, 100, 20)
}

df = pd.DataFrame(data)

# -------------------------------
# Step 2: Add Total & Average
# -------------------------------
df["Total"] = df.iloc[:, 1:].sum(axis=1)
df["Average"] = df["Total"] / 4

# -------------------------------
# Step 3: Statistical Analysis
# -------------------------------
print("Mean:\n", df.mean(numeric_only=True))
print("\nMedian:\n", df.median(numeric_only=True))
print("\nStandard Deviation:\n", df.std(numeric_only=True))

# -------------------------------
# Step 4: Identify Performance
# -------------------------------
top_students = df.sort_values(by="Total", ascending=False).head(3)
low_students = df.sort_values(by="Total").head(3)

print("\nTop Performers:\n", top_students[["Name", "Total"]])
print("\nLow Performers:\n", low_students[["Name", "Total"]])

# -------------------------------
# Step 5: Subject-wise Comparison
# -------------------------------
subject_means = df.iloc[:, 1:5].mean()

print("\nSubject-wise Average:\n", subject_means)

# -------------------------------
# Step 6: Visualization
# -------------------------------

# Bar Chart - Subject Average
subject_means.plot(kind='bar', title="Average Marks per Subject")
plt.ylabel("Marks")
plt.show()

# Line Plot - Student Average
df.plot(x="Name", y="Average", kind="line", title="Student Average Scores")
plt.xticks(rotation=45)
plt.show()

# Histogram - Total Marks Distribution
plt.hist(df["Total"], bins=5)
plt.title("Distribution of Total Marks")
plt.xlabel("Total Marks")
plt.ylabel("Number of Students")
plt.show()

# Pie Chart - Top 5 Students Contribution
top5 = df.sort_values(by="Total", ascending=False).head(5)
plt.pie(top5["Total"], labels=top5["Name"], autopct='%1.1f%%')
plt.title("Top 5 Students Performance Share")
plt.show()
