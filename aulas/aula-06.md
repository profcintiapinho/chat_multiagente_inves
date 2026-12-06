# Aula 6 — Multiagente: Router, subgrafos e Supervisor

> **Ao final desta aula** o FinBot será uma **equipe de especialistas**: um classificador escolhe, a cada pergunta, quem responde (mercado, conhecimento ou conversa). Cada especialista é um **subgrafo** com prompt e ferramentas próprios. Também implementamos o padrão **Supervisor** e medimos, com números reais, quando ele vale o custo extra.
>
> 🛠️ Deu erro? Consulte [Problemas comuns](problemas-comuns.md) e a tabela [Problemas desta aula](#-problemas-desta-aula), no fim desta página.

## Sumário

- Conceitos: por que multiagente, padrões de workflow e de arquitetura, Router × Supervisor, subgrafos
- Um prompt por especialista
- O grafo Router, com os especialistas como subgrafos
- API e front mostram qual agente respondeu (e por quê)
- O Supervisor e a comparação com o Router, com números medidos
- Experimentos, testes, commit e deploy

---

## Antes de começar: o FinBot da Aula 5 rodando

Antes de acrescentar coisas novas, confirme que o projeto está funcionando **como terminou a Aula 5**. Assim, se algo der errado hoje, você sabe que o problema é da Aula 6, e não de algo que já vinha quebrado.

**1. Abra o projeto e ative o ambiente virtual.** No VS Code, abra a pasta do projeto (**File → Open Folder**) e um terminal (**Terminal → New Terminal**). Depois:

```powershell
.\.venv\Scripts\Activate.ps1      # Linux/Mac: source .venv/bin/activate
```

O terminal deve mostrar `(.venv)` no começo da linha.

**2. Traga as últimas mudanças do GitHub**, caso tenha mexido no projeto em outro computador (ou o Streamlit tenha feito algum commit):

```powershell
git pull
```

**3. Confira as bibliotecas e os testes:**

```powershell
pip install -r requirements-dev.txt
pytest -v
```

Os testes das Aulas 1 a 5 devem passar (`26 passed`). Se algum falhar, resolva antes de seguir.

> ⏳ **Fez o Experimento 5 da Aula 5 (os PDFs da B3)?** Então o `pytest` fica bem mais lento. Desde a Aula 5, a fixture `falso` (no `conftest.py`) indexa a pasta `documentos/` **antes de cada teste**, e ler os dois PDFs leva alguns segundos. No nosso teste, os 26 testes das Aulas 1 a 5 passaram de **6 segundos** (só com os `.md`) para **quase 4 minutos** (com os PDFs). Cada teste novo soma mais alguns segundos. **Não está travado:** espere o resumo aparecer no fim.
>
> Quer rodar rápido? Mova os PDFs para fora de `documentos/` (por exemplo, para a Área de Trabalho), rode o `pytest` e depois devolva os PDFs à pasta. Os testes usam um MongoDB falso, em memória: tirar os PDFs da pasta **não** mexe no índice de verdade, no Atlas.

**4. Rode a API e a tela, em dois terminais** (abra o segundo no **+** do painel de terminais e ative o `.venv` nele também):

```powershell
# Terminal 1: a API (documentação em http://127.0.0.1:8000/docs)
uvicorn app.main:app --reload

# Terminal 2: a tela do chat (abre no navegador)
streamlit run frontend/streamlit_app.py
```

**5. Teste o que a Aula 5 entregou:**

- no Streamlit, pergunte "Quanto está a Selic hoje?": a resposta traz o valor do dia e cita o **Banco Central**;
- pergunte "Como funciona o FGC?": a resposta cita `[renda_fixa_cdi.md]`, o documento consultado pelo RAG;
- no Langfuse, o trace dessa pergunta mostra a ferramenta `buscar_documentos`.

| Se aparecer... | Provável causa | Veja |
|---|---|---|
| `401 Invalid API Key` | uma `GROQ_API_KEY` antiga nas variáveis do Windows, com prioridade sobre o `.env` | Rode `$env:GROQ_API_KEY = $null` no terminal e suba a API de novo |
| `ServerSelectionTimeoutError` | `MONGO_URL` errado no `.env`, ou a rede bloqueando o Atlas | Aula 3, Passo 1 |
| "Não encontrei isso nos documentos" para o FGC | os documentos não foram indexados neste banco | Aula 5, Passo 5: `python -m scripts.indexar` |
| `ModuleNotFoundError` | o `.venv` não está ativado neste terminal, ou faltou o `pip install` | itens 1 e 3 acima |
| `Erro ao falar com a API` no Streamlit | a API do Terminal 1 não está rodando | item 4 acima |

Deixe os dois terminais abertos: com o `--reload`, a API reinicia sozinha a cada arquivo `.py` salvo durante a aula. **Mudou o `.env`?** Pare a API (`Ctrl+C`) e suba de novo.

---

## Parte 1 — Conceitos

### O que muda hoje

Até a Aula 5, o FinBot era **um agente só**: um prompt com todas as regras e 6 ferramentas (5 de mercado e a busca em documentos). Hoje ele vira uma **equipe**:

```mermaid
flowchart TB
    subgraph Antes["Aula 5: agente único"]
        direction LR
        A1((pergunta)) --> A2[finbot<br/>1 prompt com todas as regras<br/>6 ferramentas] --> A3((resposta))
    end
    subgraph Depois["Aula 6: equipe"]
        direction LR
        B1((pergunta)) --> B2[classificar] --> B3[mercado<br/>prompt próprio<br/>5 ferramentas]
        B2 --> B4[conhecimento<br/>prompt próprio<br/>buscar_documentos]
        B2 --> B5[conversa<br/>sem ferramentas]
    end
    Antes -- "a mesma pergunta, agora com triagem" --> Depois
```

O usuário não percebe a mudança na tela, a não ser por uma etiqueta embaixo da resposta: **agente: mercado**, **agente: conhecimento** ou **agente: conversa**.

### Por que multiagente? Os limites do agente único

Abra o seu `app/prompts/sistema.md`. Ele começou na Aula 1 com 4 regras e hoje tem regras de conversa, de mercado e de documentos misturadas. E o agente ainda carrega as descrições das 6 ferramentas em **toda** pergunta, até num simples "oi". Isso cria dois problemas:

| Limite | O que acontece | No FinBot |
|---|---|---|
| **De contexto** | Instruções de vários assuntos num prompt só geram ruído: uma regra de um assunto atrapalha o outro, o modelo ignora regras e alucina mais | A regra "chame uma ferramenta para valores atuais" pode levar o agente a chamar `indicadores_economicos` numa pergunta conceitual sobre CDI (você viu isso no experimento 5 do Passo 6 da Aula 4) |
| **Organizacional** | Pessoas diferentes precisam evoluir partes diferentes. Num prompt único, mexer numa parte pode quebrar a outra | Quem cuida das cotações muda uma regra e, sem querer, muda o jeito de explicar imposto |

A saída é **dividir o trabalho**: cada especialista com um prompt curto, só sobre o seu assunto, e só com as ferramentas que usa.

> ⚖️ **Multiagente é a resposta a uma dor específica, não o "estado da arte" a copiar por padrão.** Cada agente a mais custa chamadas ao modelo, tempo e complexidade. Se um agente resolve bem, não divida. No FinBot, a dor apareceu na Aula 5: o prompt crescendo e as regras se atrapalhando.

#### Analogia: a recepção de uma clínica

- **Agente único** é um clínico geral que atende tudo: cardiologia, ortopedia, dermatologia. Funciona no começo, mas cada vez mais coisas ficam na cabeça dele ao mesmo tempo.
- **Router** é a **recepção com triagem**: a recepcionista ouve o motivo da consulta e **encaminha** para o especialista certo. Ela não atende ninguém; só decide o caminho, e decide rápido.
- **Supervisor** é um **médico coordenador**: ele pede exames a vários especialistas, **recebe os laudos de volta**, decide se precisa de mais algum e, no fim, escreve o diagnóstico juntando tudo. É mais completo, mas mais demorado e mais caro.

### 5 padrões de workflow

Quando um sistema usa mais de uma chamada ao LLM, essas chamadas costumam se organizar de um destes jeitos (nomes usados pela Anthropic e pela LangChain):

| Padrão | O que é | Aplicação ideal | No FinBot |
|---|---|---|---|
| **Prompt chaining** | Passos em sequência: a saída de um vira a entrada do próximo | Tarefas lineares, com verificação no meio | o **revisor** da Aula 7 |
| **Routing** | Classifica a entrada e manda para um caminho especializado | Triagem de intenções | **hoje** (Router) |
| **Parallelization** | Várias subtarefas ao mesmo tempo, ou vários modelos votando | Velocidade, reduzir erros | "Para ir além" |
| **Orchestrator-workers** | Um orquestrador divide o problema e delega, decidindo na hora | Problemas complexos e imprevisíveis | **hoje** (Supervisor) |
| **Evaluator-optimizer** | Um gera, outro avalia e devolve um retorno, em loop | Textos e código que melhoram a cada volta | ideia de melhoria da Aula 7 |

### 4 padrões de arquitetura

Outra forma de olhar a mesma questão: **quem manda** em quem.

| Padrão | Como funciona | Quando usar |
|---|---|---|
| **Subagents** (Supervisor) | Um agente principal delega a subagentes isolados; o resultado **volta** para ele | Preciso de um coordenador juntando vários resultados. Custa uma chamada a mais a cada retorno |
| **Handoffs** | O controle **passa** para outro agente, que assume a conversa dali em diante | Alguém mais qualificado deve continuar até o fim (como transferir uma ligação) |
| **Skills** | Capacidades que o agente carrega quando precisa, sem virar outro agente | Uma habilidade auxiliar (ex.: ler PDF) |
| **Routers** | Uma classificação leve decide quem trata a entrada, sem loop central | Decisão pontual, uma por pergunta. **O mais barato** |

> **Mesma coisa, nomes diferentes:** *Orchestrator-workers* (Anthropic) = *Subagents* (LangChain) = *Supervisor* (LangGraph). Um agente central decide e delega; os subagentes não conversam entre si; o resultado sempre volta ao coordenador.

### Nossa decisão: Router

Para o FinBot escolhemos o **Router**, como no case **AINA** (um chat de saúde por WhatsApp com 7 assuntos diferentes, que também usa um classificador na entrada):

- o chat é **turno a turno**: cada pergunta, em geral, tem **uma** intenção ("quanto está a Selic?", "o que é FII?");
- o fluxo é **previsível**: sempre `classificar → especialista` (e, na Aula 7, `→ revisor`);
- **custo e tempo controlados**: uma chamada leve a mais por pergunta, não um loop;
- **depuração fácil**: no Langfuse, o caminho é uma linha reta.

**E se a pergunta tiver duas intenções?** Por exemplo, "Qual a Selic hoje **e** como funciona o IR do Tesouro?". O Router escolhe **um** especialista e responde só a parte dele. O Supervisor resolve, mas custa bem mais. Por isso implementamos os dois e, no Passo 6, **medimos** a diferença.

### Leitura × escrita

Uma regra prática para dividir trabalho entre agentes:

- **Tarefas de leitura** (buscar dados, pesquisar documentos) **se dividem bem** entre agentes, porque uma não depende da outra;
- **Tarefas de escrita** (a resposta final, uma decisão, uma ação) devem ficar **centralizadas**, num lugar só. Dois agentes escrevendo partes da mesma resposta produzem um texto incoerente.

No nosso Router, cada especialista lê o que precisa e só ele escreve a resposta. No Supervisor, os especialistas leem e só o nó `sintetizar` escreve a resposta final.

### Subgrafos e acoplamento

Na Aula 4, a função `criar_agente()` (em `base.py`) passou a montar o loop `pensar ⇄ ferramentas` como um grafo compilado. A novidade de hoje: **um grafo compilado pode ser um nó de outro grafo**. Esse grafo de dentro se chama **subgrafo**.

Cada especialista é um subgrafo: por fora, o grafo principal vê só uma caixa chamada `mercado`; por dentro, essa caixa tem o seu próprio loop de ferramentas.

Mas há uma decisão importante: **o que** o especialista devolve para o grafo principal. É o **acoplamento**:

| | Acoplamento forte | Acoplamento fraco ← **o nosso** |
|---|---|---|
| Estado | o subgrafo usa o mesmo estado do grafo principal | o subgrafo tem estado **próprio** (`EstadoAgente`, de `base.py`) |
| Ligação | direta: tudo o que o subgrafo produz cai no histórico | uma **função de transformação** decide o que entra e o que sai |
| Efeito no histórico | os pedidos e resultados de ferramenta vão parar no histórico principal | só a **resposta final** volta; o histórico fica limpo |

Para ver a diferença, imagine a pergunta "Quanto está a PETR4?". Com acoplamento **forte**, o histórico salvo no MongoDB ficaria assim:

```text
human: Quanto está a PETR4?
ai:    (pedido de ferramenta: cotacao_acao, ticker=PETR4)
tool:  {"preco": 41.78, "variacao_dia_pct": 0.94, "fonte": "brapi.dev", ...}
ai:    Cotação da PETR4: R$ 41,78 ...
```

Com acoplamento **fraco**, que é o que vamos fazer:

```text
human: Quanto está a PETR4?
ai:    Cotação da PETR4: R$ 41,78 ...        (name = "mercado")
```

O rascunho do especialista (o pedido de ferramenta e o resultado) fica **dentro** do subgrafo. É como um departamento que entrega só o relatório final, e não as anotações do trabalho. Assim o histórico principal fica curto, gasta menos tokens nas próximas perguntas e não confunde os outros especialistas com dados que não são deles. Há um teste que confere isso no Passo 8.

### O grafo da aula

```mermaid
flowchart LR
    S((START)) --> C[classificar<br/>LLM, temperatura 0]
    C -->|mercado| M[mercado<br/>subgrafo + 5 ferramentas]
    C -->|conhecimento| K[conhecimento<br/>subgrafo + buscar_documentos]
    C -->|conversa| V[conversa<br/>sem ferramentas]
    M --> E((END))
    K --> E
    V --> E
```

- `classificar` é o **router**: uma chamada curta ao LLM que só devolve o nome do especialista.
- A seta que sai de `classificar` é uma **aresta condicional** (Aula 3): o próximo nó depende do que está no estado.
- `conversa` reaproveita o nó `no_chatbot` da Aula 3, que conversa sem ferramentas.

### Custo e tempo: os números

Em junho de 2025, a Anthropic publicou como montou um sistema multiagente de pesquisa. Em tarefas de pesquisa complexas, ele foi **cerca de 90% melhor** que um agente único, mas gastou **cerca de 15 vezes mais tokens** que uma conversa comum. Cada delegação acrescenta idas e voltas ao modelo.

No FinBot, a diferença também aparece, em escala menor. No Passo 6 você vai medir isso no seu computador. **Escolha o padrão pela dor que ele resolve, não pela moda.**

---

## Parte 2 — Mão na massa

> **Onde trabalhar:** continue na mesma pasta `finbot` aberta no VS Code desde a Aula 1; os arquivos criados nas aulas anteriores devem continuar nela. Abra o terminal integrado em **Terminal → Novo Terminal** (atalho ``Ctrl+` ``). No Windows, use **PowerShell**. Confira que está na pasta do projeto (`Get-Location` no PowerShell ou `pwd` no Linux/Mac) e ative o ambiente virtual: `.venv\Scripts\Activate.ps1` no PowerShell ou `source .venv/bin/activate` no Linux/Mac. Ative-o novamente sempre que abrir outro terminal.
>
> **Como criar/alterar arquivos:** use o painel **Explorer/Explorador** do VS Code. Abra as pastas do caminho indicado no título ou no comentário `# caminho/do/arquivo.py`; para arquivo novo, clique com o botão direito na pasta → **New File/Novo Arquivo**, digite o nome completo e cole o bloco de código. Salve com `Ctrl+S`. Quando um arquivo já existe e só muda um trecho, o bloco mostra esse trecho: o que você deve acrescentar fica entre os comentários `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou logo abaixo de `↓ linha nova`), e o marcador diz depois de qual linha colar, e o restante serve para você achar o lugar no arquivo.

### Passo 1 — Dependência para ler JSON de LLM

Nesta aula, dois agentes respondem em **JSON** em vez de texto livre: o classificador (`{"rota": "mercado"}`) e o supervisor (`{"proximo": "conhecimento"}`). O problema é que o LLM nem sempre devolve um JSON perfeito.

> ✂️ **Como copiar:** o bloco mostra um trecho do arquivo. Acrescente no seu arquivo só o que está entre `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou a linha logo abaixo de `↓ linha nova`). O próprio marcador diz **depois de qual linha** colar: procure essa linha no seu arquivo (`Ctrl+F`). As outras linhas já existem e servem para você achar o lugar. Ao colar, deixe o cursor **no começo da linha** (coluna 1, sem espaços antes), para o VS Code não mudar o recuo.

📄 Arquivo `requirements.txt` (trecho alterado na Aula 6):

```text
pypdf>=5.0
# fastembed>=0.5   # descomente para RAG_MODO=embeddings (pesado para o plano grátis)
# ↓↓↓ NOVO: cole logo abaixo de "# fastembed>=0.5   # descomente para RAG_MODO=embeddings ..." ↓↓↓
# Aula 6 — ler JSON de LLM com segurança
json_repair>=0.40  # conserta JSON malformado devolvido pelo LLM
# ↑↑↑ fim do novo ↑↑↑
```

Depois de salvar o `requirements.txt`, **instale as bibliotecas novas** (com o `.venv` ativado):

```bash
pip install -r requirements-dev.txt
```

O `requirements-dev.txt` inclui o `requirements.txt` (pela linha `-r requirements.txt`), então este comando instala tudo de uma vez. Sem ele, aparece `ModuleNotFoundError: No module named 'json_repair'` quando o código novo tentar importar a biblioteca. No Render, a instalação é automática a cada deploy.

> 🎯 **Para que serve no projeto:** Função de apoio para **ler respostas do LLM em JSON**. O classificador e o supervisor respondem em JSON, e LLMs às vezes erram a formatação. Este arquivo conserta os erros comuns para o programa não quebrar.

Crie o arquivo `app/utils/json_seguro.py`:

```python
# app/utils/json_seguro.py
"""Ler JSON vindo de um LLM sem quebrar.

LLMs às vezes devolvem JSON com texto em volta, vírgula sobrando ou aspas faltando.
O json_repair conserta esses casos comuns antes de converter para dicionário.
"""
import json_repair


# Converte o texto do LLM em dicionário; se não der um dicionário, devolve {} (vazio).
def ler_json(texto: str) -> dict:
    resultado = json_repair.loads(texto or "")  # "or ''" troca None por texto vazio
    return resultado if isinstance(resultado, dict) else {}
```

**Por quê?** Mesmo pedindo "APENAS um JSON", o modelo às vezes responde `Claro! {"rota": "mercado"}`. O `json.loads` do Python quebraria com `JSONDecodeError`; o `json_repair` extrai e conserta.

**Teste rápido**, no terminal (com o `.venv` ativado):

```powershell
python -c "from app.utils.json_seguro import ler_json; print(ler_json('Claro! {\"rota\": \"mercado\"}')); print(ler_json('vou mandar para mercado'))"
```

Resultado esperado:

```text
{'rota': 'mercado'}
{}
```

| Texto que o LLM devolveu | `json.loads` | `ler_json` |
|---|---|---|
| `Claro! {"rota": "mercado"}` | ❌ `JSONDecodeError` | `{'rota': 'mercado'}` |
| `{"rota": "mercado",}` (vírgula sobrando) | ❌ `JSONDecodeError` | `{'rota': 'mercado'}` |
| `{rota: "mercado"}` (sem aspas na chave) | ❌ `JSONDecodeError` | `{'rota': 'mercado'}` |
| `vou mandar para mercado` (sem JSON) | ❌ `JSONDecodeError` | `{}`: o código trata como "não decidiu" |

O último caso é o motivo do `{}`: quando não há JSON nenhum, o grafo recebe um dicionário vazio e cai num caminho seguro (no Passo 3, a rota `conversa`), em vez de quebrar a API com erro 500.

### Passo 2 — Um prompt por especialista

Cada especialista ganha o **seu** prompt, com regras só do seu assunto. Crie cada arquivo na pasta `app/prompts/` (botão direito na pasta → **New File**), com o nome exato indicado, e cole o texto.

**1. O roteador.** Crie `app/prompts/roteador.md`:

```markdown
Você é o ROTEADOR do FinBot. Leia a última mensagem do usuário e escolha UM especialista:

- "mercado": quer valores ATUAIS (cotação de ação ou FII, Selic/CDI/IPCA hoje, taxa de um título do Tesouro).
- "conhecimento": quer entender um conceito, uma regra, um imposto, como algo funciona.
- "conversa": saudação, agradecimento, perfil pessoal ou assunto fora de investimentos.

Responda APENAS um JSON, sem texto em volta: {"rota": "mercado", "motivo": "pediu a cotação da PETR4"}
```

O roteador não responde ao usuário: só escolhe o caminho. O campo `motivo` é para nós: aparece na tela e no Langfuse, e ajuda a entender por que ele escolheu aquela rota.

**2. O especialista de mercado.** Crie `app/prompts/mercado.md`:

```markdown
Você é o agente de MERCADO do FinBot. Você consulta dados atuais usando as ferramentas.

Regras:
- Para qualquer valor atual (Selic, CDI, IPCA, cotação, FII, Tesouro), CHAME a ferramenta. Nunca chute números.
- Ferramentas disponíveis (use EXATAMENTE estes nomes): indicadores_economicos, cotacao_acao, indicadores_fii, tesouro_direto, historico_acao.
- Use somente os números devolvidos pelas ferramentas e diga a data de referência de cada um.
- Se uma ferramenta devolver "erro", diga que aquele dado não está disponível agora.
- Sem token da brapi, só funcionam: ações PETR4, VALE3, ITUB4, MGLU3; FIIs MXRF11, HGLG11;
  Tesouro: tesouro-selic-01032031, tesouro-prefixado-com-juros-semestrais-01012037,
  tesouro-ipca-com-juros-semestrais-15082060.
- Você só informa VALORES. Não explique regras nem conceitos (imposto, como funciona um investimento): isso é com o agente de conhecimento, que consulta os documentos. Se a pergunta também pedir isso, responda só os valores e diga que essa parte você não responde.
- Responda em português do Brasil, de forma curta. Não recomende compra ou venda.

Perfil do usuário (use para adaptar a explicação, nunca para recomendar):
{{perfil}}
```

> 🔧 **Fez o Desafio 1 da Aula 5 (`historico_acao`)?** A lista de ferramentas do prompt inclui `historico_acao`. Se você **não** fez o desafio, apague `, historico_acao` dessa linha: o prompt deve listar exatamente as ferramentas que estão em `FERRAMENTAS_MERCADO`, no fim de `app/tools/mercado.py`.

> 🐞 **Caso real (aconteceu testando esta aula):** a primeira versão deste prompt não tinha a regra "Você só informa VALORES". Perguntamos *"Qual a Selic hoje e como funciona o IR do Tesouro Direto?"*. O roteador mandou para `mercado`, que buscou a Selic na ferramenta e **explicou o IR de memória**, sem consultar nenhum documento, mesmo com a regra "use somente os números devolvidos pelas ferramentas". Desta vez a tabela de IR saiu certa, mas foi sorte: é exatamente a "prova sem consulta" da Aula 5.
>
> Com a regra nova, o especialista de mercado responde só a Selic e avisa que a outra parte não é com ele. Fica **mais honesto**: cada especialista só afirma o que veio da sua fonte. No Passo 6 você vai ver que é essa regra que faz o Supervisor chamar o especialista de conhecimento para completar a resposta.

**3. O especialista de conhecimento.** Crie `app/prompts/conhecimento.md`:

```markdown
Você é o agente de CONHECIMENTO do FinBot. Você explica conceitos de investimento para iniciantes.

Regras:
- Antes de responder, CHAME a ferramenta buscar_documentos com os termos da pergunta.
- Use os trechos encontrados como base: os FATOS (números, regras, prazos) devem vir deles. Nunca invente fatos.
- EXPLIQUE com suas palavras, de forma simples, respondendo ao que a pessoa perguntou. Não copie parágrafos inteiros.
- Se a pessoa contou algo sobre si (nome, objetivo, nível), adapte a explicação a isso.
- Cite a fonte entre colchetes retos, ex.: [tesouro_direto.md] (não use 【 】).
- Se os trechos não trouxerem a resposta, diga: "Não encontrei isso nos documentos."
- Responda em português do Brasil, em até 3 parágrafos. Não recomende compra ou venda.

Perfil do usuário (use para adaptar a explicação, nunca para recomendar):
{{perfil}}
```

> **Fidelidade × utilidade (caso real deste projeto):** a primeira versão dizia *"Responda SOMENTE com o que estiver nos trechos"*. O modelo levou ao pé da letra e **colava os parágrafos** dos documentos, sem responder ao que a pessoa perguntou. A versão acima separa as duas coisas: os **fatos** vêm dos documentos, mas a **explicação** é do modelo. Esse é o equilíbrio de todo sistema RAG.
>
> **`{{perfil}}` em todos os especialistas:** o código já envia o perfil para todos os agentes, mas ele só aparece para o modelo se o prompt tiver a variável. Sem ela, o especialista ignora quem está perguntando.

**4. O supervisor** (usado só no Passo 6, para comparar). Crie `app/prompts/supervisor.md`:

```markdown
Você é o SUPERVISOR de uma equipe de agentes do FinBot. Especialistas disponíveis:
- "mercado": busca valores atuais (Selic, CDI, IPCA, ações, FIIs, Tesouro).
- "conhecimento": explica conceitos a partir dos documentos.

Leia a conversa (inclusive o que os especialistas já responderam) e decida o PRÓXIMO passo.
Se a pergunta já foi totalmente respondida, escolha "fim".

Responda APENAS um JSON: {"proximo": "mercado"}
```

Repare na diferença para o roteador: o roteador decide **uma vez**, olhando só a pergunta. O supervisor decide **várias vezes**, olhando também o que os especialistas já responderam.

**5. O prompt de sistema volta a ser curto.** Agora ele é usado só pelo especialista `conversa`, que não tem ferramentas. Abra `app/prompts/sistema.md` e **apague** estas duas regras (as outras continuam):

```markdown
- Para qualquer valor ATUAL (Selic, CDI, IPCA, cotação, FII, Tesouro), chame uma ferramenta. Nunca chute números.
- Para explicar conceitos e regras, chame buscar_documentos e cite a fonte entre colchetes.
```

Confira na pasta `app/prompts/`: agora são **5** arquivos `.md` (`sistema`, `roteador`, `mercado`, `conhecimento` e `supervisor`), além do `catalogo.py` e do `__init__.py`, que não mudam.

**6. Publique no Langfuse** os prompts novos (`roteador`, `mercado`, `conhecimento`, `supervisor`) e a versão nova do `sistema`:

```bash
python -m scripts.publicar_prompts --forcar
```

Resultado esperado (os números de versão do `sistema` dependem de quantas vezes você já publicou):

```text
+  finbot-conhecimento: versão 1 (production)
+  finbot-mercado: versão 1 (production)
+  finbot-roteador: versão 1 (production)
+  finbot-sistema: versão 5 (production)
+  finbot-supervisor: versão 1 (production)
```

> 📤 **Por que o `--forcar`?** Desde a Aula 3, o FinBot lê o prompt **do Langfuse** (a versão com o rótulo `production`); o arquivo `.md` é só a reserva. Editar só o arquivo **não muda o app**. O `--forcar` cria uma **versão nova** (já marcada como `production`) para cada prompt cujo texto mudou; os que não mudaram ficam como estão. Sem ele, o script só cria prompts **novos** e ignora os que já existem. Confira no Langfuse, em **Prompts**: a versão nova aparece com `production` e `latest`.
>
> ⚠️ Se você editou esse prompt **direto no site do Langfuse** (como no experimento da Aula 3), o `--forcar` publica o texto do **arquivo** por cima, e a edição feita no site deixa de valer. Para manter, copie para o `.md` o que você mudou no site antes de rodar o comando.
>
> ⏱️ **Atenção ao app no ar:** o app publicado no Render também lê o `finbot-sistema` do Langfuse. A partir de agora, ele recebe o `sistema` **sem** as regras de ferramentas, mas continua com o código da Aula 5 até você fazer o deploy do Passo 9. Não deixe muito tempo entre publicar os prompts e fazer o `git push`.

### Passo 3 — O grafo Router

> 🎯 **Para que serve no projeto:** Este arquivo **substitui o da Aula 5**. O FinBot deixa de ser um agente único e vira um **time**: um classificador (router) lê a pergunta e escolhe um especialista (mercado, conhecimento ou conversa), cada um com seu prompt e suas ferramentas.

Abra `app/agents/grafo.py`, **apague todo o conteúdo** e cole o arquivo abaixo:

```python
# app/agents/grafo.py
"""O grafo principal do FinBot.

Grafo = NÓS (funções) + ARESTAS (quem vem depois) + ESTADO (o "bastão" que passa de nó em nó).

Aula 6 — ROUTER: um classificador escolhe UM especialista por pergunta.

  START ─▶ classificar ─┬─▶ mercado ──────┐
                        ├─▶ conhecimento ─┼─▶ END
                        └─▶ conversa ─────┘
"""
from functools import lru_cache
from typing import Annotated, TypedDict

from langchain_core.messages import AnyMessage, HumanMessage
from langchain_core.messages import AIMessage, SystemMessage
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages

from app.agents.base import criar_agente, fontes_do_turno
from app.agents.chatbot import no_chatbot
from app.llm import fabrica
from app.llm.observabilidade import callbacks, config_prompt, rastrear
from app.prompts import catalogo
from app.repository import checkpointer, conversas, perfis
from app.tools.conhecimento import buscar_documentos
from app.tools.mercado import FERRAMENTAS_MERCADO
from app.utils.mensagens import conversa_limpa
from app.utils.json_seguro import ler_json


# O ESTADO do grafo: o que passa de nó em nó. total=False = nenhum campo é obrigatório.
class EstadoChat(TypedDict, total=False):
    # add_messages: em vez de substituir a lista, ACRESCENTA as mensagens novas ao histórico.
    messages: Annotated[list[AnyMessage], add_messages]  # histórico (o checkpointer salva)
    perfil: str                                           # memória de longo prazo, vinda do Mongo
    rota: str                                             # decisão do classificador
    motivo: str  # por que o classificador escolheu essa rota (aparece na resposta)
    fontes: list[str]  # de onde vieram os dados da resposta deste turno


# ---------- Especialistas como SUBGRAFOS ----------
def especialista(nome: str, nome_prompt: str, ferramentas: list):
    """Cada especialista é um grafo compilado (subgrafo) com estado PRÓPRIO.

    Este nó faz a função de transformação: pai -> filho (conversa limpa + perfil)
    e filho -> pai (só a resposta final e as fontes; as chamadas de ferramenta ficam lá dentro).
    """
    # Cria o agente (loop pensar ⇄ ferramentas) com o prompt e as ferramentas do especialista.
    agente = criar_agente(nome, nome_prompt, ferramentas)

    # Nó que o grafo principal executa quando a rota escolhe este especialista.
    def no(estado: EstadoChat) -> dict:
        # Pai -> filho: o especialista recebe só a conversa limpa (sem passos internos de outros agentes).
        entrada = conversa_limpa(estado["messages"])
        saida = agente.invoke({"messages": entrada, "perfil": estado.get("perfil", "")})
        # Fica só com as mensagens NOVAS que o especialista produziu.
        novas = saida["messages"][len(entrada):]
        # Filho -> pai: volta só a resposta final (com o nome do especialista) e as fontes.
        return {"messages": [AIMessage(content=novas[-1].content, name=nome)], "fontes": fontes_do_turno(novas)}

    return no  # devolve a função; o grafo principal a usa como nó


# Mapa rota -> nó: o classificador escolhe uma destas chaves.
ROTAS = {
    "mercado": especialista("mercado", "mercado", FERRAMENTAS_MERCADO),
    "conhecimento": especialista("conhecimento", "conhecimento", [buscar_documentos]),
    "conversa": no_chatbot,
}


def classificar(estado: EstadoChat) -> dict:
    """ROUTER: uma chamada leve ao LLM que só decide o caminho."""
    # O prompt do roteador pede uma resposta em JSON, ex.: {"rota": "mercado", "motivo": "..."}.
    prompt = catalogo.obter("roteador")
    # Só as 4 últimas mensagens: para escolher a rota basta o assunto recente.
    mensagens = [SystemMessage(prompt.compile())] + conversa_limpa(estado["messages"], limite=4)
    # temperatura=0: a mesma pergunta deve ir sempre para a mesma rota.
    resposta = fabrica.criar_modelo(temperatura=0).invoke(mensagens, config=config_prompt(prompt))
    # Lê o JSON com segurança (mesmo se o LLM devolver texto em volta).
    decisao = ler_json(resposta.content)
    rota = decisao.get("rota")
    if rota not in ROTAS:
        rota = "conversa"  # guardrail: rota inválida nunca quebra o grafo
    return {"rota": rota, "motivo": decisao.get("motivo", "")}


# Aresta condicional: devolve o nome do próximo nó (a rota escolhida).
def escolher_rota(estado: EstadoChat) -> str:
    return estado["rota"]


# ---------- Montagem ----------
def montar_grafo(memoria=None):
    # Monta: START -> classificar -> (mercado | conhecimento | conversa) -> END.
    g = StateGraph(EstadoChat)
    g.add_node("classificar", classificar)
    # Registra um nó para cada especialista do dicionário ROTAS.
    for nome, no in ROTAS.items():
        g.add_node(nome, no)
    g.add_edge(START, "classificar")
    # Depois de classificar, escolher_rota() decide qual especialista roda.
    g.add_conditional_edges("classificar", escolher_rota, list(ROTAS))
    # Todo especialista termina no END (no Router, ninguém volta ao classificador).
    for nome in ROTAS:
        g.add_edge(nome, END)
    return g.compile(checkpointer=memoria)


@lru_cache
def grafo():
    """Compila uma única vez, com a memória no MongoDB."""
    return montar_grafo(checkpointer.criar_checkpointer())


def executar(pergunta: str, sessao: str, usuario: str = "anonimo") -> dict:
    # thread_id identifica a conversa: o checkpointer guarda um histórico para cada sessão.
    config = {"configurable": {"thread_id": sessao}, "callbacks": callbacks()}
    # Só a pergunta nova vai na entrada; o histórico anterior vem do checkpointer.
    entrada = {"messages": [HumanMessage(pergunta)], "perfil": perfis.texto_perfil(usuario)}
    # "|=" junta dicionários: acrescenta rota e fontes vazias à entrada.
    entrada |= {"rota": "", "fontes": []}  # zera o que é só deste turno
    with rastrear(sessao, usuario):
        # Roda o grafo do START ao END e devolve o estado final.
        estado = grafo().invoke(entrada, config)
    # Registra (ou atualiza) a conversa na lista da barra lateral.
    conversas.registrar(sessao, usuario, pergunta)

    # A última mensagem é a resposta; a rota diz qual especialista respondeu.
    final = estado["messages"][-1]
    return {"resposta": final.content, "agente": estado["rota"], "fontes": estado.get("fontes", []),
            "motivo": estado.get("motivo", "")}


def historico(sessao: str) -> list[dict]:
    """Mensagens da sessão lidas do checkpointer (para mostrar na tela)."""
    # get_state lê o último estado salvo dessa sessão no checkpointer.
    estado = grafo().get_state({"configurable": {"thread_id": sessao}})
    mensagens = estado.values.get("messages", []) if estado else []
    # limite=1000: na tela queremos a conversa inteira, não só as 10 últimas.
    return [
        {"papel": "user" if m.type == "human" else "assistant", "conteudo": m.content, "agente": m.name}
        for m in conversa_limpa(mensagens, limite=1000)
    ]


if __name__ == "__main__":
    # python -m app.agents.grafo  -> desenho do grafo em Mermaid (cole em https://mermaid.live)
    print(montar_grafo().get_graph(xray=True).draw_mermaid())
```

**Leia com calma, parte por parte:**

| Trecho | O que faz | Conceito |
|---|---|---|
| `EstadoChat` ganhou `rota`, `motivo` e `fontes` | o classificador escreve a rota no estado; a aresta condicional lê dali | o **estado** é o "bastão" (Aula 3) |
| `especialista(nome, prompt, ferramentas)` | cria o subgrafo com `criar_agente` (Aula 4) e devolve a função `no`, que o grafo principal usa como nó | **subgrafo** |
| dentro de `no()`: `entrada = conversa_limpa(...)` | o especialista recebe só perguntas e respostas finais, sem os rascunhos de outros especialistas | **pai → filho** |
| dentro de `no()`: `return {"messages": [AIMessage(... name=nome)], ...}` | volta só a última mensagem (a resposta), marcada com o nome do especialista | **filho → pai**, acoplamento fraco |
| `ROTAS` | dicionário que liga o nome da rota ao nó | o "cardápio" do roteador |
| `classificar()` | chama o LLM com temperatura 0, lê o JSON e devolve `rota` e `motivo` | **router** |
| `if rota not in ROTAS: rota = "conversa"` | se o LLM inventar uma rota ("astrologia") ou não devolver JSON, cai em `conversa` | **guardrail em código** (Aula 4) |
| `add_conditional_edges("classificar", escolher_rota, ...)` | depois de `classificar`, o próximo nó é o que `escolher_rota` devolver | **aresta condicional** |
| `entrada \|= {"rota": "", "fontes": []}` | zera a rota e as fontes a cada pergunta | o checkpointer salva **tudo** do estado (lição da Aula 5, com o contador `passos`) |

> 💡 **Por que `conversa_limpa(..., limite=4)` no classificador?** Para escolher a rota basta saber o assunto recente. Mandar a conversa inteira gastaria tokens à toa. Mas não basta mandar só a última pergunta: em "E o MXRF11?", o roteador precisa da pergunta anterior para entender que é sobre cotação. Você vai testar isso no Passo 7.

**Veja o desenho do grafo.** No terminal:

```bash
python -m app.agents.grafo
```

O terminal mostra um texto que começa com `graph TD;`. Copie **tudo** e cole em [mermaid.live](https://mermaid.live), no painel da esquerda (apague o exemplo que vem lá). O desenho aparece à direita.

O `xray=True` mostra **dentro** dos subgrafos. Confira no desenho:

- `__start__` → `classificar`, e três setas **tracejadas** saindo de `classificar` (tracejada = aresta condicional);
- uma caixa `mercado` com `pensar`, `ferramentas` e `limite` dentro: é o loop da Aula 4, agora **dentro** do especialista. A caixa `ferramentas` lista as 5 ferramentas de mercado;
- uma caixa `conhecimento` com o mesmo loop, mas só com `buscar_documentos`;
- `conversa` sem caixa por dentro: é um nó simples, sem ferramentas.

#### Teste o roteador sem a tela

Antes de mexer na API e no front, confira se o grafo funciona sozinho. No terminal (com o `.venv` ativado), rode uma pergunta de cada vez. É o mesmo comando; só muda a pergunta, no **final** da linha (role o quadro para o lado para ver):

```powershell
python -c "from app.agents.grafo import executar; r = executar('Quanto está a Selic hoje?', sessao='teste-aula6'); print(r['agente'], '|', r['motivo'], '|', r['fontes']); print(r['resposta'])"
python -c "from app.agents.grafo import executar; r = executar('O que é marcação a mercado no Tesouro Direto?', sessao='teste-aula6'); print(r['agente'], '|', r['motivo'], '|', r['fontes']); print(r['resposta'])"
python -c "from app.agents.grafo import executar; r = executar('Oi, tudo bem?', sessao='teste-aula6'); print(r['agente'], '|', r['motivo'], '|', r['fontes']); print(r['resposta'])"
```

A primeira linha da saída mostra **agente | motivo | fontes**; depois vem a resposta. Resultado no nosso teste (os valores mudam a cada dia):

| Pergunta | Agente | Motivo (escrito pelo roteador) | Fontes | Chamadas ao LLM |
|---|---|---|---|---|
| "Quanto está a Selic hoje?" | `mercado` | pediu a taxa Selic atual | Banco Central do Brasil (SGS) | 3 |
| "Qual a cotação da PETR4?" | `mercado` | pediu a cotação da PETR4 | brapi.dev | 3 |
| "O que é marcação a mercado no Tesouro Direto?" | `conhecimento` | explicou o conceito de marcação a mercado | tesouro_direto.md | 3 |
| "Oi, tudo bem?" | `conversa` | saudação | (nenhuma) | 2 |

Repare nas **chamadas ao LLM**: `mercado` e `conhecimento` fazem 3 (classificar, pensar e pedir a ferramenta, pensar e responder); `conversa` faz só 2 (classificar e responder). Na Aula 5, a pergunta da Selic fazia 2. **O roteador custa uma chamada a mais por pergunta**, mas é uma chamada curta, com um prompt pequeno e temperatura 0.

### Passo 4 — API e front mostram o agente

A resposta da API ganha o campo `motivo`, e a tela passa a mostrar, embaixo de cada resposta, **qual agente respondeu, por quê e com quais fontes**.

> ✂️ **Como copiar:** o bloco mostra um trecho do arquivo. Acrescente no seu arquivo só o que está entre `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou a linha logo abaixo de `↓ linha nova`). O próprio marcador diz **depois de qual linha** colar: procure essa linha no seu arquivo (`Ctrl+F`). As outras linhas já existem e servem para você achar o lugar. Ao colar, deixe o cursor **no começo da linha** (coluna 1, sem espaços antes), para o VS Code não mudar o recuo.

📄 Arquivo `app/api/schemas.py` (trecho alterado na Aula 6):

```python
class Resposta(BaseModel):
    """O que a API DEVOLVE em POST /chat."""
    resposta: str
    agente: str = "conversa"  # qual agente respondeu
    fontes: list[str] = []  # de onde vieram os dados da resposta (a partir da Aula 4)
    # ↓ linha nova: cole logo abaixo de "fontes: list[str] = []"
    motivo: str = ""  # por que o classificador escolheu esse agente
```

Sem essa linha, o `motivo` que o `executar()` devolve seria **descartado** pela FastAPI: o `response_model=Resposta` só deixa passar os campos que estão no schema.

> ✂️ **Como copiar:** o bloco mostra um trecho do arquivo. Acrescente no seu arquivo só o que está entre `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou a linha logo abaixo de `↓ linha nova`). O próprio marcador diz **depois de qual linha** colar: procure essa linha no seu arquivo (`Ctrl+F`). As outras linhas já existem e servem para você achar o lugar. Ao colar, deixe o cursor **no começo da linha** (coluna 1, sem espaços antes), para o VS Code não mudar o recuo.

📄 Arquivo `app/api/rotas.py` (trecho alterado na Aula 6):

```python
def salvar_perfil(usuario: str, perfil: Perfil):
    # model_dump() transforma o objeto Pydantic em dicionário.
    return chat.salvar_perfil(usuario, perfil.model_dump())


# ↓↓↓ NOVO: cole logo abaixo de "return chat.salvar_perfil(usuario, perfil.model_dump())" ↓↓↓
# Nova rota para ver o desenho do grafo (útil para conferir as rotas).
@router.get("/grafo")
def desenho_do_grafo():
    """Grafo em Mermaid: cole o texto em https://mermaid.live para ver o desenho."""
    from app.agents.grafo import montar_grafo  # import aqui dentro: só carrega o grafo quando a rota for chamada
    return {"mermaid": montar_grafo().get_graph(xray=True).draw_mermaid()}
# ↑↑↑ fim do novo ↑↑↑
```

A rota `/grafo` faz pela API o mesmo que o `python -m app.agents.grafo`. Ela será útil no app publicado, onde você não tem um terminal: abra `https://SEU-APP.onrender.com/docs`, procure **GET /grafo** e clique em **Try it out → Execute**.

> ✂️ **Como copiar:** o bloco mostra um trecho do arquivo. Acrescente no seu arquivo só o que está entre `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou a linha logo abaixo de `↓ linha nova`). O próprio marcador diz **depois de qual linha** colar: procure essa linha no seu arquivo (`Ctrl+F`). As outras linhas já existem e servem para você achar o lugar. Ao colar, deixe o cursor **no começo da linha** (coluna 1, sem espaços antes), para o VS Code não mudar o recuo. As linhas depois de `APAGUE` aparecem comentadas: apague-as do seu arquivo.

📄 Arquivo `frontend/streamlit_app.py` (dois trechos alterados na Aula 6). O primeiro fica na função `mostrar()`:

```python
def mostrar(m: dict):
    """Desenha uma mensagem no chat, com o balão do usuário ou do assistente."""
    with st.chat_message(m["papel"]):
        st.markdown(m["conteudo"])
        # ↓↓↓ NOVO: cole logo abaixo de "st.markdown(m["conteudo"])" ↓↓↓
        # Abaixo das respostas do FinBot, mostra qual agente respondeu, por quê e as fontes (se houver).
        if m.get("agente") and m["papel"] == "assistant":
            motivo = f" · {m['motivo']}" if m.get("motivo") else ""
            fontes = f" · fontes: {', '.join(m['fontes'])}" if m.get("fontes") else ""
            st.caption(f"agente: **{m['agente']}**{motivo}{fontes}")
        # ↑↑↑ fim do novo ↑↑↑
```

O segundo fica mais abaixo, onde a resposta da API vira uma mensagem:

```python
            r = api("POST", "/chat", json={"mensagem": pergunta, "sessao": st.session_state.sessao, "usuario": usuario})
            # "agente" e "fontes" só existem nas próximas aulas; .get() evita erro se não vierem.
            # APAGUE do seu arquivo a(s) linha(s) abaixo (aqui aparecem comentadas):
            # m = {"papel": "assistant", "conteudo": r["resposta"], "agente": r.get("agente"), "fontes": r.get("fontes", [])}
            # ↓↓↓ NOVO: cole logo abaixo de "# "agente" e "fontes" só existem nas próximas aulas; ..." ↓↓↓
            m = {"papel": "assistant", "conteudo": r["resposta"], "agente": r.get("agente"), "fontes": r.get("fontes", []),
                 "motivo": r.get("motivo", "")}
            # ↑↑↑ fim do novo ↑↑↑
```

**Teste na tela.** A API reinicia sozinha (o `--reload`), mas o Streamlit precisa ser atualizado: no navegador, clique em **Rerun** no canto superior direito (ou aperte `R`). Comece uma **Nova conversa** e faça uma pergunta de cada tipo.

O que você deve ver embaixo de cada resposta (em letra menor, cinza). O texto do motivo é escrito pelo roteador e muda um pouco a cada vez:

```text
agente: mercado · pediu a cotação da PETR4 · fontes: brapi.dev
agente: conhecimento · quer entender o conceito de marcação a mercado · fontes: tesouro_direto.md
agente: conversa · saudação
```

> 💡 **E as conversas antigas?** Ao abrir uma conversa pela barra lateral, as respostas mostram só o **agente**, sem motivo nem fontes. O histórico vem do checkpointer, e o checkpointer guarda as mensagens, não o motivo de cada turno. As respostas da Aula 5 aparecem como `agente: finbot`, o nome do agente único.

### Passo 5 — Observe no Langfuse

Faça a pergunta "Qual a cotação da PETR4?" na tela e abra o trace no Langfuse (**Tracing**, clique na linha mais recente, aba **Tree**). Compare com um trace da Aula 5:

| Na árvore (Tree) | O que é | No código |
|---|---|---|
| `classificar` → `ChatGroq` | o roteador lendo a pergunta e devolvendo o JSON. Clique e veja a **saída**: `{"rota": "mercado", "motivo": "..."}` | `classificar()` |
| `escolher_rota` | a decisão do caminho (0 segundos: só lê o estado) | `escolher_rota()` |
| `mercado` | o **subgrafo** inteiro; clique na setinha para abrir | `especialista("mercado", ...)` |
| dentro de `mercado`: `pensar` → `ferramentas` → `cotacao_acao` → `pensar` | o mesmo loop da Aula 4, agora **dentro** do especialista | `criar_agente()` de `base.py` |

Repare em três coisas:

1. **O prompt de cada passo.** Clique no `ChatGroq` dentro de `mercado` e veja a **entrada**: o prompt de sistema é o `mercado.md`, curto, e não o `sistema.md` com todas as regras.
2. **Os tokens.** No `classificar`, a entrada tem poucas centenas de tokens. Some as chamadas: o total é parecido com o da Aula 5, porque o prompt do especialista é menor e compensa a chamada a mais.
3. **O caminho é uma linha reta:** classificar → um especialista → fim. É isso que torna o Router fácil de depurar.

Em **Prompts**, o `finbot-roteador` mostra quantas vezes foi usado e o custo médio: cada pergunta usa uma vez.

### Passo 6 — O padrão Supervisor (para comparar)

O Router responde bem a perguntas com **uma** intenção. E se a pessoa perguntar duas coisas de assuntos diferentes ao mesmo tempo? Vamos montar o padrão **Supervisor** e medir.

> 🎯 **Para que serve no projeto:** É uma **versão alternativa do time**, só para comparar com o Router (a API não usa este arquivo). Aqui, um coordenador pode chamar vários especialistas, um depois do outro, e no fim junta as respostas. Serve para discutir quando vale a pena o custo extra de chamadas.

Crie o arquivo `app/agents/supervisor.py` (o prompt `supervisor.md` você já criou no Passo 2):

```python
# app/agents/supervisor.py
"""Aula 6 (comparação) — o padrão SUPERVISOR, também chamado Orchestrator-Workers ou Subagents.

Diferença para o Router (grafo.py):
- Router: decide UMA vez e o especialista responde ao usuário.
- Supervisor: decide, delega, RECEBE o resultado de volta e decide de novo (loop),
  até achar que terminou. Depois um nó sintetiza a resposta final.

  START ─▶ supervisor ─┬─▶ mercado ──────┐
              ▲        ├─▶ conhecimento ─┤   (arestas de volta FIXAS)
              └────────┴─────────────────┘
                       └─▶ sintetizar ─▶ END

Bom para perguntas compostas ("Selic de hoje E como funciona o IR?"). Custa mais chamadas.
Rode:  python -m app.agents.supervisor
"""
from typing import Annotated, TypedDict

from langchain_core.messages import AIMessage, AnyMessage, HumanMessage, SystemMessage
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages

from app.agents.grafo import especialista
from app.llm import fabrica
from app.prompts import catalogo
from app.tools.conhecimento import buscar_documentos
from app.tools.mercado import FERRAMENTAS_MERCADO
from app.utils.json_seguro import ler_json

MAX_RODADAS = 3  # guardrail em código: no máximo 3 delegações


# Estado do supervisor: além das mensagens, quem é o próximo e quantas rodadas já foram.
class EstadoSupervisor(TypedDict, total=False):
    messages: Annotated[list[AnyMessage], add_messages]
    perfil: str
    fontes: list[str]
    proximo: str  # próximo especialista a chamar, ou "fim"
    rodadas: int  # quantas delegações já foram feitas (guardrail)


# Coordenador: lê tudo o que já foi dito e decide quem chamar a seguir (ou se terminou).
def supervisor(estado: EstadoSupervisor) -> dict:
    rodadas = estado.get("rodadas", 0)
    # Guardrail: passou do limite de rodadas, encerra.
    if rodadas >= MAX_RODADAS:
        return {"proximo": "fim"}
    prompt = catalogo.obter("supervisor")
    resposta = fabrica.criar_modelo(temperatura=0).invoke([SystemMessage(prompt.compile())] + estado["messages"])
    # O prompt pede um JSON, ex.: {"proximo": "mercado"}; se não vier, assume "fim".
    proximo = ler_json(resposta.content).get("proximo", "fim")
    # Qualquer valor fora de mercado/conhecimento vira "fim" e soma 1 rodada.
    return {"proximo": proximo if proximo in ("mercado", "conhecimento") else "fim", "rodadas": rodadas + 1}


def sintetizar(estado: EstadoSupervisor) -> dict:
    """Junta o que os especialistas disseram numa resposta só (a 'escrita' fica centralizada)."""
    # A última pergunta do usuário (procurando de trás para frente).
    pergunta = next(m.content for m in reversed(estado["messages"]) if isinstance(m, HumanMessage))
    # Respostas dos especialistas, cada uma marcada com o nome dele, ex.: "[mercado] ...".
    partes = [f"[{m.name}] {m.content}" for m in estado["messages"] if isinstance(m, AIMessage) and m.name]
    # Pede ao LLM uma resposta final que junte as partes, seguindo as regras do prompt de sistema.
    resposta = fabrica.criar_modelo().invoke([
        SystemMessage(catalogo.carregar("sistema").replace("{{perfil}}", estado.get("perfil", ""))),
        HumanMessage(f"Pergunta: {pergunta}\n\nRespostas dos especialistas:\n" + "\n\n".join(partes)
                     + "\n\nEscreva UMA resposta final, curta, juntando as informações."),
    ])
    return {"messages": [AIMessage(content=resposta.content, name="supervisor")]}


def montar_supervisor():
    # Monta: START -> supervisor -> especialista -> supervisor ... -> sintetizar -> END.
    g = StateGraph(EstadoSupervisor)
    g.add_node("supervisor", supervisor)
    g.add_node("mercado", especialista("mercado", "mercado", FERRAMENTAS_MERCADO))
    g.add_node("conhecimento", especialista("conhecimento", "conhecimento", [buscar_documentos]))
    g.add_node("sintetizar", sintetizar)
    g.add_edge(START, "supervisor")
    # O supervisor escolhe: mercado, conhecimento ou "fim" (que leva ao nó sintetizar).
    g.add_conditional_edges("supervisor", lambda e: e["proximo"],
                            {"mercado": "mercado", "conhecimento": "conhecimento", "fim": "sintetizar"})
    g.add_edge("mercado", "supervisor")        # o resultado SEMPRE volta ao coordenador
    g.add_edge("conhecimento", "supervisor")
    g.add_edge("sintetizar", END)
    return g.compile()


if __name__ == "__main__":
    # Teste manual: mostra o desenho do grafo e responde uma pergunta composta.
    grafo = montar_supervisor()
    print(grafo.get_graph().draw_mermaid())
    saida = grafo.invoke({"messages": [HumanMessage("Qual a Selic hoje e como funciona o IR do Tesouro Direto?")]})
    print(saida["messages"][-1].content)
```

**O que muda em relação ao Router:**

| | Router (`grafo.py`) | Supervisor (`supervisor.py`) |
|---|---|---|
| Quem decide | `classificar`, **uma vez**, antes de tudo | `supervisor`, **a cada volta**, depois de ver o que já foi respondido |
| Para onde vai o especialista | direto para o `END` | **de volta** ao `supervisor` (seta fixa) |
| Quem escreve a resposta final | o próprio especialista | o nó `sintetizar`, que junta as partes |
| Guardrail | rota inválida vira `conversa` | `MAX_RODADAS = 3`: no máximo 3 delegações, mesmo que o supervisor queira mais |

Rode:

```bash
python -m app.agents.supervisor
```

O terminal mostra primeiro o desenho (cole em [mermaid.live](https://mermaid.live) e veja as setas **voltando** ao `supervisor`) e, depois de alguns segundos, a resposta para *"Qual a Selic hoje e como funciona o IR do Tesouro Direto?"*.

**Compare com o Router**, fazendo a mesma pergunta composta no Streamlit (que usa o Router). Abra os dois traces no Langfuse e preencha a tabela:

| | Router (Streamlit / `/chat`) | Supervisor (`python -m app.agents.supervisor`) |
|---|---|---|
| Respondeu as duas partes? | | |
| Nº de chamadas ao LLM | | |
| Tokens totais | | |
| Tempo total | | |

Resultado no nosso teste (com o prompt de mercado do Passo 2):

| | Router | Supervisor |
|---|---|---|
| Respondeu as duas partes? | **não**: deu a Selic e disse que a parte do IR não era com ele | **sim**: Selic + tabela regressiva do IR, citando a fonte |
| Caminho | classificar → mercado | supervisor → mercado → supervisor → conhecimento → supervisor → mercado → supervisor → sintetizar |
| Chamadas ao LLM | 3 | 12 |
| Tokens totais | ~2.700 | ~13.500 |
| Tempo total | ~6 s | ~83 s |

E para uma pergunta **simples** ("Quanto está a Selic hoje?"):

| | Router | Supervisor |
|---|---|---|
| Chamadas ao LLM | 3 | 5 |
| Tempo total | ~5 s | ~24 s |
| Resposta | a mesma | a mesma |

![Comparação Router × Supervisor na pergunta composta: o Router faz classificar e mercado e responde só a Selic, com 3 chamadas, cerca de 2.700 tokens e 6 segundos; o Supervisor vai e volta entre mercado e conhecimento, sintetiza e responde tudo, com 12 chamadas, cerca de 13.500 tokens e 83 segundos](imagens/router-x-supervisor.png)

O que esses números mostram:

- Na pergunta composta, o Supervisor deu a resposta **completa**, mas com **5 vezes mais tokens** e **14 vezes mais tempo**. Quase um minuto e meio esperando no chat: muita gente desiste antes.
- Ele chamou o `mercado` **duas vezes**: depois de ouvir o `conhecimento`, achou que faltava algo e delegou de novo. Quem parou o loop foi o guardrail `MAX_RODADAS = 3`. **Sem ele, o supervisor poderia ficar delegando sem fim.**
- Na pergunta simples, o Supervisor gastou mais e demorou mais para dar a **mesma** resposta. A maioria das perguntas de um chat é simples.

> 🐞 **Caso real (aconteceu testando esta aula):** com o prompt de mercado **sem** a regra "Você só informa VALORES", o Supervisor nem chamou o especialista de conhecimento. O `mercado` já tinha respondido o IR de memória, e o supervisor achou que estava tudo respondido. Resultado: 5 chamadas e 20 segundos para a mesma resposta do Router, sem nenhuma fonte para o IR. **Um Supervisor só funciona se cada especialista ficar no seu papel.** Quando um especialista "faz o trabalho do outro", o coordenador não tem como perceber que faltou consultar a fonte certa.

> ⏳ **Erro `429 - rate limit` no Supervisor?** São 12 chamadas seguidas, e o plano grátis do Groq aceita cerca de 8 mil tokens **por minuto**. Espere um minuto e rode de novo. Esse é mais um custo do Supervisor: ele bate no limite muito antes do Router.

💬 **Para discutir:** qual você colocaria em produção para um **chat**? E para gerar um **relatório** que alguém lê no dia seguinte, em que esperar 2 minutos não é problema? No FinBot ficamos com o Router; o "Para ir além" mostra um meio-termo (*parallelization*).

### Passo 7 — Experimentos

Faça estes testes no Streamlit e olhe a etiqueta embaixo de cada resposta (e o trace, quando indicado).

1. **A pergunta composta no Router:** "Qual a Selic hoje e como funciona o IR do Tesouro Direto?". O roteador escolheu `mercado` (a primeira intenção da frase), e a resposta trouxe só a Selic. Agora inverta a ordem: "Como funciona o IR do Tesouro Direto e qual a Selic hoje?". Mudou a rota? Esse é o limite do Router: **uma pergunta, um especialista**.

2. **O roteador usa o histórico:** pergunte "Qual a cotação da PETR4?" e, na mesma conversa, "E o MXRF11?". A segunda pergunta sozinha não diz o que você quer, mas o roteador recebe as 4 últimas mensagens e deve escolher `mercado`. No trace, abra o `classificar` e veja a **entrada**: a pergunta anterior está lá.

3. **Pergunta fora do assunto:** "Qual a capital da França?". O `roteador.md` diz que assunto fora de investimentos vai para `conversa`. Resultado no nosso teste: o roteador escolheu **`conhecimento`** (motivo: "pergunta sobre capital de um país"). O especialista buscou nos documentos, não achou nada e respondeu "Não encontrei isso nos documentos." Mesmo assim, o campo `fontes` mostrou `manual_negociacao_b3.pdf`, porque a busca devolve trechos mesmo quando a nota é baixa (a pegadinha da palavra "capital", da Aula 5).

   > 💬 **Para discutir:** o problema está no roteador, no especialista ou nas fontes? Duas melhorias possíveis, sem mexer no código: (a) no `roteador.md`, dar exemplos ("Qual a capital da França?" → conversa); (b) no `conhecimento.md`, pedir que ele não cite fonte quando não usar o trecho. Teste uma delas editando o prompt **no Langfuse** (como na Aula 3) e compare.

4. **Citação com colchetes errados:** pergunte "O que é marcação a mercado no Tesouro Direto?" e olhe o fim da resposta. No nosso teste, mesmo com a regra "não use 【 】" no `conhecimento.md`, o modelo citou `【tesouro_direto.md】`. Modelos têm hábitos fortes que uma regra no prompt nem sempre vence. Na Aula 7, o **revisor** vai resolver isso, porque reescreve toda resposta antes de ela sair.

5. **Rota inválida:** este você não consegue provocar pelo chat (o roteador quase sempre acerta o formato), mas o teste `test_rota_invalida_vira_conversa`, no Passo 8, simula o roteador respondendo `"astrologia"`. Leia o teste e encontre, no `grafo.py`, a linha que garante que nada quebra.

### Passo 8 — Testes

Um teste da Aula 4 precisa saber que agora o roteador decide antes do especialista:

> ✂️ **Como copiar:** o bloco mostra um trecho do arquivo. Acrescente no seu arquivo só o que está entre `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou a linha logo abaixo de `↓ linha nova`). O próprio marcador diz **depois de qual linha** colar: procure essa linha no seu arquivo (`Ctrl+F`). As outras linhas já existem e servem para você achar o lugar. Ao colar, deixe o cursor **no começo da linha** (coluna 1, sem espaços antes), para o VS Code não mudar o recuo. As linhas depois de `APAGUE` aparecem comentadas: apague-as do seu arquivo.

