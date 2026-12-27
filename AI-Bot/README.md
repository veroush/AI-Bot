# AI-Bot project

This project contains data and supporting materials for the Hakrinbank missed-payment assignment:

- `15-hakrinbank-betalingsachterstand/` - datasets and the detailed Dutch assignment/dataset guide.
- `Interview met de docent.txt` - interview notes.
- `Leerstof van de docent.txt` - course material.
- `Verslag AI-Bot.docx` - report template or draft.

It is a data-analysis project, not a standalone application or web service.

## Use the project

### Option 1: Inspect the data in Excel

Open one of these CSV files in Excel or LibreOffice Calc:

- `15-hakrinbank-betalingsachterstand\leningen_groep_a.csv`
- `15-hakrinbank-betalingsachterstand\leningen_groep_b.csv`
- `15-hakrinbank-betalingsachterstand\leningen_historie_24m.csv`

Use only one of the two group files for the main assignment. Both group files and the historical file are described in `15-hakrinbank-betalingsachterstand\README.md`.

### Option 2: Analyze in Python

Install Python 3, then open a terminal/PowerShell in the project folder and install the useful packages:

```powershell
cd "C:\Users\ramji\Downloads\AI-Bot"
python -m pip install pandas scikit-learn matplotlib jupyter
```

Start Jupyter Notebook:

```powershell
jupyter notebook
```

Then use this starting code inside a notebook:

```python
import pandas as pd

df = pd.read_csv(
    "15-hakrinbank-betalingsachterstand/leningen_groep_a.csv"
)

print(df.shape)
print(df["gemist"].value_counts())
print(df.isna().sum())
```

Replace `leningen_groep_a.csv` with `leningen_groep_b.csv` if you are assigned to group B. For the 24-month historical analysis, use `leningen_historie_24m.csv`; the detailed README contains loading and time-split examples.

Alternatively, open this project in Visual Studio Code and install the Python and Jupyter extensions. Select a Python interpreter, create a notebook or Python file, and run it from the project folder.

## Share it with friends

### GitHub: best for collaborative inspection and testing

1. Create an empty repository on GitHub. Do not initialize it with a README if you will push this existing project.
2. In GitHub Desktop or VS Code's Source Control view, publish this folder to that repository.

Or, in PowerShell from the project folder:

```powershell
cd "C:\Users\ramji\Downloads\AI-Bot"
git init
git add .
git commit -m "Initial project"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Replace `USERNAME` and `REPOSITORY` with the GitHub values you created. If Git asks for authentication, use GitHub's browser sign-in or a personal access token.

- Public repository: anyone can view it.
- Private repository: invite friends under the repository's **Settings > Collaborators** page.
- Send friends the repository URL and direct them to this README.

GitHub is most appropriate when friends should make changes and submit pull requests. For read-only testing, a private repository plus collaborator/viewer access is sufficient.

### ZIP or cloud share: simplest for a quick review

1. Zip the `AI-Bot` folder.
2. Send it through email, OneDrive, Google Drive, or another approved file-sharing service.
3. Ask the recipient to extract the ZIP and follow the instructions above.

For a cloud share, limit access to specific people and set whether they may view or edit. Microsoft OneDrive and Google Drive can create a private link for selected recipients. Avoid a public "anyone with the link" setting if the project or assignment is restricted.

## Before sharing

- Remove passwords, API keys, tokens, and personal or confidential information.
- Confirm that the data and assignment materials may be shared with your intended audience.
- Prefer a ZIP or private GitHub repository if the project is for a closed class or client group.
