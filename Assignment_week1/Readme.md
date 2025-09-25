Setup
Install: pip install -U langchain langchain-openai langchain-community duckduckgo-search mlflow python-dotenv

Env vars: set AZURE_OPENAI_KEY, AZURE_OPENAI_ENDPOINT, AZURE_OPENAI_API_VERSION, and AZURE_OPENAI_DEPLOYMENT (chat deployment name).

Optional MLflow: set MLFLOW_TRACKING_URI (e.g., sqlite:///mlruns.db) and MLFLOW_EXPERIMENT_NAME