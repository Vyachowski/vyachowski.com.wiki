# Branch Naming Convention

- **feature** is for adding, refactoring or removing a feature
- **bugfix** is for fixing a bug
- **hotfix** is for changing code with a temporary solution and/or without following the usual process (usually because of an emergency)
- **test** is for experimenting outside of an issue/ticket
- kebab case
- no ref by default
- e.g. ```git branch test/refactor-components-with-atomic-design```

# Commit Naming Convention

A commit message should start with a category of change. You can pretty much use the following 4 categories for everything: feat, fix, refactor, and chore.

- **feat** is for adding a new feature
- **fix** is for fixing a bug
- **refactor** is for changing code for peformance or convenience purpose (e.g. readibility)
- **chore** is for everything else (writing documentation, formatting, adding tests, cleaning useless code etc.)
- e.g. ```git commit -m 'feat: add new button component; add new button components to templates'```