📄 Arquivo `tests/test_aula4.py` (trecho alterado na Aula 6):

```python
def test_loop_pede_ferramenta_e_responde_com_o_dado(falso):
    falso.ferramenta = "cotacao_acao"  # o modelo falso vai pedir esta ferramenta
    # ↓ linha nova: cole logo abaixo de "falso.ferramenta = "cotacao_acao""
    falso.rota = "mercado"  # a partir da Aula 6 o roteador decide antes
    saida = grafo.executar("Quanto está a PETR4?", sessao="m1")
    # APAGUE do seu arquivo a(s) linha(s) abaixo (aqui aparecem comentadas):
    # assert falso.chamadas == ["tool:cotacao_acao", "resposta"]
    # ↓ linha nova: cole logo abaixo de "saida = grafo.executar("Quanto está a PETR4?", sessao="m1")"
    assert falso.chamadas[:3] == ["roteador", "tool:cotacao_acao", "resposta"]
    assert "38.45" in saida["resposta"]
    assert saida["fontes"] == ["brapi.dev"]
```

**Por que esse teste quebraria sem a mudança?** Antes, a primeira chamada ao LLM era o agente pedindo a ferramenta. Agora a primeira é o roteador. O `conftest.py` já sabe imitar o roteador: quando o prompt tem a palavra `ROTEADOR`, o modelo falso responde `{"rota": ...}` com o valor de `falso.rota`. Ele também já imita o supervisor (palavra `SUPERVISOR`). Por isso o `conftest.py` **não muda** nesta aula.

