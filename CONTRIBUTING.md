# Team Contribution Guide

## Before you start

1. Clone the repository.
2. Download the shared dataset and place it at `data/raw/propertyfinder_egypt.csv`.
3. Create a virtual environment and install `requirements.txt`.
4. Read the relevant individual notebook and agree on feature definitions with the team.

## Branch workflow

```bash
git checkout main
git pull origin main
git checkout -b member-1-eda
```

After completing your work:

```bash
git add notebooks/individual/Member_1_Data_Understanding_EDA.ipynb
git commit -m "Complete dataset EDA"
git push -u origin member-1-eda
```

Then open a Pull Request on GitHub and ask another teammate to review it. Replace the branch and notebook names with your own assignment.

## Notebook rules

- Restart the kernel and run all cells before opening a Pull Request.
- Keep outputs reasonably small; clear huge outputs before committing.
- Do not edit another member's notebook without coordinating first.
- Avoid editing the same final notebook simultaneously.
- Merge reviewed work into the two notebooks under `notebooks/final/`.
- Use relative paths, not personal computer paths.
- Do not commit the raw CSV or generated intermediate datasets.

## Commit message examples

- `Add initial data quality analysis`
- `Implement K-Means clustering`
- `Evaluate Agglomerative Clustering`
- `Add Random Forest regression`
- `Integrate final clustering notebook`
