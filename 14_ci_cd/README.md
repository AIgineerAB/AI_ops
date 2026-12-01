# CI/CD using Github Actions on Ragbit project

**part 1 - overview of github actions and CI/CD**

<a href="https://youtu.be/UdZ6vaz0c2o" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/ci_cd/github_actions_overview.png?raw=true" alt="github actions ci cd overview" width="600">
</a>

**part 2 - CI with Github Actions**

<a href="https://youtu.be/qDODxrPKbQg" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/ci_cd/ci_rag.png?raw=true" alt="CI for linting and testing" width="600">

**part 3 - CD with Github Actions - ACR and Webapp**

<a href="https://youtu.be/eYAf7D_HJio" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/ci_cd/cd_rag_1.png?raw=true" alt="CD for deploying to Azure" width="600">
</a>

**part 4 - CD with Github Actions - ACA with Managed Identity**

<a href="https://youtu.be/caPM_N5Y6P0" target="_blank">
  <img src="https://github.com/kokchun/assets/blob/main/ci_cd/rag_cd_2.png?raw=true" alt="CD for deploying to Azure" width="600">
</a>

## Setup 

Install ruff to your dev packages - go to the root of your repo and run 

```bash
uv add --dev ruff
```

Also add pre-commit to your pyproject.toml and the following 

```toml
[dependency-groups]
dev = ["ruff>=0.17.6", "pre-commit"]

[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = [
    "E",  # pycodestyle errors, E501 line too long, E711 comparison to None
    "F",  # pyflakes, F401 - imported but unused, F841 - local variable assigned but not used
    "I",  # import sorting
    "B",  # bugbear - design problems
    "UP", # pyupgrade - modernize code
]
```

Then to install pre-commit 
```bash
uv sync --all-packages
```

Now add the rules to .pre-commit-config.yaml in the root and install the pre-commit hooks 
```bash
uv run pre-commit install
```


