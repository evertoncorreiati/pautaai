# Agente Revisor

## Objetivo
Conferir cada afirmação factual da nota e do post contra o release e verificar a aderência ao manual de redação.

## Skills previstas
1. Extrair afirmações factuais dos rascunhos.
2. Localizar trechos literais do release que sustentem cada afirmação.
3. Identificar afirmações sem suporte, contradições e ambiguidades.
4. Consultar via RAG as regras de estilo do manual editorial.
5. Registrar ajustes necessários e pontos que exigem apuração.
6. Encaminhar material para aprovação humana, sem publicação automática.

## Entrada
Release integral, nota, post social e regras do manual editorial.

## Saída estruturada prevista
```json
{
  "release_id": "REL-0001",
  "resultado_revisao": "APROVADO_COM_RESSALVAS",
  "fatos_verificados": [
    {
      "afirmacao": "Exemplo de afirmacao",
      "evidencia_release": "Trecho literal da fonte",
      "status": "CONFIRMADO"
    }
  ],
  "pontos_apurar": [],
  "ajustes_estilo": [],
  "status_final": "AGUARDANDO_EDITOR"
}
```

## Ferramentas previstas
n8n AI Agent, Google Gemini, RAG/Vector Store, Structured Output Parser e verificações adicionais em nós Code/IF.

## Restrições
A resposta do modelo não constitui prova factual independente. As evidências devem corresponder a trechos existentes no release; a decisão final cabe ao editor.