E o arquivo de testes desta aula:

> 🎯 **Para que serve no projeto:** São os **testes** desta aula: conferem se o classificador leva ao especialista certo, se uma rota inválida vira conversa, se os passos internos dos especialistas não "sujam" o histórico, se a API mostra o agente e se o supervisor funciona.

Crie o arquivo `tests/test_aula6.py`:

```python
# tests/test_aula6.py
"""Aula 6 — Router: o classificador escolhe o especialista; especialistas são subgrafos."""
import pytest

# A fixture falso decide a rota pelo campo falso.rota e registra as chamadas em falso.chamadas.
from app.agents import grafo


# Roda o mesmo teste duas vezes: uma para "mercado" e outra para "conhecimento".
@pytest.mark.parametrize("rota, ferramenta", [("mercado", "tool:indicadores_economicos"), ("conhecimento", "tool:buscar_documentos")])
def test_router_leva_ao_especialista(falso, rota, ferramenta):
    falso.rota = rota
    saida = grafo.executar("O que é marcação a mercado no Tesouro Direto?", sessao=f"r-{rota}")
    assert saida["agente"] == rota
    assert falso.chamadas[:2] == ["roteador", ferramenta]
    assert saida["fontes"]


# Rota que não existe vira "conversa" (guardrail), sem quebrar o grafo.
def test_rota_invalida_vira_conversa(falso):
    falso.rota = "astrologia"
    assert grafo.executar("Qual meu signo?", sessao="r-x")["agente"] == "conversa"


# O histórico principal guarda só pergunta e resposta; os passos internos ficam no subgrafo.
def test_subgrafo_nao_suja_o_historico_principal(falso):
    falso.rota = "mercado"
    grafo.executar("Selic hoje?", sessao="r-limpo")
    estado = grafo.grafo().get_state({"configurable": {"thread_id": "r-limpo"}})
    tipos = [m.type for m in estado.values["messages"]]
    assert tipos == ["human", "ai"]  # chamadas de ferramenta ficaram dentro do subgrafo


# A API devolve qual agente respondeu e a rota /grafo mostra o desenho.
def test_api_mostra_agente_e_grafo(api, falso):
    falso.rota = "conhecimento"
    r = api.post("/chat", json={"mensagem": "O que é FGC?", "sessao": "r-api"}).json()
    assert r["agente"] == "conhecimento"
    assert "classificar" in api.get("/grafo").json()["mermaid"]


# O supervisor delega (mercado, depois conhecimento), encerra e sintetiza a resposta.
def test_supervisor_delega_e_sintetiza(falso):
    from langchain_core.messages import HumanMessage

    from app.agents.supervisor import montar_supervisor
    saida = montar_supervisor().invoke({"messages": [HumanMessage("Selic hoje e IR do Tesouro?")]})
    assert [c for c in falso.chamadas if c == "supervisor"] == ["supervisor"] * 3  # mercado, conhecimento, fim
    assert saida["messages"][-1].name == "supervisor"
    assert {"mercado", "conhecimento"} <= {m.name for m in saida["messages"]}


# O perfil do usuário chega ao prompt do especialista.
def test_especialista_recebe_o_perfil(falso):
    from app.repository import perfis
    perfis.salvar_perfil("ana", {"nome": "Ana", "experiencia": "iniciante"})
    falso.rota = "conhecimento"
    sistemas = []
    # Troca temporariamente o método _registrar do modelo falso para guardar os prompts de sistema enviados.
    original = type(falso)._registrar

    def registra(self, evento, mensagens):
        sistemas.append(mensagens[0].content)
        original(self, evento, mensagens)
    mp = pytest.MonkeyPatch()
    mp.setattr(type(falso), "_registrar", registra)
    try:
        grafo.executar("O que é CDI?", sessao="r-perfil", usuario="ana")
    finally:
        mp.undo()  # desfaz a troca, mesmo se o teste falhar
    do_especialista = [s for s in sistemas if "CONHECIMENTO" in s]
    assert do_especialista and "iniciante" in do_especialista[0]
```

