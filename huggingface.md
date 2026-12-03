# Hugging Face

We keep trained model weights on our Hugging Face organisation [AI-MED-AGH](https://huggingface.co/AI-MED-AGH), **not in git**.

## Why Hugging Face?

- Git is not made for large binary files - they bloat the repository and stay in its history forever.
- Hugging Face is built for hosting models: it handles large files, versioning and model cards (README for the model).
- Weights are easy to download from code (e.g. with the `huggingface_hub` library) and easy to share with others.

In the project's README, link to the model on Hugging Face and describe how to download it.

## Access

To upload anything to our Hugging Face organisation, ask for access one of:

- Dominik Zawlocki
- Piotr Matusiewicz
