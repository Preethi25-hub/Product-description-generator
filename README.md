# Product Description Generator

Product Description Generator is a tool that drafts e-commerce product descriptions from a product's name, category, features and target audience. You can choose the tone, and it uses the Llama 3.2 AI model through Ollama, with a simple template as a backup. It comes as a web page and a Python app that can also process many products from a CSV file. It was built with help from an AI assistant, and descriptions should be reviewed before use.

## Why this project
Online shops list many products, and writing each description by hand takes time. This tool gives a quick first draft that a person can check and edit.

## How it works
1. Enter the product name, category, features (separated by `;`) and target audience.
2. Choose a tone: professional, friendly, luxury or playful.
3. The details are turned into a prompt for the AI model.
4. The model writes the description. If it is not reachable, a template is used.
5. The result shows its word count and feature coverage (how many features appear word for word).

## How to run
- Web page: open `product_description_generator.html` in a browser.
- Python app: `pip install streamlit pandas requests`, then `streamlit run product_description_generator.py`.
- AI model: install Ollama and run `ollama pull llama3.2`.

## Future improvements
Support more languages, add SEO keywords and improve the quality checks.