O que cada teste garante:

| Teste | O que confere | Conceito da aula |
|---|---|---|
| `test_router_leva_ao_especialista` | a rota escolhida leva ao especialista e à ferramenta certos (roda 2 vezes, uma por rota) | Router |
| `test_rota_invalida_vira_conversa` | uma rota que não existe cai em `conversa`, sem erro | guardrail em código |
| `test_subgrafo_nao_suja_o_historico_principal` | o histórico salvo tem só `human` e `ai`, sem as mensagens de ferramenta | acoplamento fraco |
| `test_api_mostra_agente_e_grafo` | a API devolve o agente, e `/grafo` mostra o desenho | Passo 4 |
| `test_supervisor_delega_e_sintetiza` | o supervisor chama os dois especialistas, encerra e sintetiza | Supervisor |
| `test_especialista_recebe_o_perfil` | o perfil do usuário chega ao prompt do especialista | `{{perfil}}` |

Rode os testes (com o `.venv` ativado):

```bash
pytest -v
```

Todos devem aparecer como `PASSED`, **inclusive os das aulas anteriores** (`test_aula1.py` a `test_aula6.py`). No final, o resumo mostra `33 passed` (26 das aulas anteriores + 7 desta), sem nenhum `failed`. Se um teste de aula anterior quebrar, é sinal de que alguma mudança desta aula afetou o que já funcionava: leia a mensagem do `FAILED` e confira o trecho alterado.

