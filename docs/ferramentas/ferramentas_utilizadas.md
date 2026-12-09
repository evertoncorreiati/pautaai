# Ferramentas e tecnologias

> Relação de tecnologias **previstas na arquitetura**.

| Ferramenta / recurso | Papel no NewsFlow AI | Situação no Checkpoint 1 |
|---|---|---|
| n8n (instalação local) | Orquestração e automação dos seis workflows | Ambiente definido |
| n8n Form Trigger | Receber os press releases pelo formulário | Planejado |
| Execute Sub-workflow | Comunicar workflows independentes | Planejado |
| AI Agent (n8n) | Executar os três agentes especializados | Planejado |
| Google Gemini | Modelo de linguagem para triagem, redação e revisão | Escolhido; integração planejada |
| Structured Output Parser | Padronizar as respostas em JSON | Planejado |
| IF / Switch / Code (n8n) | Validações, decisões, checagem de evidências e tratamento de erros | Planejado |
| RAG (Retrieval-Augmented Generation) | Recuperar orientações relevantes do manual editorial | Planejado |
| Vector Store persistente (tecnologia a definir) | Armazenar embeddings do manual editorial | Em definição |
| Modelo de embeddings (a definir) | Vetorizar documentos e consultas | Em definição |
| Google Sheets | Registrar releases, pautas, produções, revisões e status | Planejado |
| GitHub | Publicar arquitetura, documentação e versões do TCC | Destino do Checkpoint 1 |
| Draw.io / diagrams.net | Criar e editar o fluxograma técnico | Ferramenta de documentação |

## Justificativas técnicas

- **Arquitetura modular:** facilita testes isolados, manutenção e reprocessamento.
- **RAG:** consulta a regras do manual sem depender exclusivamente de instruções longas no prompt.
- **Saída estruturada:** permite validação e transferência de dados entre workflows.
- **Google Sheets:** fornece rastreabilidade dos status e uma pauta simples para o protótipo.
- **Revisão humana:** impede publicação automática de conteúdo não verificado.

## Base de conhecimento prevista
Manual editorial simulado, exemplos de notas e 30 releases fictícios. Os releases serão fontes primárias de verificação factual; o RAG do manual será utilizado para regras de estilo, não para criar novos fatos.
