Recipes for Specific Tasks

### Create a New Datamart ###

We will use a new Streamlit dashboard as an example application.

1. Copy the template for a new Streamlit dashboard project

```
git clone https://github.com/pullmanregional/streamlit.git
cd streamlit
cp -r template mydashboard
```

2. Create a standard `prefect/` directory if your project doesn't have one. The Streamlit project template includes this.

```
mkdir prefect
touch prefect/Pipfile
touch prefect/.env.dev
touch prefect/.dev.prod
touch prefect/flow.py
touch prefect/ingest_datamart.py
```