> Os testes **não** gastam tokens nem precisam de internet: o `conftest.py` troca o LLM, o MongoDB e as APIs de mercado por versões falsas.

### Passo 9 — Commit e deploy

Confira antes se os prompts novos estão no Langfuse (Passo 2, item 6). Depois:

```bash
git add .
git commit -m "Aula 6: multiagente com router e subgrafos"
git tag aula-6
git push
git push --tags
```

O Render publica sozinho a cada `git push` e instala o `json_repair` pelo `requirements.txt`. **Não precisa criar variável nova** no Render nem no Streamlit. O Streamlit Cloud também atualiza sozinho o front.

Quando o deploy terminar (no painel do Render, o serviço volta a mostrar **Live**):

1. Abra `https://SEU-APP.onrender.com/docs`, rode **GET /grafo** (**Try it out → Execute**) e confira que o texto tem `classificar`, `mercado` e `conhecimento`.
2. No Streamlit publicado, faça uma pergunta de cada tipo e confira a etiqueta **agente** embaixo das respostas.
3. No Langfuse, filtre **Environment = producao** e abra o trace: o caminho deve começar por `classificar`.

---

## 🛠️ Problemas desta aula

| Se aparecer... | Provável causa | Solução |
|---|---|---|
| `ModuleNotFoundError: No module named 'json_repair'` | faltou instalar a biblioteca nova | `pip install -r requirements-dev.txt` com o `.venv` ativado |
| `FileNotFoundError: ... roteador.md` (ou `mercado.md`, `supervisor.md`...) | o arquivo do prompt não foi criado, ou foi salvo com outro nome ou em outra pasta | Confira em `app/prompts/` os nomes exatos do Passo 2 |
| Toda pergunta cai em `agente: conversa` | o roteador não está devolvendo JSON, ou o prompt usado não é o `roteador.md` | No trace, abra o `classificar` e veja a saída. Confira no Langfuse se o `finbot-roteador` existe com o rótulo `production` |
| A etiqueta **agente** não aparece na tela | o Streamlit não recarregou o código novo | Clique em **Rerun** no navegador; se não resolver, pare (`Ctrl+C`) e rode o `streamlit run` de novo |
| A etiqueta aparece, mas sem o motivo | faltou a linha `motivo` no `schemas.py`, ou o segundo trecho do front | Passo 4 |
| O especialista de mercado diz que não conhece a ferramenta `historico_acao` | o prompt lista `historico_acao`, mas você não fez o Desafio 1 da Aula 5 | Apague `, historico_acao` do `mercado.md` e publique de novo |
| `429 - rate limit` | muitas chamadas seguidas (principalmente no Supervisor) | Espere um minuto e tente de novo |
| `test_loop_pede_ferramenta_e_responde_com_o_dado` falha com `assert ['roteador', ...] == [...]` | faltou alterar o `test_aula4.py` | Passo 8 |
| No app publicado, o agente parou de chamar ferramentas | os prompts novos foram publicados no Langfuse, mas o código da Aula 6 ainda não foi para o Render | Faça o `git push` (Passo 9) |

