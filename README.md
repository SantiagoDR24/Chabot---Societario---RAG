# Chatbot Experto en Derecho Societario

Chatbot RAG con n8n que responde consultas sobre derecho societario.

## Requisitos
- n8n
- API Key de OpenAI
- Cuenta de Supabase
- Bot de Telegram

## Instalación

### 1. Crear tabla en Supabase
```sql
create table sociedades_rag (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1536)
);

create index on sociedades_rag 
using ivfflat (embedding vector_cosine_ops)
with (lists = 100);
```

### 2. Importar workflow
- Descarga el JSON
- En n8n: Import from File
- Los nodos aparecerán con errores (normal)

### 3. Configurar credenciales
Crea estas credenciales en n8n (Settings → Credentials):
- OpenAI API
- Supabase (con service role key)
- Telegram Bot Token

Luego asígnalas a cada nodo con error.

### 4. Activar
Click en "Active"

## Uso
**Ingestar**: POST al webhook con `{"body": "tu contenido"}`  
**Consultar**: Envía mensajes a tu bot de Telegram
