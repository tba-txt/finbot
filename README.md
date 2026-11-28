# FinBot

Assistente educacional sobre investimentos no Brasil com FastAPI, Streamlit, LangGraph, MongoDB, Langfuse, ferramentas de dados de mercado e RAG.

## Requisitos

- Python 3.12
- Chaves de API e conexão MongoDB configuradas no `.env` (veja `.env.example`)

## Configuração local

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
pip install -r frontend/requirements.txt
Copy-Item .env.example .env
```

## Execução

1. Indexar os documentos no MongoDB:
   ```powershell
   python -m scripts.indexar
   ```
2. Publicar os prompts no Langfuse (opcional):
   ```powershell
   python -m scripts.publicar_prompts
   ```
3. Subir a API:
   ```powershell
   uvicorn app.main:app --reload
   ```
4. Subir o front-end (em outro terminal):
   ```powershell
   streamlit run frontend/streamlit_app.py
   ```

## Testes

```powershell
pytest -v
```
