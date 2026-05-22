# README

# How to Clone This Repository for a New Project

This guide explains how to use this repository as a template for a new project.


## 0. Create a new GitHub repository

On GitHub:
- Create a new repository named `NewProjectName`
- **Do NOT initialize it with a README, .gitignore, or license**
- Keep it completely empty

## 1. Clone the template repository

```bash
cd ~/Repos
git clone https://github.com/HaediThelen/RWE-Template.git NewProjectName
cd NewProjectName
```

## 2. Reset Git history (important)

This removes the template’s commit history so the new project starts clean.

```bash
rm -rf .git
git init
```

## 3. Set the main branch

```bash
git branch -M main
```

## 4. Connect to the new GitHub repository

```bash
git remote add origin https://github.com/HaediThelen/NewProjectName.git
```

Verify:

```bash
git remote -v
```

## 5. Create the initial commit

```bash
git add .
git commit -m "Initialize project from template"
```

## 6. Push to GitHub

```bash
git push -u origin main
```

## 7. Update `.gitignore`

Make sure `.gitignore` includes common system and R files:

```
.DS_Store
.Rhistory
.RData
.Rproj.user/
*.log
```

Then run:

```bash
git add .gitignore
git commit -m "Update gitignore"
git push
```


## 8. Final check

Confirm everything is pointing to the correct repository:

```bash
git remote -v
git status
```

## Notes

- This workflow ensures each project starts with a clean Git history
- Only the template files are copied; no prior commit history is preserved
- Always verify the remote before pushing


## Background

This repository complements the `Let's git it started` introduction to
git for reproducible analytic workflows in real-world evidence (RWE)
studies.<sup>1</sup>

1. Weberpals J, Wang SV. The FAIRification of research in real-world
evidence: A practical introduction to reproducible analytic workflows
using Git and R. Pharmacoepidemiol Drug Saf. Published online January 3,
2024.
[doi:10.1002/pds.5740](https://onlinelibrary.wiley.com/doi/10.1002/pds.5740)

<u>Note</u>: This is an example repository based on the HARPER
template<sup>2</sup> (available under
[gitlab-scm.partners.org/drugepi/harper](https://gitlab-scm.partners.org/drugepi/harper))
that uses a toy example to demonstrate the composition of a potential
RWE study repository and how to version-control and track changes.

