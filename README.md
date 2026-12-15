# PautaAI

**Redação assistida de notas de mercado com multiagentes e RAG**

Projeto Final do curso **Martech e IA** (SoulCode) · Atividade Formativa Final: Agente de IA para Marketing
**Grupo 5:** Carlos Eduardo, Carolina Frozoni, Everton Correia, Roberta Tunes · **Tema 5:** Redação assistida de notas de mercado.

Segue o link da apresentação do nosso trabalho. A demo está na página 8 = www.


# PautaAI

**Redação assistida de notas de mercado com multiagentes e RAG**

Projeto Final do curso **Martech & IA** (SoulCode) · Atividade Formativa Final: Agente de IA para Marketing · **Grupo 5:** Carlos Eduardo, Carolina Frozoni, Everton Correia, Roberta Tunes · **Tema 5:** Redação assistida de notas de mercado.

📊 [Apresentação do projeto](COLE_AQUI_O_LINK_DOS_SLIDES) (a demo está na página 8)

## Documento do Projeto

[Relatório de Desenvolvimento do PautaAI (PDF)](docs/NOME_DO_ARQUIVO.pdf): problema e objetivos, planejamento, desenvolvimento do workflow, testes, métricas e segurança editorial.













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

**Workflow implementado no n8n** (clique na imagem para ampliar)

<a href="https://raw.githubusercontent.com/evertoncorreiati/pautaai/main/docs/canvas/fluxo-n8n.png">
  <img src="docs/canvas/fluxo-n8n.png" width="100%" alt="Workflow do PautaAI no n8n">
</a>

## Canvas

<a href="docs/canvas/PautaAI_Canvas_do_Problema.pdf">
  <img src="docs/canvas/PautaAI_Canvas_do_Problema.png" width="100%" alt="Canvas do Problema do PautaAI">
</a>

<sub>Clique na imagem para abrir a versão em PDF.</sub>

## Documento do Projeto

- [Relatório de Desenvolvimento do PautaAI (PDF)](docs/documento_do_projeto/Pauta_AI_Documento_do_Projeto.pdf): problema e objetivos, planejamento, desenvolvimento do workflow, testes, métricas e segurança editorial.

## Stack

- **n8n** para orquestrar os agentes (Gmail Trigger ou Form Trigger, AI Agent, Vector Store, Google Sheets)
- **Google Gemini** como modelo de linguagem
- **Vector Store (RAG)** com o manual de redação simulado
- **Google Sheets** como planilha de pauta (fonte de dados lida e gravada pelos agentes)
- **Google Colab** para testes e avaliação das métricas

## Ferramentas previstas

| Ferramenta | Aplicação |
|---|---|
| **n8n Desktop/local** | Automação e orquestração dos workflows |
| **Google Gemini** | Modelo de IA para os três agentes |
| **n8n Form Trigger** | Recebimento de press releases |
| **AI Agent (n8n)** | Execução dos agentes especializados |
| **RAG / Vector Store** | Recuperação das regras do manual editorial |
| **Google Sheets** | Gestão da pauta e acompanhamento editorial |
| **Google Colab** | Testes e avaliação das métricas |
| **GitHub** | Versionamento e documentação do TCC |

## Skills dos agentes

Neste projeto, *Skills* são as competências e capacidades operacionais de cada agente.

| Agente | Skills |
|---|---|
| **Triador** | Classificação de editoria, análise de relevância, identificação de conteúdo promocional e encaminhamento editorial |
| **Redator** | Síntese de releases, escrita de notas, produção de posts sociais, adaptação ao manual e preservação dos fatos |
| **Revisor** | Verificação factual, rastreamento de evidências, consulta RAG, revisão de estilo e identificação de pontos a apurar |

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
- [x] Canvas do problema: persona, dor, objetivo e métrica de sucesso (07/12)
- [x] Fluxograma da arquitetura, lista de ferramentas e Skills dos agentes (07/12)
- [x] Prompt de sistema dos 3 agentes (08/12)
- [x] MVP ponta a ponta: workflow do n8n, manual de redação e releases fictícios (09/12)
- [x] Tabela de testes (10/12)
- [x] Versão final congelada (11/12)
- [x] Documento do projeto e slides (14/12)
- [x] Demo gravada (14/12)
- [ ] Apresentação final (16/12)


## Quem fez o PautaAI
<sub>Grupo 5 · Tema 5: Redação assistida de notas de mercado</sub>

<table>
  <tr>
    <td align="center" width="25%">
      <img src="https://github.com/carloseduardocaus.png" width="100"><br>
      <b>Carlos Eduardo</b><br>
      <a href="https://github.com/carloseduardocaus">GitHub</a> | <a href="https://www.linkedin.com/in/carloseduardocaus/">LinkedIn</a>
    </td>
    <td align="center" width="25%">
      <img src="https://github.com/cfrozoni.png" width="100"><br>
      <b>Carolina Frozoni</b><br>
      <a href="https://github.com/cfrozoni">GitHub</a> | <a href="https://www.linkedin.com/in/carolina-frozoni-18512550/">LinkedIn</a>
    </td>
    <td align="center" width="25%">
      <img src="https://github.com/evertoncorreiati.png" width="100"><br>
      <b>Everton Correia</b><br>
      <a href="https://github.com/evertoncorreiati">GitHub</a> | <a href="https://www.linkedin.com/in/everton-correia">LinkedIn</a>
    </td>
    <td align="center" width="25%">
      <img src="https://github.com/betatunes2610.png" width="100"><br>
      <b>Roberta Tunes</b><br>
      <a href="https://github.com/betatunes2610">GitHub</a> | <a href="https://www.linkedin.com/in/roberta-tunes-rocha/">LinkedIn</a>
    </td>
  </tr>
</table>

---

Projeto Final desenvolvido no Bootcamp Martech & IA | NEOOH (SoulCode Academy), dezembro de 2026.
