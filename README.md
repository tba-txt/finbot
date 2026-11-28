# FinBot

Assistente educacional sobre investimentos no Brasil.

## Requisitos

- Python 3.12
- Chaves de API configuradas no `.env` (veja `.env.example`)

## Como configurar no Windows

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
Copy-Item .env.example .env
```

## Como executar os testes

```powershell
pytest -v
```