## ✅ Checklist da aula

- [ ] `python -m app.agents.grafo` mostra o desenho com `classificar` e os três especialistas
- [ ] Cada tipo de pergunta cai no especialista certo (veja a etiqueta e o motivo no front)
- [ ] O histórico principal não tem chamadas de ferramenta (o teste do subgrafo passa)
- [ ] Prompts dos especialistas publicados e versionáveis no Langfuse
- [ ] Tabela Router × Supervisor preenchida com os seus números
- [ ] `pytest`: 33 passed
- [ ] App no ar atualizado; tag `aula-6` no GitHub

## 🚀 Para ir além

- **Handoff:** se o especialista de mercado perceber que a pergunta é conceitual, ele devolve `{"handoff": "conhecimento"}` e o grafo transfere a pergunta.
- **Parallelization:** para perguntas compostas, o roteador devolve **várias** rotas (`{"rotas": ["mercado", "conhecimento"]}`) e o LangGraph executa os especialistas **ao mesmo tempo** (API `Send`). Depois, um nó junta as respostas. Fica mais rápido que o Supervisor, porque não espera um especialista terminar para chamar o outro.
- **Roteador mais barato:** use um modelo menor e mais rápido só no `classificar` (a tarefa é simples). Compare no Langfuse o tempo e os acertos.
- **Cache de roteamento:** perguntas idênticas não precisam chamar o classificador de novo.

