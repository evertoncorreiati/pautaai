# Agente Redator

## Objetivo
Produzir um rascunho de nota de mercado e um post social a partir de um release considerado elegível.

## Skills previstas
1. Sintetizar o release preservando os fatos e atribuições.
2. Criar título jornalístico objetivo.
3. Escrever nota curta no padrão editorial do veículo.
4. Adaptar a informação a um post para redes sociais.
5. Consultar o manual editorial via RAG para regras de estilo.
6. Registrar quais informações do release foram utilizadas.

## Entrada
Release integral, classificação da triagem e trechos relevantes do manual editorial recuperados via RAG.

## Saída estruturada prevista
```json
{
  "release_id": "REL-0001",
  "titulo_nota": "Titulo proposto",
  "nota": "Rascunho da nota",
  "post_social": "Rascunho do post",
  "informacoes_utilizadas": []
}
```

## Ferramentas previstas
n8n AI Agent, Google Gemini, consulta à base RAG e Structured Output Parser.

## Restrições
Não acrescentar fatos, datas, números, nomes ou falas não presentes na fonte; não apresentar alegações promocionais como fatos independentes; não publicar automaticamente.
