# Git and GitHub

All development is version-controlled using Git. We keep our repositories on our official GitHub organisation [AI-MED-AGH](https://github.com/AI-MED-AGH/).

## Workflow

Our standard workflow is **GitHub Flow** (read more [HERE](https://docs.github.com/en/get-started/using-github/github-flow)). It keeps `main` branch clean and makes code review easy.

1. **Branch** - for each change (new feature, bug fix, etc.) create a new branch from `main`
2. **Commit** - make regular, readable commits while working
3. **Pull Request** - open a PR when the code is ready for review, or earlier if you need discussion or help
4. **Review & Merge** - at least one person who did NOT write the change reviews it; apply fixes if needed, then merge into `main`
5. **Delete** - delete the branch after merging. Further changes go on a new branch

**No direct commits to `main`**!

## Issues

GitHub issues should be used to specify what yet needs to be done in the project. They should be created for any bug that has been found, and new feature proposals. Each branch should be created in relation to one issue: i.e. one issue is resolved by one branch, which is merged in one Pull Request.

## .gitignore

Things that should NEVER enter git:

- python virtual environment (e.g. `.venv` folder)
- `.idea` folder (created by PyCharm)
- `__pycache__` folder
- `.env` file
- Datasets, especially patient / medical data - **regardless of format** (also CSV, JSON, etc.)
- Model weights and checkpoints (e.g. `.pt`, `.pth`, `.ckpt`, `.onnx`) - keep them on [Hugging Face](huggingface.md) instead
- Other binary files (e.g. zip, spreadsheets, DICOM)
	- Exception: images used for documentation (e.g. readme, code documentation) - but be conservative with their amount.

Remember that a file removed in a later commit **stays in git history** - it is very hard to clean up afterwards.
