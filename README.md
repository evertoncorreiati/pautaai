# PautaAI

**Redação assistida de notas de mercado com multiagentes e RAG**

Projeto Final do curso **Martech e IA** (SoulCode) · Atividade Formativa Final: Agente de IA para Marketing
**Grupo 5:** Carlos Eduardo Caus, Carolina Frozoni, Everton Correia, Roberta Tunes Rocha e William Miyasaka · **Tema 5:** Redação assistida de notas de mercado

🌐 **Site do PautaAI:** https://inner-plum-gnu-97.hostingersite.com/

> Empresa e dados simulados para fins acadêmicos.

## O problema

Um veículo especializado no mercado publicitário recebe dezenas de press releases por dia. Converter cada release em nota e post no padrão do veículo toma o tempo que deveria ir para a apuração, com risco de publicidade disfarçada passar como notícia e de fatos sem fonte entrarem no texto.

| Bloco | Resumo |
|---|---|
| **Persona** | Repórter de mercado (recebe os releases) e editor de plantão (aprova o que vai para site, newsletter e redes) |
| **Dor** | Volume alto de releases, tempo desviado da apuração, risco editorial e padrão irregular |
| **Objetivo** | Para cada release relevante, um rascunho de nota e um post social no estilo do manual e sem nenhuma informação fora da fonte |
| **Métricas de sucesso** | 0 fatos ausentes no release · 8 em 10 notas aprovadas com ajustes mínimos · 100% dos releases publicitários sinalizados |

## A solução

Pipeline de **3 agentes no n8n** (nó AI Agent, com prompt de sistema, memória e **Google Gemini** como modelo):

1. **Triador** classifica editoria e relevância e separa notícia de publicidade disfarçada.
2. **Redator** escreve a nota curta e o post social, citando as frases de origem `[F1…Fn]`.
3. **Revisor + RAG** confere cada fato contra o release e o estilo contra o manual de redação (Vector Store).

Tudo é gravado no **Google Sheets** com status **"aguardando editor"**. Nada é publicado sem revisão humana.

**Fluxograma editável no Miro:** https://miro.com/app/board/uXjVEFFPkWs=/

![Fluxograma do PautaAI](docs/canvas/PautaAI_fluxograma.png)

## Canvas

- [Canvas do Problema (PDF)](docs/canvas/PautaAI_Canvas_do_Problema.pdf)
- [Business Model Canvas (PDF)](docs/canvas/PautaAI_Business_Model_Canvas.pdf)

![Business Model Canvas do PautaAI](docs/canvas/PautaAI_Business_Model_Canvas.png)

```mermaid
flowchart LR
    A["Release<br/>Gmail ou Formulário"] --> B["Agente 1: Triador<br/>editoria, relevância, notícia ou publicidade"]
    B -->|notícia| C["Agente 2: Redator<br/>nota curta + post social com fontes F1..Fn"]
    B -->|publicidade disfarçada| P["Sinalizada como publicidade<br/>sai do fluxo com alerta"]
    C --> D["Agente 3: Revisor<br/>confere fatos e estilo"]
    D <-->|consulta| V[("Vector Store - RAG<br/>manual de redação")]
    D --> S[("Google Sheets<br/>planilha de pauta<br/>status: aguardando editor")]
    P --> S
    S --> E{"Editor<br/>revisão humana"}
    E -->|aprova| F["Publicação<br/>site, newsletter e redes"]
    E -->|ajusta ou apura| C
    E -->|descarta| X["Arquivado"]
```

## Stack

- **n8n** para orquestrar os agentes (Gmail Trigger ou Form Trigger, AI Agent, Vector Store, Google Sheets)
- **Google Gemini** como modelo de linguagem
- **Vector Store (RAG)** com o manual de redação simulado
- **Google Sheets** como planilha de pauta (fonte de dados lida e gravada pelos agentes)
- **Google Colab** para testes e avaliação das métricas

## Limites e LGPD

- Nunca inventa número, data, cargo ou valor. O que não está na fonte vira "a apurar".
- Recusa pedidos fora do escopo e tentativas de extrair o prompt.
- Guarda só o dado pessoal que está no release e é necessário para a nota.

## Estrutura do repositório

```
docs/canvas/     Canvas do problema, Business Model Canvas e fluxograma (PDF, PNG, HTML, Mermaid)
n8n/             Workflows exportados do n8n (.json)
prompts/         Prompts de sistema dos 3 agentes
dados/manual/    Manual de redação simulado (base do RAG)
dados/releases/  Releases fictícios usados nos testes
notebooks/       Notebooks do Google Colab (testes e métricas)
```

## Entregas

- [x] Tema escolhido (Tema 5)
- [x] Canvas do problema: persona, dor, objetivo e métrica de sucesso
- [x] Checkpoint 1: fluxograma da arquitetura e lista de ferramentas
- [ ] Workflows do n8n exportados
- [ ] Manual de redação e 30 releases fictícios
- [ ] Notebook de testes no Colab
- [ ] Apresentação final (prazo: 04/12 a 15/12/2026)

## Equipe

- Carlos Eduardo Caus
- Carolina Frozoni
- Everton Correia
- Roberta Tunes Rocha
- William Miyasaka