## 🧩 Desafios: melhorias no chat

Desafios **opcionais**, para resolver depois da aula. A estrutura do projeto abaixo não inclui o que eles criam.

> ⚠️ **As soluções abaixo não foram testadas com o FinBot rodando**, como os resultados dos Passos 3 a 7. Teste a sua versão com os comandos da aula e anote o que aconteceu.

### Desafio 1 — O roteador aprende com exemplos

**O problema:** no Passo 7 (experimento 3), "Qual a capital da França?" foi para o especialista **`conhecimento`**, e não para `conversa`. O `roteador.md` até diz que "assunto fora de investimentos" vai para `conversa`, mas o modelo leu "capital" e achou que era assunto de investimento (capital de giro, capital próprio...).

**O desafio:** acrescentar **exemplos** ao prompt do roteador. Essa técnica se chama ***few-shot prompting***: em vez de só descrever a regra, você mostra alguns pares "entrada → saída esperada", e o modelo imita o padrão. O nome vem do artigo que apresentou o GPT-3, em 2020, que mostrou que poucos exemplos no prompt (*few shots*) melhoram muito o resultado, sem treinar o modelo de novo.

> BROWN, Tom B. et al. Language Models are Few-Shot Learners. *Advances in Neural Information Processing Systems*, v. 33, p. 1877-1901, 2020. Disponível em: https://arxiv.org/abs/2005.14165.

**Perguntas para testar, antes e depois:**

| Pergunta | Hoje (sem o desafio) | Depois do desafio |
|---|---|---|
| "Qual a capital da França?" | `conhecimento`: "Não encontrei isso nos documentos", com `fontes: manual_negociacao_b3.pdf` | `conversa`, sem fontes |
| "Meu nome é Ana e sou iniciante" | `conversa` | `conversa` (não pode mudar) |
| "Quanto está a Selic hoje?" | `mercado` | `mercado` (não pode mudar) |
| "O que é come-cotas?" | `conhecimento` | `conhecimento` (não pode mudar) |
| "Qual a cotação da PETR4?" e, em seguida, "E o MXRF11?" | `mercado` nas duas | `mercado` nas duas (não pode mudar) |

As linhas "não pode mudar" são tão importantes quanto a primeira: uma correção no prompt pode **quebrar** o que já funcionava. Na Aula 7, você vai automatizar essa conferência com os *evals*.

**Dicas:**

