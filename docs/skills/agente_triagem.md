# Agente de Triagem

## Objetivo
Classificar cada release antes da redação, de acordo com editoria, relevância e risco de conteúdo publicitário disfarçado.

## Skills previstas
1. Identificar a editoria: agências, anunciantes, campanhas, tecnologia e inovação, mídia e veículos, profissionais e carreira, eventos e premiações.
2. Avaliar relevância jornalística e justificar o resultado com informações do release.
3. Distinguir notícia, conteúdo promocional e casos indeterminados.
4. Identificar ausência de informações essenciais e solicitar avaliação humana.
5. Encaminhar releases elegíveis ao redator e casos duvidosos ao editor.

## Entrada
JSON com `release_id`, `titulo_original`, `empresa` e `texto_release` integral.

## Saída estruturada prevista
```json
{
  "release_id": "REL-0001",
  "editoria": "Agencias",
  "relevancia": "ALTA",
  "classificacao": "JORNALISTICO",
  "justificativa": "Anuncio de nova conta",
  "seguir_redacao": true,
  "pontos_atencao": []
}
```

## Ferramentas previstas
n8n AI Agent, Google Gemini, Structured Output Parser e roteamento condicional do n8n.

## Restrições
Não inventar informações, não confundir autopromoção com evidência jornalística e não encaminhar casos indeterminados automaticamente para publicação.