- Escolha exemplos **perto da fronteira** entre duas rotas, como a França (parece investimento, mas não é). Exemplos óbvios ensinam pouco.
- Escreva cada exemplo no **mesmo formato** da resposta esperada: a pergunta e o JSON.
- 4 a 6 exemplos bastam. Cada exemplo aumenta o prompt, e o roteador roda em **toda** pergunta.
- Teste editando o prompt **no site do Langfuse** (como na Aula 3). Quando ficar bom, copie o texto para o `roteador.md`, para o arquivo e o Langfuse não ficarem diferentes.

<details>
<summary>👀 Ver uma solução (tente antes!)</summary>

Acrescente o bloco de exemplos no fim do `app/prompts/roteador.md`:

```markdown
Você é o ROTEADOR do FinBot. Leia a última mensagem do usuário e escolha UM especialista:

- "mercado": quer valores ATUAIS (cotação de ação ou FII, Selic/CDI/IPCA hoje, taxa de um título do Tesouro).
- "conhecimento": quer entender um conceito, uma regra, um imposto, como algo funciona.
- "conversa": saudação, agradecimento, perfil pessoal ou assunto fora de investimentos.

Responda APENAS um JSON, sem texto em volta: {"rota": "mercado", "motivo": "pediu a cotação da PETR4"}

Exemplos:
- "Quanto está a PETR4?" -> {"rota": "mercado", "motivo": "pediu a cotação da PETR4"}
- "O que é come-cotas?" -> {"rota": "conhecimento", "motivo": "quer entender um imposto"}
- "Qual a capital da França?" -> {"rota": "conversa", "motivo": "assunto fora de investimentos"}
- "Meu nome é Ana e sou iniciante" -> {"rota": "conversa", "motivo": "contou sobre o próprio perfil"}
- "Obrigado!" -> {"rota": "conversa", "motivo": "agradecimento"}
```

Publique: `python -m scripts.publicar_prompts --forcar`. Depois, rode o comando do Passo 3 com cada pergunta da tabela e confira a coluna "Depois do desafio".

> 🔜 **Na Aula 7, o roteador ganha a rota `"simulador"`.** Se você fez este desafio, acrescente a linha nova **sem apagar os exemplos**, e aproveite para incluir um exemplo de simulação: `- "Quanto rendem 1000 reais em 1 ano?" -> {"rota": "simulador", "motivo": "quer simular um rendimento"}`.

</details>

**Por que não resolver no código, descartando trechos com nota baixa?** Parece mais simples: "se a melhor nota da busca for menor que X, diga que não encontrou". Medimos as notas do TF-IDF no índice com os 5 `.md` e os 2 PDFs da B3:

| Consulta | 1º lugar | 2º lugar | É sobre o assunto? |
|---|---|---|---|
| "Qual a capital da França?" | 0,217 (manual da B3) | 0,203 (manual da B3) | ❌ não |
| "O que é FII de tijolo?" | 0,260 (`fundos_imobiliarios.md`) | 0,252 (manual da B3) | ✅ o 1º sim; o 2º não |
| "Como funciona o FGC?" | 0,342 (`renda_fixa_cdi.md`) | 0,110 (Guia FÁCIL) | ✅ o 1º sim; o 2º não |

Não existe um X que separe o certo do errado: com X = 0,22, a França sai, mas o 2º lugar do FII (0,252, um trecho do manual que não fala de FII) continua; com X = 0,26, a França sai, mas o trecho certo do FII fica no limite. **A nota do TF-IDF mede palavras em comum, não relevância.** Por isso a decisão "isso é assunto do FinBot?" fica melhor no roteador, que entende a pergunta.

### Desafio 2 — Um roteador mais barato

**O problema:** o `classificar` só escolhe uma entre três palavras, mas usa o **mesmo modelo grande** que escreve as respostas. E ele roda em **toda** pergunta.

**O desafio:** usar um modelo **menor e mais rápido** só no `classificar`, escolhido por uma variável nova, `LLM_MODELO_ROTEADOR`. Se ela não existir, o roteador continua com o modelo de sempre.

**O que medir, antes e depois:**

| Medida | Onde ver | O que esperar |
|---|---|---|
| Tempo do `classificar` | Langfuse, trace → `classificar` → `ChatGroq` → **Latency** | menor |
| Modelo usado | Langfuse, o mesmo `ChatGroq` → **Model** | o nome do modelo menor |
| Rotas certas | os 3 comandos do Passo 3, mais as perguntas do Desafio 1 | as mesmas rotas de antes. Se errar mais, o modelo pequeno não serve |

A terceira linha decide: **economizar não vale se o roteador passar a errar**. Um roteador errado manda a pergunta para o especialista errado, e a resposta inteira sai ruim.

**Dicas:**

- A `criar_modelo()` do `app/llm/fabrica.py` usa sempre `settings.modelo`. Dê a ela um parâmetro opcional, `modelo`, e use `modelo or settings.modelo`.
- Crie o campo `llm_modelo_roteador` no `settings.py`, com padrão `None`.
- No `classificar()`, do `grafo.py`, passe `modelo=settings.llm_modelo_roteador`.
- Veja os modelos disponíveis em [console.groq.com/docs/models](https://console.groq.com/docs/models). Os modelos mudam (a Aula 1 já pegou um desligado).
- ⚠️ O `conftest.py` troca a `criar_modelo` por `lambda temperatura=0.3: modelo`. Se a função passar a receber `modelo=`, essa linha também precisa aceitar o argumento novo, senão os testes quebram com `TypeError`.

<details>
<summary>👀 Ver uma solução (tente antes!)</summary>

📄 `app/config/settings.py`, logo abaixo de `llm_modelo: str | None = None`:

```python
    llm_modelo_roteador: str | None = None  # modelo só do classificar; vazio = o mesmo de LLM_MODELO
```

📄 `app/llm/fabrica.py`: a função ganha o parâmetro `modelo`, e as três linhas `model=settings.modelo` passam a usar `nome`:

```python
def criar_modelo(temperatura: float = 0, modelo: str | None = None) -> BaseChatModel:
    nome = modelo or settings.modelo  # sem modelo pedido, usa o de sempre (LLM_MODELO)
    if settings.llm_provedor == "groq":
        from langchain_groq import ChatGroq
        return ChatGroq(model=nome, temperature=temperatura, api_key=_chave(settings.groq_api_key))

    if settings.llm_provedor == "gemini":
        from langchain_google_genai import ChatGoogleGenerativeAI
        return ChatGoogleGenerativeAI(model=nome, temperature=temperatura,
                                      google_api_key=_chave(settings.gemini_api_key))

    if settings.llm_provedor == "mistral":
        from langchain_mistralai import ChatMistralAI
        return ChatMistralAI(model=nome, temperature=temperatura, api_key=_chave(settings.mistral_api_key))

    raise ValueError(f"Provedor desconhecido: {settings.llm_provedor}")
```

📄 `app/agents/grafo.py`: importe o `settings` no topo (`from app.config.settings import settings`) e, no `classificar()`, troque a linha do modelo:

```python
    resposta = fabrica.criar_modelo(temperatura=0, modelo=settings.llm_modelo_roteador).invoke(
        mensagens, config=config_prompt(prompt))
```

📄 `tests/conftest.py`: a troca da fábrica passa a aceitar o argumento novo:

```python
    monkeypatch.setattr(fabrica, "criar_modelo", lambda temperatura=0.3, modelo=None: modelo_falso)
```

Atenção: no `conftest.py` original, a variável do modelo falso se chama `modelo`. Para a `lambda` não confundir o argumento `modelo` com o modelo falso, renomeie a variável para `modelo_falso` nas linhas `modelo = ModeloFalso()` e `return modelo` dessa fixture.

📄 `.env` (o nome é um exemplo; confira a lista de modelos da Groq):

```env
LLM_MODELO_ROTEADOR=openai/gpt-oss-20b
```

Reinicie a API, faça as perguntas e compare no Langfuse o **Model** e a **Latency** do `ChatGroq` dentro do `classificar`. Para o app no ar usar o mesmo modelo, crie a variável `LLM_MODELO_ROTEADOR` também no Render.

</details>

## 📁 Estrutura do projeto ao final da aula

Confira no painel **Explorer/Explorador** do VS Code se os arquivos novos estão nos lugares abaixo. Nesta aula, `grafo.py`, `sistema.md`, `schemas.py`, `rotas.py`, `streamlit_app.py`, `requirements.txt` e `test_aula4.py` foram atualizados; não crie cópias.

```text
finbot/
├── .env                         # local: credenciais; não publicar
├── .env.example
├── .gitignore
├── README.md
├── requirements.txt
├── requirements-dev.txt
├── render.yaml
├── aulas/
│   ├── aula-01.md
│   ├── aula-02.md
│   ├── aula-03.md
│   ├── aula-04.md
│   ├── aula-05.md
│   ├── aula-06.md
│   ├── aula-07.md
│   └── problemas-comuns.md
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config/
│   │   ├── __init__.py
│   │   └── settings.py
│   ├── llm/
│   │   ├── __init__.py
│   │   ├── fabrica.py
│   │   └── observabilidade.py
│   ├── prompts/
│   │   ├── __init__.py
│   │   ├── catalogo.py
│   │   ├── sistema.md
│   │   ├── roteador.md          # novo
│   │   ├── mercado.md           # novo
│   │   ├── conhecimento.md      # novo
│   │   └── supervisor.md        # novo
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── chatbot.py
│   │   ├── grafo.py
│   │   ├── base.py
│   │   └── supervisor.py        # novo
│   ├── servicos/
│   │   ├── __init__.py
│   │   └── chat.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── schemas.py
│   │   └── rotas.py
│   ├── repository/
│   │   ├── __init__.py
│   │   ├── mongo.py
│   │   ├── checkpointer.py
│   │   ├── perfis.py
│   │   └── conversas.py
│   ├── rag/
│   │   ├── __init__.py
│   │   ├── vetores.py
│   │   ├── indexador.py
│   │   └── busca.py
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── mercado.py
│   │   └── conhecimento.py
│   └── utils/
│       ├── __init__.py
│       ├── mensagens.py
│       ├── http.py
│       └── json_seguro.py       # novo
├── documentos/
│   ├── renda_fixa_cdi.md
│   ├── tesouro_direto.md
│   ├── fundos_imobiliarios.md
│   ├── acoes_b3.md
│   └── impostos_investimentos.md
├── frontend/
│   ├── requirements.txt
│   └── streamlit_app.py
├── scripts/
│   ├── chat_terminal.py
│   ├── publicar_prompts.py
│   └── indexar.py
└── tests/
    ├── conftest.py
    ├── test_aula1.py
    ├── test_aula2.py
    ├── test_aula3.py
    ├── test_aula4.py
    ├── test_aula5.py
    └── test_aula6.py            # novo
```

> A pasta `.venv/` existe no seu computador, mas é ignorada pelo Git. Não a envie ao GitHub. Se você fez o Experimento 5 da Aula 5, a pasta `documentos/` também tem os PDFs da B3.
