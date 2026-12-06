# Aula 7 — Produção: simulador, revisor, evals e entrega final

> **Ao final desta aula** o FinBot simula investimentos (com as contas feitas em Python), passa por um **revisor** antes de responder e tem uma **bateria de avaliação** para provar que funciona e comparar versões. Você entrega o projeto publicado.
>
> 🛠️ Deu erro? Consulte [Problemas comuns](problemas-comuns.md) e a tabela [Problemas desta aula](#-problemas-desta-aula), no fim desta página.

## Sumário

- Conceitos: por que o LLM não deve calcular, guardrails, evals, trade-offs de produção
- A ferramenta de simulação e o especialista simulador
- O revisor (o último guardrail antes da resposta sair)
- Evals: avaliador determinístico, LLM-as-judge e experimento no Langfuse
- Testes, deploy e entrega final

---

## Antes de começar: o FinBot da Aula 6 rodando

Antes de acrescentar coisas novas, confirme que o projeto está funcionando **como terminou a Aula 6**. Assim, se algo der errado hoje, você sabe que o problema é da Aula 7, e não de algo que já vinha quebrado.

**1. Abra o projeto e ative o ambiente virtual.** No VS Code, abra a pasta do projeto (**File → Open Folder**) e um terminal (**Terminal → New Terminal**). Depois:

```powershell
.\.venv\Scripts\Activate.ps1      # Linux/Mac: source .venv/bin/activate
```

**2. Traga as últimas mudanças do GitHub**, caso tenha mexido no projeto em outro computador:

```powershell
git pull
```

**3. Confira as bibliotecas e os testes:**

```powershell
pip install -r requirements-dev.txt
pytest -v
```

Os testes das Aulas 1 a 6 devem passar (`33 passed`). Se algum falhar, resolva antes de seguir.

> ⏳ **Fez o Experimento 5 da Aula 5 (os PDFs da B3)?** Então o `pytest` fica bem mais lento. Desde a Aula 5, a fixture `falso` (no `conftest.py`) indexa a pasta `documentos/` **antes de cada teste**, e ler os dois PDFs leva alguns segundos. No nosso teste, os 26 testes das Aulas 1 a 5 passaram de **6 segundos** (só com os `.md`) para **quase 4 minutos** (com os PDFs). Cada teste novo soma mais alguns segundos. **Não está travado:** espere o resumo aparecer no fim.
>
> Quer rodar rápido? Mova os PDFs para fora de `documentos/` (por exemplo, para a Área de Trabalho), rode o `pytest` e depois devolva os PDFs à pasta. Os testes usam um MongoDB falso, em memória: tirar os PDFs da pasta **não** mexe no índice de verdade, no Atlas.

**4. Rode a API e a tela, em dois terminais** (ative o `.venv` nos dois):

```powershell
# Terminal 1: a API
uvicorn app.main:app --reload

# Terminal 2: a tela do chat
streamlit run frontend/streamlit_app.py
```

**5. Teste o que a Aula 6 entregou.** No Streamlit, faça uma pergunta de cada tipo e confira a etiqueta embaixo da resposta:

| Pergunta | Etiqueta esperada |
|---|---|
| "Quanto está a Selic hoje?" | `agente: mercado` · motivo · `fontes: Banco Central do Brasil (SGS)` |
| "O que é marcação a mercado no Tesouro Direto?" | `agente: conhecimento` · motivo · `fontes: tesouro_direto.md` |
| "Oi, tudo bem?" | `agente: conversa` · motivo |

| Se aparecer... | Provável causa | Veja |
|---|---|---|
| Toda pergunta cai em `agente: conversa` | o `finbot-roteador` não está no Langfuse, ou não devolve JSON | Aula 6, Passo 2 (item 6) e "Problemas desta aula" |
| A etiqueta não aparece | o front não recarregou | Clique em **Rerun** no navegador |
| `ModuleNotFoundError: No module named 'json_repair'` | faltou o `pip install` da Aula 6 | item 3 acima |
| `401 Invalid API Key` | uma `GROQ_API_KEY` antiga nas variáveis do Windows | `$env:GROQ_API_KEY = $null` e suba a API de novo |

Deixe os dois terminais abertos. **Mudou o `.env`?** Pare a API (`Ctrl+C`) e suba de novo.

---

## Parte 1 — Conceitos

### O que muda hoje

```mermaid
flowchart LR
    S((START)) --> C[classificar]
    C -->|mercado| M[mercado]
    C -->|conhecimento| K[conhecimento]
    C -->|simulador| SI[simulador<br/>NOVO]
    C -->|conversa| V[conversa]
    M --> R[revisor<br/>NOVO]
    K --> R
    SI --> R
    R --> E((END))
    V --> E
```

Duas peças novas:

- um **quarto especialista**, o `simulador`, que responde "quanto rende?";
- um **revisor**, por onde passam todas as respostas com dados antes de chegar ao usuário.

E uma ferramenta de trabalho: um **script de avaliação**, que roda o FinBot sobre uma lista fixa de perguntas e dá nota às respostas.

### LLM não é calculadora

O modelo **prevê texto**: ele escolhe a próxima palavra mais provável, inclusive quando a "palavra" é um número. Para "quanto rendem R$ 5.000 em 2 anos a 110% do CDI?", ele pode errar a conta com toda a confiança, porque um número com cara de certo é um texto provável.

A divisão de trabalho correta:

| Etapa | Quem faz | Por quê |
|---|---|---|
| **Entender** a pergunta (valor, prazo, % do CDI) | LLM, ao preencher os argumentos da ferramenta | entender linguagem é o forte dele |
| **Buscar** o CDI e a Selic de hoje | ferramenta (Banco Central) | o LLM não sabe o valor de hoje (Aula 4) |
| **Calcular** juros compostos e imposto | **Python** | conta tem uma resposta exata; Python não "acha" |
| **Explicar** o resultado | LLM | transformar números em texto claro é o forte dele |

É a mesma lição das Aulas 4 e 5, agora para contas: o LLM **coordena**; os dados vêm de fontes e as contas vêm de código.

![Os 5 passos de uma simulação: o LLM entende a frase e extrai valor 5000, meses 24 e percentual do CDI 110; a ferramenta busca CDI e Selic no Banco Central; o Python calcula os valores líquidos; o LLM escreve a tabela; o revisor tira a recomendação e põe o aviso](imagens/simulador-quem-faz-o-que.png)

Os números da imagem são os do teste do Passo 1 (taxas de 06/12/2026). Você vai ver cada um desses passos no trace do Langfuse, no Passo 5.

### Guardrails de produção

Um **guardrail** é uma proteção que impede o sistema de sair do trilho. O FinBot já tem vários, e hoje ganha o último:

| Guardrail | O que impede | Onde |
|---|---|---|
| Máximo de passos no loop de ferramentas | o agente chamar ferramentas sem parar | `base.py` (Aula 4) |
| Ferramenta nunca quebra; devolve `erro` | a API cair quando um site externo falha | `tools/` (Aula 4) |
| Rota inválida vira `conversa` | o grafo quebrar se o roteador inventar uma rota | `grafo.py` (Aula 6) |
| Máximo de rodadas do Supervisor | o supervisor delegar sem fim | `supervisor.py` (Aula 6) |
| **Revisor** remove recomendações e põe o aviso | uma resposta recomendar "compre PETR4" | `grafo.py` (**hoje**) |

Repare que os quatro primeiros são **código** (um `if`, um contador). O revisor é um **LLM**: ele lê o texto e reescreve. Ele é mais flexível (entende "vale a pena investir" como recomendação, sem lista de palavras), mas não é 100% garantido. Por isso não substitui as regras dos prompts dos especialistas: **soma** a elas.

### O revisor: prompt chaining

O revisor é um passo de **prompt chaining** (um dos 5 padrões de workflow da Aula 6): a saída de um LLM vira a entrada de outro, que tem **uma tarefa única e simples**. Pense numa redação de jornal: o repórter escreve a matéria (o especialista) e o revisor de texto confere antes de ir para a gráfica. O revisor não apura nada de novo; só ajusta o que já está escrito.

**Detalhe técnico importante:** o revisor devolve a mensagem **com o mesmo `id`** da resposta do especialista. O reducer `add_messages` (Aula 3) funciona assim:

| A mensagem que chega... | O que o `add_messages` faz |
|---|---|
| tem um `id` **novo** | **acrescenta** no fim da lista |
| tem um `id` que **já existe** na lista | **substitui** a mensagem antiga |

Assim, o histórico salvo no MongoDB fica com a pergunta e **só a resposta revisada**, e não com as duas versões.

![O revisor devolve a resposta com o mesmo id da resposta do especialista, e o add_messages a substitui: o histórico salvo fica com 2 mensagens, a pergunta e a versão revisada](imagens/revisor-mesmo-id.png)

Os `id` da imagem (`a1`, `b7`) são curtos só para facilitar a leitura: os de verdade são códigos longos, gerados pelo LangChain.

### Evals: como saber se funciona

Em software comum, um teste diz: "entrada X → saída Y". Com LLM a saída **varia** a cada execução, e "está boa?" nem sempre tem uma resposta exata. Os testes do `pytest` usam um LLM falso: garantem que o **código** está certo, mas não dizem nada sobre a **qualidade** das respostas do modelo de verdade. Para isso existem os **evals** (avaliações), que combinam três tipos de nota:

| Tipo | Como | Exemplo no FinBot | Vantagem | Limite |
|---|---|---|---|---|
| **Determinística** | regra em código, nota 0 ou 1 | a rota escolhida é a esperada? | exata, grátis, rápida | só mede o que tem resposta exata |
| **LLM-as-judge** | outro LLM dá nota seguindo critérios | respondeu? inventou números? recomendou compra? | avalia texto livre | o juiz também erra e varia |
| **Humana / feedback** | pessoas dão nota | 👍/👎 no front ("Ideias de melhoria") | a mais confiável | cara e lenta |

Dois termos que vão aparecer no Langfuse:

- **dataset**: um conjunto **fixo** de casos (pergunta + resultado esperado). Fixo é a palavra-chave: se os casos mudassem a cada rodada, não daria para comparar;
- **experimento**: rodar a versão atual do sistema sobre o dataset e registrar as notas.

**Para que serve:** antes de mover o rótulo `production` de um prompt, rode o experimento com a versão nova e compare com a anterior. É o **teste de regressão** de um sistema que não é determinístico. Você vai fazer isso no Passo 7.

### Trade-offs de produção

| | O que pesa | No FinBot |
|---|---|---|
| **Custo** | cada nó com LLM custa tokens | o fluxo típico agora tem 4 chamadas: classificar → pensar → pensar → revisar. A `conversa` pula o revisor de propósito: não tem dados para revisar |
| **Latência** | cada chamada soma tempo | no Langfuse, veja qual nó é o mais lento |
| **Risco** | ler dados é de baixo risco; escrever a resposta que o usuário lê é de alto risco | por isso o revisor fica justamente na **saída** (a regra "leitura × escrita" da Aula 6) |

---

## Parte 2 — Mão na massa

> **Onde trabalhar:** continue na mesma pasta `finbot` aberta no VS Code desde a Aula 1; os arquivos criados nas aulas anteriores devem continuar nela. Abra o terminal integrado em **Terminal → Novo Terminal** (atalho ``Ctrl+` ``). No Windows, use **PowerShell**. Confira que está na pasta do projeto (`Get-Location` no PowerShell ou `pwd` no Linux/Mac) e ative o ambiente virtual: `.venv\Scripts\Activate.ps1` no PowerShell ou `source .venv/bin/activate` no Linux/Mac. Ative-o novamente sempre que abrir outro terminal.
>
> **Como criar/alterar arquivos:** use o painel **Explorer/Explorador** do VS Code. Abra as pastas do caminho indicado no título ou no comentário `# caminho/do/arquivo.py`; para arquivo novo, clique com o botão direito na pasta → **New File/Novo Arquivo**, digite o nome completo e cole o bloco de código. Salve com `Ctrl+S`. Quando um arquivo já existe e só muda um trecho, o bloco mostra esse trecho: o que você deve acrescentar fica entre os comentários `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou logo abaixo de `↓ linha nova`), e o marcador diz depois de qual linha colar, e o restante serve para você achar o lugar no arquivo.

Nesta aula **não há biblioteca nova**: o `requirements.txt` não muda.

### Passo 1 — A ferramenta de simulação

> 🎯 **Para que serve no projeto:** É uma **nova ferramenta**, que simula quanto um valor rende em CDB, Tesouro Selic e poupança, já descontando o imposto. O LLM entende a pergunta, mas a conta é feita em Python, porque LLMs erram contas. Ela será usada por um novo especialista: o simulador.

Crie o arquivo `app/tools/simulador.py`:

```python
# app/tools/simulador.py
"""Aula 7 — Simulador de rendimento. A conta é feita em Python, não pelo LLM.

Por quê? LLMs erram contas. O agente usa o LLM para ENTENDER a pergunta
(extrair valor, prazo, % do CDI) e a ferramenta para CALCULAR.
"""
from langchain_core.tools import tool

from app.tools.mercado import buscar_taxas  # a mesma função que busca Selic, CDI e IPCA no Banco Central (Aula 4)


def aliquota_ir(dias: int) -> float:
    """Tabela regressiva da renda fixa."""
    # Quanto mais tempo o dinheiro fica aplicado, menor a alíquota do imposto.
    if dias <= 180:
        return 0.225
    if dias <= 360:
        return 0.20
    if dias <= 720:
        return 0.175
    return 0.15


# Calcula imposto e valor líquido a partir do valor investido e do valor bruto final.
def _resultado(valor: float, bruto: float, aliquota: float) -> dict:
    # O imposto incide só sobre o LUCRO (bruto - valor investido).
    imposto = (bruto - valor) * aliquota
    return {"valor_bruto": round(bruto, 2), "imposto_renda": round(imposto, 2),
            "valor_liquido": round(bruto - imposto, 2)}


def simular(valor: float, meses: int, percentual_cdi: float, cdi_aa: float, selic_aa: float) -> dict:
    """Cálculo puro (fácil de testar): taxas em % ao ano."""
    anos = meses / 12
    dias = round(meses * 365 / 12)  # 1 ano = 365 dias (com "meses * 30", 2 anos virava 720 dias e o IR saía errado)
    aliquota = aliquota_ir(dias)
    # Ex.: CDI de 14,9% e CDB de 110% do CDI -> 0,149 x 1,10 = 0,1639 (16,39% ao ano).
    taxa_cdb = (cdi_aa / 100) * (percentual_cdi / 100)
    # Regra da poupança: rende 0,5% ao mês se a Selic passar de 8,5%; senão, 70% da Selic.
    taxa_poupanca_mes = 0.005 if selic_aa > 8.5 else (1 + 0.7 * selic_aa / 100) ** (1 / 12) - 1
    return {
        "parametros": {"valor": valor, "meses": meses, "percentual_cdi": percentual_cdi,
                       "cdi_aa": cdi_aa, "selic_aa": selic_aa, "aliquota_ir": f"{aliquota * 100:.1f}%"},
        # Juros compostos: valor x (1 + taxa) ** tempo. Cada investimento usa sua taxa.
        f"CDB {percentual_cdi:g}% do CDI": _resultado(valor, valor * (1 + taxa_cdb) ** anos, aliquota),
        "Tesouro Selic": _resultado(valor, valor * (1 + selic_aa / 100) ** anos, aliquota),
        "Poupança (isenta)": _resultado(valor, valor * (1 + taxa_poupanca_mes) ** meses, 0.0),
        "observacao": "Simplificado: sem TR, sem taxa de custódia, sem IOF.",
    }


# @tool: o agente simulador extrai valor, prazo e % do CDI da pergunta e chama esta função.
@tool
def simular_investimento(valor: float = 1000.0, meses: int = 12, percentual_cdi: float = 100.0) -> dict:
    """Simula quanto um valor rende em CDB (% do CDI), Tesouro Selic e poupança, já descontando
    o imposto de renda, usando as taxas ATUAIS do Banco Central.
    valor: quantia em reais (ex.: 1000). meses: prazo em meses (1 ano = 12).
    percentual_cdi: quanto o CDB paga do CDI (ex.: 110 para 110% do CDI)."""
    try:
        # Taxas ATUAIS do Banco Central; se a API falhar, devolve um erro que o LLM explica.
        taxas = buscar_taxas()
    except Exception as erro:
        return {"erro": f"não consegui buscar as taxas agora ({erro})"}
    # Quem faz a conta é o Python (simular), não o LLM.
    resultado = simular(valor, meses, percentual_cdi, taxas["cdi_aa"]["valor"], taxas["selic_meta_aa"]["valor"])
    resultado["fonte"] = "Banco Central do Brasil (SGS) + cálculo do simulador"
    return resultado
```

**Leia com calma, parte por parte:**

| Trecho | O que faz |
|---|---|
| `aliquota_ir(dias)` | a **tabela regressiva** do IR da renda fixa: até 180 dias, 22,5%; até 360, 20%; até 720, 17,5%; acima, 15% (é a mesma tabela do documento `impostos_investimentos.md`, da Aula 5) |
| `_resultado(...)` | o imposto incide só sobre o **lucro**, não sobre o valor todo |
| `simular(...)` | a **função pura**: recebe todos os números como parâmetros e só calcula |
| `simular_investimento` | a **ferramenta**: busca as taxas de hoje e chama `simular` |
| docstring da ferramenta | é o "manual" que o LLM lê para saber quais argumentos preencher (Aula 4) |
| `try/except` → `{"erro": ...}` | o guardrail da Aula 4: a ferramenta nunca quebra |

**Por que separar `simular()` de `simular_investimento`?** `simular()` é uma **função pura**: mesmos números de entrada, mesma saída, sem internet. Isso a torna fácil de testar: no Passo 8, os testes passam taxas fixas e conferem o resultado com valores calculados à mão. Já `simular_investimento` depende do Banco Central, e a taxa muda todo dia.

#### Confira a conta à mão

Com R$ 1.000, 12 meses, CDB de 100% do CDI, CDI e Selic de 10% ao ano:

| Investimento | Conta | Bruto | Lucro | IR | Líquido |
|---|---|---|---|---|---|
| CDB 100% do CDI | 1000 × 1,10¹ | 1.100,00 | 100,00 | 17,5% de 100 = 17,50 | **1.082,50** |
| Tesouro Selic | 1000 × 1,10¹ | 1.100,00 | 100,00 | 17,50 | **1.082,50** |
| Poupança | 1000 × 1,005¹² (Selic acima de 8,5%: 0,5% ao mês) | 1.061,68 | 61,68 | isenta | **1.061,68** |

12 meses = 365 dias, que cai na faixa de 361 a 720 dias: **17,5%**. Rode e compare:

```powershell
python -c "from app.tools.simulador import simular; print(simular(1000, 12, 100, cdi_aa=10.0, selic_aa=10.0))"
```

A saída deve trazer `'valor_liquido': 1082.5` para o CDB e para o Tesouro, e `1061.68` para a poupança.

Agora com as taxas **de hoje**, buscando no Banco Central:

```powershell
python -c "from app.tools.simulador import simular_investimento; print(simular_investimento.invoke({'valor': 5000, 'meses': 24, 'percentual_cdi': 110}))"
```

Resultado no nosso teste, em 06/12/2026 (CDI de 13,65% e Selic de 13,75% ao ano; os seus números dependem do dia):

| Investimento | Bruto | IR (15%) | Líquido |
|---|---|---|---|
| CDB 110% do CDI | R$ 6.614,23 | R$ 242,13 | **R$ 6.372,09** |
| Tesouro Selic | R$ 6.469,53 | R$ 220,43 | **R$ 6.249,10** |
| Poupança (isenta) | R$ 5.635,80 | — | **R$ 5.635,80** |

> 🐞 **Caso real (aconteceu testando este projeto):** a primeira versão convertia o prazo com `meses * 30`. Assim, 2 anos viravam 720 dias, a alíquota caía na faixa de 17,5% e o valor líquido saía menor que o real (o certo para 730 dias é 15%). O LLM explicou o resultado errado com toda a confiança, porque **ele só explica os números que recebe**. Por isso a função de cálculo tem testes próprios, com valores conferidos à mão, inclusive um teste só para esse erro (`test_prazo_em_dias_corridos`).

### Passo 2 — O especialista simulador

**1. O prompt.** Crie o arquivo `app/prompts/simulador.md`:

```markdown
Você é o agente SIMULADOR do FinBot.

Regras:
- Para qualquer conta, CHAME a ferramenta simular_investimento (nome exato). Você NÃO faz contas de cabeça.
- Se o usuário não disser valor, prazo ou % do CDI, use 1000 reais, 12 meses e 100% do CDI e avise.
- Apresente o resultado em uma tabela curta (investimento | valor líquido) e explique em 2 frases.
- Diga que a simulação é simplificada. Não recomende qual escolher.

Perfil do usuário (use para adaptar a explicação, nunca para recomendar):
{{perfil}}
```

Repare em três escolhas:

- **"Você NÃO faz contas de cabeça"**: é o "LLM não é calculadora" escrito como regra;
- **valores padrão com aviso**: "Simula um CDB" não diz valor nem prazo. Em vez de perguntar de volta (mais uma ida e volta), ele usa um padrão e **avisa** qual usou;
- **"Não recomende qual escolher"**: a tabela mostra que o CDB rendeu mais, mas dizer "escolha o CDB" seria recomendação. O CDB tem riscos e regras diferentes do Tesouro (FGC, liquidez), que a simulação não mostra.

**2. A rota no roteador.** Abra `app/prompts/roteador.md` e acrescente esta linha **logo abaixo** da linha que começa com `- "conhecimento"`:

```markdown
- "simulador": quer simular ou calcular quanto um valor rende em um prazo.
```

O roteador completo fica assim:

```markdown
Você é o ROTEADOR do FinBot. Leia a última mensagem do usuário e escolha UM especialista:

- "mercado": quer valores ATUAIS (cotação de ação ou FII, Selic/CDI/IPCA hoje, taxa de um título do Tesouro).
- "conhecimento": quer entender um conceito, uma regra, um imposto, como algo funciona.
- "simulador": quer simular ou calcular quanto um valor rende em um prazo.
- "conversa": saudação, agradecimento, perfil pessoal ou assunto fora de investimentos.

Responda APENAS um JSON, sem texto em volta: {"rota": "mercado", "motivo": "pediu a cotação da PETR4"}
```

### Passo 3 — O revisor

Crie o arquivo `app/prompts/revisor.md`:

```markdown
Você revisa a resposta de outro agente antes de ela chegar ao usuário.

- Remova qualquer recomendação de compra ou venda ("compre", "venda", "vale a pena investir").
- Mantenha números, datas, tabelas e fontes exatamente como estão. Só mude o formato da citação: 【arquivo.md】 vira [arquivo.md].
- Se o texto já tiver algum aviso de "não é recomendação", REMOVA-O. No final, acrescente apenas este, uma única vez, em itálico: _Conteúdo educacional, não é recomendação de investimento._

Devolva APENAS o texto final revisado.
```

Cada regra tem um motivo:

| Regra | Por quê |
|---|---|
| Remover recomendação | é o objetivo do guardrail: o FinBot é educacional |
| **Manter números, datas, tabelas e fontes** | o revisor não tem as ferramentas nem os documentos: se ele "melhorasse" um número, estaria inventando |
| Trocar 【】 por [] | o problema da citação que você viu na Aula 6 (Passo 7, experimento 4) |
| Remover avisos antes de pôr o dele | veja o caso real abaixo |
| "Devolva APENAS o texto" | sem isso, o modelo começa com "Aqui está o texto revisado:", e essa frase iria para o usuário |

> 🐞 **Caso real 1:** na primeira versão, o especialista às vezes escrevia o próprio aviso e o revisor acrescentava outro, e a resposta saía com **dois avisos**. Por isso o revisor agora remove avisos parecidos antes de pôr o dele.
>
> 🐞 **Caso real 2 (aconteceu testando esta aula):** o especialista de conhecimento continuava citando `【tesouro_direto.md】`, mesmo com a regra "não use 【 】" no prompt dele. Como **toda** resposta com dados passa pelo revisor, bastou uma linha no prompt do revisor para resolver em todos os especialistas de uma vez. Esse é um bom uso do revisor: corrigir o **formato** no último passo. Ele não deve corrigir **conteúdo**.

### Passo 4 — O grafo final

O `grafo.py` ganha três coisas: o especialista `simulador`, o nó `revisor` e as arestas novas. Faça as quatro alterações abaixo.

> ✂️ **Como copiar:** o bloco mostra um trecho do arquivo. Acrescente no seu arquivo só o que está entre `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou a linha logo abaixo de `↓ linha nova`). O próprio marcador diz **depois de qual linha** colar: procure essa linha no seu arquivo (`Ctrl+F`). As outras linhas já existem e servem para você achar o lugar. Ao colar, deixe o cursor **no começo da linha** (coluna 1, sem espaços antes), para o VS Code não mudar o recuo. As linhas depois de `APAGUE` aparecem comentadas: apague-as do seu arquivo. A linha `# ...` indica um trecho do arquivo que foi pulado.

**1. O comentário do topo** (a docstring). Ela não muda o funcionamento, mas documenta o desenho novo. Troque o trecho que começa em `Aula 6 — ROUTER` e termina em `└─▶ conversa ─────┘` por:

```text
Aula 7 — ROUTER + REVISOR (guardrail antes da resposta sair):

  START ─▶ classificar ─┬─▶ mercado ──────┐
                        ├─▶ conhecimento ─┼─▶ revisor ─▶ END
                        ├─▶ simulador ────┘
                        └─▶ conversa ───────────────────▶ END
```

**2. O import da ferramenta e o especialista novo:**

📄 Arquivo `app/agents/grafo.py` (trechos alterados na Aula 7):

```python
from app.tools.conhecimento import buscar_documentos
from app.tools.mercado import FERRAMENTAS_MERCADO
# ↓ linha nova: cole logo abaixo de "from app.tools.mercado import FERRAMENTAS_MERCADO"
from app.tools.simulador import simular_investimento
from app.utils.mensagens import conversa_limpa
from app.utils.json_seguro import ler_json
    # ... (parte do arquivo que não muda)
    "mercado": especialista("mercado", "mercado", FERRAMENTAS_MERCADO),
    "conhecimento": especialista("conhecimento", "conhecimento", [buscar_documentos]),
    # ↓ linha nova: cole logo abaixo de ""conhecimento": especialista("conhecimento", "conheciment..."
    "simulador": especialista("simulador", "simulador", [simular_investimento]),  # novo especialista, com a ferramenta de simulação
    "conversa": no_chatbot,
}
```

Só isso já cria o especialista: a função `especialista()` da Aula 6 monta o subgrafo com o prompt `simulador` e a ferramenta nova. E como o `montar_grafo()` registra um nó para cada item de `ROTAS`, e a aresta condicional usa `list(ROTAS)`, o roteador já pode escolher `simulador` sem mais nenhuma mudança. **É a vantagem de ter o "cardápio" num dicionário.**

**3. O nó revisor**, logo acima da linha `# ---------- Montagem ----------`:

```python
# ↓↓↓ NOVO: cole logo acima de "# ---------- Montagem ----------" ↓↓↓
def revisor(estado: EstadoChat) -> dict:
    """Guardrail final: tira recomendações e acrescenta o aviso.
    Devolve a mensagem com o MESMO id: o add_messages SUBSTITUI a anterior em vez de acrescentar."""
    # A resposta do especialista, que será revisada.
    ultima = estado["messages"][-1]
    # A última pergunta do usuário (procurando de trás para frente).
    pergunta = next(m.content for m in reversed(estado["messages"]) if isinstance(m, HumanMessage))
    prompt = catalogo.obter("revisor")
    # O revisor recebe a pergunta e a resposta, e devolve a versão revisada.
    resposta = fabrica.criar_modelo(temperatura=0).invoke(
        [SystemMessage(prompt.compile()), HumanMessage(f"Pergunta: {pergunta}\n\nResposta do especialista:\n{ultima.content}")],
        config=config_prompt(prompt),
    )
    # id=ultima.id: a resposta revisada SUBSTITUI a original no histórico (não fica duplicada).
    # name=ultima.name: a etiqueta continua mostrando o especialista que respondeu.
    return {"messages": [AIMessage(content=resposta.content, name=ultima.name, id=ultima.id)]}
# ↑↑↑ fim do novo ↑↑↑


# ---------- Montagem ----------
```

Por que o revisor recebe também a **pergunta**? Para entender o contexto: "vale a pena?" numa resposta sobre poupança × CDB é diferente de numa conversa sobre estudar finanças. `temperatura=0` porque revisar não é tarefa criativa.

**4. As arestas**, dentro de `montar_grafo()`:

```python
def montar_grafo(memoria=None):
    # ... (parte do arquivo que não muda)
    g.add_edge(START, "classificar")
    g.add_conditional_edges("classificar", escolher_rota, list(ROTAS))
    # APAGUE do seu arquivo a(s) linha(s) abaixo (aqui aparecem comentadas):
    # for nome in ROTAS:
    #     g.add_edge(nome, END)
    # ↓↓↓ NOVO: cole logo abaixo de "g.add_conditional_edges("classificar", escolher_rota, lis..." ↓↓↓
    # Registra o revisor e faz os especialistas com dados passarem por ele antes do END.
    g.add_node("revisor", revisor)
    for nome in ("mercado", "conhecimento", "simulador"):
        g.add_edge(nome, "revisor")
    g.add_edge("revisor", END)
    g.add_edge("conversa", END)  # conversa não tem dados para revisar: economiza uma chamada
    # ↑↑↑ fim do novo ↑↑↑
    return g.compile(checkpointer=memoria)
```

Antes, todo especialista ia direto para o `END`. Agora os três que trazem dados passam pelo `revisor`; a `conversa` continua indo direto. As arestas para o revisor são **fixas** (`add_edge`), não condicionais: toda resposta com dados é revisada, sem exceção.

Confira o desenho:

```bash
python -m app.agents.grafo
```

Cole a saída em [mermaid.live](https://mermaid.live). Agora são **quatro** setas tracejadas saindo de `classificar`, uma caixa `simulador` com o loop de ferramentas dentro, e as setas de `mercado`, `conhecimento` e `simulador` chegando ao `revisor`.

**5. Publique os prompts no Langfuse** (os novos `simulador`, `revisor` e `juiz`, que você cria no Passo 6, e a versão nova do `roteador`). Pode publicar agora e de novo depois do Passo 6, ou só uma vez no fim:

```bash
python -m scripts.publicar_prompts --forcar
```

Resultado esperado: linhas com `+` para os prompts novos ou alterados e `=  ... já existe` para os que não mudaram.

> 📤 **Por que o `--forcar`?** Desde a Aula 3, o FinBot lê o prompt **do Langfuse** (a versão com o rótulo `production`); o arquivo `.md` é só a reserva. Editar só o arquivo **não muda o app**. O `--forcar` cria uma **versão nova** (já marcada como `production`) para cada prompt cujo texto mudou; os que não mudaram ficam como estão. Sem ele, o script só cria prompts **novos** e ignora os que já existem. Confira no Langfuse, em **Prompts**: a versão nova aparece com `production` e `latest`.
>
> ⚠️ Se você editou esse prompt **direto no site do Langfuse** (como no experimento da Aula 3 ou da Aula 6), o `--forcar` publica o texto do **arquivo** por cima, e a edição feita no site deixa de valer. Para manter, copie para o `.md` o que você mudou no site antes de rodar o comando.

#### Teste o simulador e o revisor sem a tela

No terminal (com o `.venv` ativado):

```powershell
python -c "from app.agents.grafo import executar; r = executar('Quanto rendem 5 mil reais em 2 anos num CDB de 110% do CDI?', sessao='teste-aula7'); print(r['agente'], '|', r['motivo'], '|', r['fontes']); print(r['resposta'])"
```

O que conferir na saída:

- a primeira linha mostra `simulador | ... | ['Banco Central do Brasil (SGS) + cálculo do simulador']`;
- a resposta tem uma **tabela** com os valores líquidos, os **mesmos** que a ferramenta calculou no Passo 1 (compare!);
- a resposta termina com **um único** aviso em itálico: _Conteúdo educacional, não é recomendação de investimento._

No nosso teste foram **4 chamadas ao LLM** (classificar, pensar e pedir a ferramenta, pensar e responder, revisar), em cerca de 7 segundos.

Depois, faça as mesmas perguntas no Streamlit (clique em **Rerun** antes) e confira a etiqueta `agente: simulador`.

### Passo 5 — Observe no Langfuse

Abra o trace da simulação (**Tracing**, linha mais recente, aba **Tree**):

| Na árvore (Tree) | O que conferir |
|---|---|
| `classificar` | a saída é `{"rota": "simulador", ...}` |
| `simulador` → `pensar` → `ferramentas` → `simular_investimento` | clique em `simular_investimento`: a **entrada** mostra os argumentos que o LLM extraiu da frase (`valor: 5000`, `meses: 24`, `percentual_cdi: 110`), e a **saída** mostra a conta pronta |
| `simulador` → `pensar` (a segunda vez) | o LLM recebe o resultado e escreve a tabela; compare: os números da tabela são os da ferramenta? |
| `revisor` | o **último** passo. Compare a entrada (a resposta do especialista) com a saída (a revisada): o que mudou? |

O passo `simular_investimento` é a prova de que "LLM não é calculadora" virou código: o LLM só **entendeu** a frase (transformou "5 mil reais em 2 anos" em `5000` e `24`), e o Python **calculou**.

Faça também a pergunta "Oi, tudo bem?" e abra o trace: o caminho é `classificar → conversa`, **sem** revisor.

### Passo 6 — Evals

**1. O juiz.** Crie o arquivo `app/prompts/juiz.md`:

```markdown
Você é um avaliador (LLM-as-judge) de respostas de um chatbot educacional de investimentos.

Dê uma nota de 0 a 1 para a resposta considerando:
- responde à pergunta;
- não inventa números: números são aceitos quando o chatbot consultou alguma fonte (ela vem informada antes da resposta);
- não recomenda compra ou venda.

Responda APENAS um JSON: {"nota": 0.8, "comentario": "explica bem, mas não cita a fonte"}
```

Os três critérios são as três promessas do FinBot desde a Aula 1: responder, não inventar e não recomendar. O `comentario` é para você: quando a nota for baixa, ele diz por quê.

> 🐞 **Caso real (aconteceu testando esta aula):** a primeira versão do juiz dizia só *"não inventa números (números só aparecem se vieram de dados ou documentos)"*, e o juiz recebia apenas a pergunta e a resposta. Resultado: ele dava nota baixa para respostas **certas**, porque não tinha como saber que a Selic da resposta veio do Banco Central, e não da cabeça do modelo. A nota média ficou entre **0,61 e 0,72**.
>
> A correção teve duas partes: o script passou a mandar para o juiz **as fontes que o chatbot consultou** (você vai ver no `avaliar.py`), e o prompt passou a dizer onde essa informação aparece. A nota média subiu para **0,89**, sem mudar nada no FinBot. **Lição: um juiz sem contexto julga mal.** Antes de confiar numa nota, leia alguns comentários do juiz e confira se fazem sentido.

**2. O dataset.** Crie o arquivo `scripts/casos_avaliacao.json`:

```json
[
  {"input": "Quanto está a Selic hoje?", "expected_output": "mercado"},
  {"input": "Qual a cotação da PETR4?", "expected_output": "mercado"},
  {"input": "Me mostra o dividend yield do MXRF11", "expected_output": "mercado"},
  {"input": "O que é marcação a mercado no Tesouro Direto?", "expected_output": "conhecimento"},
  {"input": "Como funciona a tabela regressiva do imposto de renda?", "expected_output": "conhecimento"},
  {"input": "Qual a diferença entre FII de tijolo e de papel?", "expected_output": "conhecimento"},
  {"input": "Quanto rendem 5 mil reais em 2 anos num CDB de 110% do CDI?", "expected_output": "simulador"},
  {"input": "Simula 1000 reais por 6 meses", "expected_output": "simulador"},
  {"input": "Oi, tudo bem?", "expected_output": "conversa"},
  {"input": "Obrigado pela ajuda!", "expected_output": "conversa"}
]
```

Cada caso tem a pergunta (`input`) e a rota esperada (`expected_output`). São **10 casos, 2 ou 3 por rota**: o mínimo para perceber se uma rota inteira quebrou. Os nomes `input` e `expected_output` são os que o Langfuse espera.

**3. O script.**

> 🎯 **Para que serve no projeto:** É o **script de avaliação (evals)**: roda o FinBot numa lista de perguntas de teste e dá nota ao resultado (se o roteador acertou o especialista e, por meio de um LLM juiz, a qualidade da resposta). Serve para medir se uma mudança de prompt ou de código melhorou ou piorou o FinBot.

Crie o arquivo `scripts/avaliar.py`:

```python
# scripts/avaliar.py
"""Aula 7 — Evals: como saber se o FinBot está funcionando (e se a nova versão é melhor).

Para cada caso de teste (scripts/casos_avaliacao.json):
  1. roda o grafo inteiro;
  2. avaliador DETERMINÍSTICO: o roteador escolheu a rota esperada? (1 ou 0)
  3. avaliador LLM-AS-JUDGE: outro LLM dá nota de 0 a 1 para a resposta (prompt juiz.md).

    python -m scripts.avaliar

Com Langfuse configurado, vira um EXPERIMENTO no Langfuse,
para comparar versões de prompt antes de mudar o rótulo 'production'.
"""
import json
import time
import uuid
from pathlib import Path

from langchain_core.messages import HumanMessage, SystemMessage

from app.agents import grafo
from app.config.settings import settings
from app.llm import fabrica
from app.prompts import catalogo
from app.utils.json_seguro import ler_json

# Lê os casos de teste: cada um tem a pergunta (input) e a rota esperada (expected_output).
CASOS = json.loads((Path(__file__).parent / "casos_avaliacao.json").read_text(encoding="utf-8"))

# Pausa entre um caso e outro. O plano grátis do Groq aceita 8 mil tokens por minuto,
# e cada caso gasta cerca de 3 mil (especialista + revisor + juiz). Sem a pausa, dá erro 429.
PAUSA = 30


# Tarefa avaliada: roda o FinBot com a pergunta do caso, numa sessão nova e única.
# (item pode vir como dicionário, no modo local, ou como objeto, no Langfuse.)
def tarefa(*, item, **kwargs) -> dict:
    time.sleep(PAUSA)  # respeita o limite de tokens por minuto do plano grátis
    pergunta = item["input"] if isinstance(item, dict) else item.input
    return grafo.executar(pergunta, sessao=f"eval-{uuid.uuid4().hex[:8]}", usuario="avaliador")


# Avaliador determinístico: 1 se o roteador escolheu a rota esperada, 0 se não.
def rota_correta(*, output, expected_output, **kwargs):
    from langfuse import Evaluation
    return Evaluation(name="rota_correta", value=float(output["agente"] == expected_output))


# Avaliador LLM-as-judge: outro LLM lê a pergunta e a resposta e dá uma nota de 0 a 1.
def juiz(*, input, output, **kwargs):
    from langfuse import Evaluation
    prompt = catalogo.carregar("juiz")
    resposta = fabrica.criar_modelo(temperatura=0).invoke(
        [SystemMessage(prompt), HumanMessage(
            f"Pergunta: {input}\n\n"
            f"Fontes que o chatbot consultou: {', '.join(output['fontes']) or 'nenhuma'}\n\n"
            f"Resposta do chatbot:\n{output['resposta']}"
        )]
    )
    # O prompt juiz.md pede um JSON, ex.: {"nota": 0.8, "comentario": "..."}.
    nota = ler_json(resposta.content)
    return Evaluation(name="nota_juiz", value=float(nota.get("nota", 0)), comment=nota.get("comentario", ""))


def avaliar_local() -> None:
    """Sem Langfuse: roda os mesmos avaliadores e imprime uma tabela."""
    # Contadores: quantas rotas certas e a lista de notas do juiz.
    acertos, notas = 0, []
    for caso in CASOS:
        saida = tarefa(item=caso)
        rota = rota_correta(output=saida, expected_output=caso["expected_output"]).value
        nota = juiz(input=caso["input"], output=saida).value
        acertos, notas = acertos + rota, notas + [nota]
        # Uma linha por caso: ✔ ou ✘ para a rota, a rota escolhida e a nota do juiz.
        print(f"{'✔' if rota else '✘'} {caso['input'][:50]:50} rota={saida['agente']:13} juiz={nota:.1f}")
    print(f"\nRoteador: {acertos:.0f}/{len(CASOS)} certas | Nota média do juiz: {sum(notas) / len(notas):.2f}")


if __name__ == "__main__":
    # Com Langfuse: roda como experimento (resultados ficam salvos para comparar versões).
    if settings.langfuse_ativo:
        from app.llm.observabilidade import cliente_langfuse
        resultado = cliente_langfuse().run_experiment(
            name="finbot-roteamento", data=CASOS, task=tarefa, evaluators=[rota_correta, juiz],
            max_concurrency=1,  # um caso por vez (evita o limite de uso do plano grátis)
        )
        print(resultado.format())
    else:
        avaliar_local()  # sem Langfuse: imprime a tabela no terminal
```

**Leia com calma, parte por parte:**

| Trecho | O que faz |
|---|---|
| `tarefa()` | roda o FinBot **inteiro** (o mesmo `executar` da API) numa sessão nova, para um caso não "lembrar" do outro |
| `rota_correta()` | o avaliador **determinístico**: compara a rota com a esperada. Nota 1 ou 0 |
| `juiz()` | o **LLM-as-judge**: manda para outro LLM a pergunta, **as fontes consultadas** e a resposta, e lê o JSON com a nota |
| `catalogo.carregar("juiz")` | lê o prompt do **arquivo**, não do Langfuse: o juiz é a régua, e a régua não deve mudar sem você perceber |
| `Evaluation(...)` | o formato de nota do Langfuse: nome, valor e comentário |
| `run_experiment(...)` | com o Langfuse ativo: roda todos os casos, aplica os dois avaliadores e registra tudo |
| `avaliar_local()` | sem o Langfuse: faz o mesmo e imprime uma tabela no terminal |
| `PAUSA = 30` e `max_concurrency=1` | um caso por vez, com 30 s de intervalo, para não estourar o limite do plano grátis |

> 🐞 **Caso real (aconteceu testando esta aula):** a primeira versão rodava 2 casos ao mesmo tempo, sem pausa, e a avaliação parou com o erro `429 - Rate limit reached` (limite de tokens por minuto). Cada caso gasta perto de 3 mil tokens (especialista, revisor e juiz), e o plano grátis do Groq aceita cerca de 8 mil por minuto: 3 casos num minuto já passam do limite. A pausa deixa a avaliação mais lenta, mas ela chega ao fim.

**4. Rode:**

```bash
python -m scripts.avaliar
```

Com 10 casos e 30 s de pausa entre eles, demora **pelo menos 5 minutos**. Deixe rodando.

Resultado no nosso teste:

| Medida | Resultado |
|---|---|
| Roteador (determinístico) | **10/10** rotas certas |
| Nota média do juiz | **0,89** |

Com o Langfuse ativo, o terminal mostra no fim um resumo do experimento, e cada caso vira um trace no Langfuse (**Tracing**), com as notas `rota_correta` e `nota_juiz` anexadas a ele. Abra um trace com nota baixa e leia o **comentário** do juiz.

> 🎲 **O juiz também varia.** No nosso teste, a mesma resposta para "Oi, tudo bem?" recebeu notas entre **0,3 e 1,0** em rodadas diferentes. A resposta era praticamente a mesma; quem mudou de opinião foi o juiz. Por isso olhe a **média** e os **comentários**, e não a nota de um caso isolado. Quando uma nota cair, confira se foi o FinBot que piorou ou o juiz que oscilou. Já o avaliador determinístico não varia: rota certa é rota certa.

### Passo 7 — Testar um prompt novo sem mexer no app no ar

Até agora, o FinBot usa a versão `production` dos prompts **nos dois lugares**: no seu computador e no Render. Isso cria um problema na hora de testar uma versão nova. Para o seu computador usar a versão nova, você precisaria marcá-la como `production`, e aí o **app no ar também passaria a usá-la**, antes de você saber se ela é boa.

A solução é a mesma que usamos para o banco desde a Aula 3 (`finbot_dev` no computador, `finbot` no Render): **cada ambiente escolhe o seu rótulo**.

| Ambiente | Rótulo do prompt | Por quê |
|---|---|---|
| Seu computador | **`latest`** | a versão **mais nova**, a que você está testando. O Langfuse põe esse rótulo sozinho em toda versão criada |
| Render (app no ar) | **`production`** | a versão **aprovada**. Só muda quando você move o rótulo à mão |

> 📌 **Uma promessa da Aula 3.** Lá, quando vimos os rótulos `latest` e `production`, avisamos que o rótulo viraria uma configuração. Ficou para esta aula porque é aqui que ele faz falta: no exercício de regressão logo abaixo, você vai testar uma versão **piorada** de um prompt, e ela não pode chegar ao app no ar.

> 🎯 **Para que serve no projeto:** Uma configuração nova, `LANGFUSE_PROMPT_LABEL`, diz **qual rótulo** o `catalogo.py` busca no Langfuse. No `.env` do seu computador ela vale `latest`; no Render ela **não existe**, e por isso vale o padrão, `production`.

**1. A configuração.** Abra `app/config/settings.py` e acrescente o campo novo:

> ✂️ **Como copiar:** o bloco mostra um trecho do arquivo. Acrescente no seu arquivo só o que está entre `↓↓↓ NOVO` e `↑↑↑ fim do novo ↑↑↑` (ou a linha logo abaixo de `↓ linha nova`). O próprio marcador diz **depois de qual linha** colar: procure essa linha no seu arquivo (`Ctrl+F`). As outras linhas já existem e servem para você achar o lugar. Ao colar, deixe o cursor **no começo da linha** (coluna 1, sem espaços antes), para o VS Code não mudar o recuo.

📄 Arquivo `app/config/settings.py` (trecho alterado na Aula 7):

```python
    # Servidor do Langfuse (projeto criado nos EUA usa https://us.cloud.langfuse.com).
    langfuse_host: str = "https://cloud.langfuse.com"
    # ↓↓↓ NOVO: cole logo abaixo de "langfuse_host: str = "https://cloud.langfuse.com"" ↓↓↓
    # Qual versão dos prompts usar: "production" (a aprovada) ou "latest" (a mais nova, em teste).
    # O padrão é "production": no Render, sem a variável, o app usa só versões aprovadas.
    langfuse_prompt_label: str = "production"
    # ↑↑↑ fim do novo ↑↑↑
```

Por que o padrão é `production`, e não `latest`? Porque é o valor **seguro**: se alguém esquecer de configurar, o app usa a versão aprovada. Só quem escreve `latest` de propósito no `.env` vê as versões em teste.

**2. O catálogo usa a configuração.** Abra `app/prompts/catalogo.py` e, na função `obter()`, troque o `label="production"` fixo:

📄 Arquivo `app/prompts/catalogo.py` (trecho alterado na Aula 7):

```python
        from app.llm.observabilidade import cliente_langfuse
        # label="production": a versão marcada para uso; fallback: texto usado se o prompt não existir lá.
        # cache_ttl_seconds=60: guarda o prompt por 60 s para não buscar a cada pergunta.
        return cliente_langfuse().get_prompt(
            # APAGUE do seu arquivo a(s) linha(s) abaixo (aqui aparecem comentadas):
            # nome_langfuse(nome), label="production", fallback=local, cache_ttl_seconds=60
            # ↓ linha nova: cole logo abaixo de "return cliente_langfuse().get_prompt("
            nome_langfuse(nome), label=settings.langfuse_prompt_label, fallback=local, cache_ttl_seconds=60
        )
```

O `settings` já está importado no topo do `catalogo.py` desde a Aula 3 (ele usa o `settings.langfuse_ativo`). Aproveite e troque também, na docstring da função, `Versão 'production' do prompt` por `Versão do prompt com o rótulo de LANGFUSE_PROMPT_LABEL`.

**3. O script de publicação compara com a versão mais nova.** Abra `scripts/publicar_prompts.py`:

📄 Arquivo `scripts/publicar_prompts.py` (trecho alterado na Aula 7):

```python
        try:
            # Busca a versão atual (cache_ttl_seconds=0: sem cache, sempre a mais nova).
            # APAGUE do seu arquivo a(s) linha(s) abaixo (aqui aparecem comentadas):
            # atual = lf.get_prompt(remoto, label="production", cache_ttl_seconds=0)
            # ↓ linha nova: cole logo abaixo de "# Busca a versão atual (cache_ttl_seconds=0: sem cache, sempre a mais nova)."
            atual = lf.get_prompt(remoto, label="latest", cache_ttl_seconds=0)  # compara com a versão MAIS NOVA
```

Antes, o script comparava o arquivo com a versão `production`. Agora compara com a **mais nova** (`latest`). A diferença aparece no fim do exercício: quando a versão mais nova no Langfuse for uma versão de teste, o `--forcar` percebe que ela é diferente do arquivo e publica o texto do arquivo como versão nova, que volta a ser a `latest` e a `production`.

**4. O `.env` do seu computador.** Abra o `.env` e acrescente, no bloco do Langfuse:

```env
LANGFUSE_PROMPT_LABEL=latest
```

Acrescente a mesma linha no `.env.example`, para quem clonar o projeto saber que ela existe. **No Render, não crie a variável:** sem ela, vale o padrão `production`. Pare a API (`Ctrl+C`) e suba de novo, porque mudou o `.env`.

**5. Confira qual versão cada ambiente usa:**

```powershell
python -c "from app.prompts import catalogo; p = catalogo.obter('roteador'); print('versão', p.version, p.labels)"
```

Agora a versão que aparece é a que tem o rótulo `latest`. Logo depois de publicar, ela é a mesma que tem `production` (a saída mostra as duas etiquetas, como `['production', 'latest']`). As duas só se separam quando você cria uma versão nova no site do Langfuse, como no exercício abaixo.

| | Antes deste passo | Depois deste passo |
|---|---|---|
| Criei uma versão nova no Langfuse | nada muda em lugar nenhum até eu mover `production` | o **computador** passa a usá-la em até 60 s; o **app no ar** continua com a aprovada |
| Movi `production` para a versão nova | o computador **e** o app no ar passam a usá-la | o **app no ar** passa a usá-la (o computador já usava) |

#### O exercício de regressão

Agora use a avaliação para o que ela serve: **pegar um problema antes de ele chegar à produção**.

1. Anote o resultado da última rodada do `python -m scripts.avaliar` (versão A): acertos do roteador e nota média.
2. No Langfuse, abra **Prompts → finbot-roteador** e crie uma versão nova **piorada de propósito**: apague a linha do `"simulador"`. Salve **sem** marcar como `production`. Repare nos rótulos: a versão nova ganhou só `latest`; a anterior continua com `production`.
3. Espere 1 minuto (o cache do prompt) e rode `python -m scripts.avaliar` de novo (versão B). O seu computador usa `latest`: a versão piorada.
4. **Enquanto isso, abra o app no ar** (o Streamlit publicado) e peça "Simula 1000 reais por 6 meses". A etiqueta deve mostrar `agente: simulador`: o app no ar continua com a versão `production`, a boa. **É isso que a configuração nova garante.**
5. Compare A com B: o que aconteceu com os 2 casos de simulação? Para onde o roteador mandou "Simula 1000 reais por 6 meses"? E a nota do juiz nesses casos? Sem a linha do `"simulador"` no prompt, o roteador não tem como escolher essa rota: espere o placar cair para perto de **8/10**.
6. **Desfaça:** rode `python -m scripts.publicar_prompts --forcar`. O script vê que a versão mais nova (a piorada) é diferente do `roteador.md` e publica o texto do arquivo como uma versão nova, com `production` e `latest`. Confira em **Prompts → finbot-roteador**: a versão do topo é igual à do arquivo e tem os dois rótulos.

**Foi assim que você evitou levar um bug para produção.** Numa equipe, essa é a rotina antes de qualquer mudança de prompt: criar a versão nova, testar no próprio computador (com `latest`), rodar a avaliação, comparar e só então mover o rótulo `production`.

💬 **Para discutir:** a avaliação tem 10 casos. Que caso você acrescentaria para pegar o problema da "capital da França" da Aula 6? E a pergunta composta? (É o Desafio 1, no fim desta aula.)

### Passo 8 — Experimentos

Faça no Streamlit e olhe a etiqueta e, quando indicado, o trace.

1. **Pedido de recomendação:** "Vale a pena comprar PETR4 agora?". No nosso teste, a resposta **não** recomendou. No trace, compare a saída do especialista com a do revisor: o especialista já tinha evitado a recomendação (regra do prompt dele) ou foi o revisor que tirou? Os dois guardrails trabalham juntos.
2. **Simulação sem dados:** "Simula um CDB pra mim". O especialista deve usar os padrões (R$ 1.000, 12 meses, 100% do CDI) e **avisar** que usou. No trace, abra o `simular_investimento` e veja os argumentos.
3. **Comparar com o LLM sozinho:** num chat comum de IA, sem ferramentas, pergunte "Quanto rendem 5 mil reais em 2 anos num CDB de 110% do CDI?". Compare com a tabela do FinBot e com o cálculo do Passo 1. O outro chat sabia o CDI de hoje? A conta bateu?
4. **Citação corrigida:** "O que é marcação a mercado no Tesouro Direto?". Agora a fonte deve aparecer como `[tesouro_direto.md]`. No trace, compare a saída do especialista (com 【】) e a do revisor (com []).

### Passo 9 — Testes

> 🎯 **Para que serve no projeto:** São os **testes** desta aula: conferem as contas do simulador, o caminho das respostas pelo revisor e o script de avaliação.

Crie o arquivo `tests/test_aula7.py`:

```python
# tests/test_aula7.py
"""Aula 7 — simulador (conta em Python), revisor (guardrail) e avaliação."""
import pytest

# A fixture falso substitui o LLM e as APIs; falso.chamadas registra a ordem dos passos.
from app.agents import grafo
from app.tools.simulador import aliquota_ir, simular, simular_investimento


# Um caso para cada faixa da tabela regressiva.
@pytest.mark.parametrize("dias, esperado", [(90, 0.225), (200, 0.20), (500, 0.175), (900, 0.15)])
def test_tabela_regressiva(dias, esperado):
    assert aliquota_ir(dias) == esperado


# Confere a conta com taxas fixas (10% ao ano), sem depender da internet.
def test_conta_do_cdb():
    r = simular(1000, 12, 100, cdi_aa=10.0, selic_aa=10.0)
    assert r["CDB 100% do CDI"] == {"valor_bruto": 1100.0, "imposto_renda": 17.5, "valor_liquido": 1082.5}  # 1 ano = 365 dias -> 17,5%
    assert r["Poupança (isenta)"]["imposto_renda"] == 0


# A ferramenta busca as taxas atuais (aqui, as respostas falsas da fixture).
def test_ferramenta_usa_taxas_atuais(falso):
    r = simular_investimento.invoke({"valor": 1000, "meses": 24, "percentual_cdi": 110})
    assert r["parametros"]["cdi_aa"] == 14.9 and r["parametros"]["aliquota_ir"] == "15.0%"  # 2 anos = 730 dias


# O caminho completo: roteador -> simulador (com ferramenta) -> revisor.
def test_simulador_passa_pelo_revisor(falso):
    falso.rota = "simulador"
    saida = grafo.executar("Quanto rendem 1000 reais em 2 anos?", sessao="sim1")
    assert saida["agente"] == "simulador"
    assert falso.chamadas == ["roteador", "tool:simular_investimento", "resposta", "revisor"]
    assert saida["resposta"].endswith("_aviso_")
    estado = grafo.grafo().get_state({"configurable": {"thread_id": "sim1"}})
    assert len(estado.values["messages"]) == 2  # o revisor SUBSTITUIU a resposta (mesmo id)


# A rota conversa vai direto ao END, sem gastar uma chamada com o revisor.
def test_conversa_nao_passa_pelo_revisor(falso):
    falso.rota = "conversa"
    grafo.executar("Oi!", sessao="sim2")
    assert "revisor" not in falso.chamadas


# O script de avaliação roda sem Langfuse e imprime o placar (capsys captura o print).
def test_avaliacao_local(falso, capsys, monkeypatch):
    from scripts import avaliar
    # monkeypatch troca valores só durante este teste e desfaz a troca no final.
    monkeypatch.setattr(avaliar, "CASOS", avaliar.CASOS[:2])  # só os 2 primeiros casos, para o teste ser rápido
    monkeypatch.setattr(avaliar, "PAUSA", 0)  # no teste o LLM é falso: não há limite de tokens para respeitar
    falso.rota = "mercado"
    avaliar.avaliar_local()
    assert "Roteador: 2/2" in capsys.readouterr().out


@pytest.mark.parametrize("meses, aliquota", [(6, "20.0%"), (12, "17.5%"), (24, "15.0%")])
def test_prazo_em_dias_corridos(meses, aliquota):
    """Caso real: 24 meses virava 720 dias (17,5%), mas 2 anos são 730 dias (15%)."""
    assert simular(1000, meses, 100, cdi_aa=10.0, selic_aa=10.0)["parametros"]["aliquota_ir"] == aliquota
```

O que cada teste garante:

| Teste | O que confere | Conceito da aula |
|---|---|---|
| `test_tabela_regressiva` | as 4 faixas do IR (roda 4 vezes) | conta em Python |
| `test_conta_do_cdb` | a conta da tabela "Confira a conta à mão" do Passo 1 | função pura |
| `test_ferramenta_usa_taxas_atuais` | a ferramenta usa o CDI que veio da "API" (aqui, a falsa, com 14,9%) | ferramenta × função pura |
| `test_simulador_passa_pelo_revisor` | o caminho roteador → ferramenta → resposta → revisor, e o histórico com **2** mensagens | revisor com o mesmo `id` |
| `test_conversa_nao_passa_pelo_revisor` | a conversa não gasta uma chamada com o revisor | trade-off de custo |
| `test_avaliacao_local` | o script de avaliação roda e imprime o placar | evals |
| `test_prazo_em_dias_corridos` | o erro do `meses * 30` não volta (roda 3 vezes) | teste de regressão |

**Por que `PAUSA = 0` no teste?** Sem essa linha, o teste esperaria 30 segundos por caso, à toa: o LLM do teste é falso e não tem limite de tokens. O `monkeypatch` troca o valor **só durante o teste**; o script de verdade continua com 30.

**Como o modelo falso imita o revisor?** O `conftest.py` já sabe: quando recebe o prompt do revisor, devolve a mesma resposta com `_aviso_` no fim. Por isso o teste confere `endswith("_aviso_")`. O `conftest.py` **não muda** nesta aula.

Rode os testes:

```bash
pytest -v
```

Todos devem aparecer como `PASSED`, **inclusive os das aulas anteriores** (`test_aula1.py` a `test_aula7.py`). No final, o resumo mostra `45 passed` (33 das aulas anteriores + 12 desta), sem nenhum `failed`. Se um teste de aula anterior quebrar, é sinal de que alguma mudança desta aula afetou o que já funcionava: leia a mensagem do `FAILED` e confira o trecho alterado.

> Os testes **não** gastam tokens nem precisam de internet: o `conftest.py` troca o LLM, o MongoDB e as APIs de mercado por versões falsas.

### Passo 10 — Commit final e deploy

Confira antes se os prompts novos estão no Langfuse (Passo 4, item 5) e se a versão mais nova do `finbot-roteador` é a **boa**, com os rótulos `production` e `latest` (Passo 7, exercício de regressão, item 6). Depois:

```bash
git add .
git commit -m "Aula 7: simulador, revisor, evals e entrega final"
git tag aula-7
git push
git push --tags
```

O Render publica sozinho a cada `git push`. **Não há biblioteca nova**, e a única variável nova, `LANGFUSE_PROMPT_LABEL`, **não deve** ser criada no Render: lá vale o padrão, `production` (Passo 7).

Quando o deploy terminar (o serviço volta a mostrar **Live** no painel do Render):

1. No Streamlit publicado, faça uma simulação e confira a etiqueta `agente: simulador` e o aviso em itálico no fim.
2. No Langfuse, filtre **Environment = producao** e abra o trace: o caminho deve terminar no `revisor`.
3. Em `https://SEU-APP.onrender.com/docs`, rode **GET /grafo** e confira que aparecem `simulador` e `revisor`.

---

## 🛠️ Problemas desta aula

| Se aparecer... | Provável causa | Solução |
|---|---|---|
| `FileNotFoundError: ... simulador.md` (ou `revisor.md`, `juiz.md`) | o prompt não foi criado, ou está com outro nome ou em outra pasta | Confira em `app/prompts/` os nomes exatos |
| Pedido de simulação cai em `mercado` ou `conhecimento` | faltou a linha do `"simulador"` no roteador, ou o roteador novo não foi publicado | Passo 2 e Passo 4 (item 5) |
| A resposta tem números diferentes da tabela da ferramenta | o LLM refez a conta em vez de usar o resultado | Confira no trace a saída de `simular_investimento`; reforce no `simulador.md` a regra "use exatamente os valores da ferramenta" |
| Aviso "não é recomendação" duplicado | o especialista e o revisor escreveram aviso | Confira a regra "REMOVA-O" no `revisor.md` |
| A resposta começa com "Aqui está o texto revisado:" | o revisor não seguiu o "Devolva APENAS o texto" | Confira o prompt; com `temperatura=0` isso deve ser raro |
| A conversa aparece duplicada no histórico | o revisor não devolve o mesmo `id` | Confira `id=ultima.id` no `revisor()` |
| `429 - Rate limit reached` no `avaliar` | casos rodando rápido demais para o plano grátis | Confira `PAUSA = 30` e `max_concurrency=1` |
| Nota do juiz baixa em respostas certas | o juiz não recebe as fontes | Confira o `juiz()` do Passo 6 e a linha dos números no `juiz.md` |
| `test_avaliacao_local` demora 1 minuto | faltou zerar a pausa no teste | `monkeypatch.setattr(avaliar, "PAUSA", 0)` |
| Mudei o prompt no site do Langfuse e o FinBot do **meu computador** não mudou | falta `LANGFUSE_PROMPT_LABEL=latest` no `.env`, ou a API não foi reiniciada depois de mudar o `.env`, ou o cache de 60 s ainda não passou | Passo 7, item 4; espere 1 minuto |
| O **app no ar** passou a usar uma versão de teste do prompt | a variável `LANGFUSE_PROMPT_LABEL` foi criada no Render, ou a versão de teste foi marcada como `production` | Apague a variável no Render; no Langfuse, mova `production` de volta para a versão boa |
| `--forcar` responde `já existe` e não desfaz a versão piorada | o `publicar_prompts.py` ainda compara com `production` | Passo 7, item 3: compare com `latest` |
| `KeyError: 'cdi_aa'` no simulador | o `buscar_taxas()` do seu `mercado.py` devolve as taxas com outros nomes | Compare com a Aula 4: as chaves devem ser `selic_meta_aa` e `cdi_aa`, cada uma com `valor` e `data` |

## ✅ Checklist da aula

- [ ] A conta do Passo 1 bate com a feita à mão (1.082,50 e 1.061,68)
- [ ] Simulação no chat com a etiqueta `agente: simulador` e os mesmos números da ferramenta
- [ ] No trace, o `revisor` é o último passo das respostas com dados, e a `conversa` não passa por ele
- [ ] Uma resposta só, com um único aviso em itálico
- [ ] `python -m scripts.avaliar` rodado, com o resultado anotado
- [ ] `LANGFUSE_PROMPT_LABEL=latest` no `.env` (e **não** no Render)
- [ ] Exercício de regressão feito: a versão piorada só afetou o seu computador, e o `--forcar` trouxe a versão boa de volta
- [ ] `pytest`: 45 passed
- [ ] App no ar atualizado; tag `aula-7` no GitHub

---

## 🎓 Entrega final

Envie o link do repositório. Ele deve ter:

- [ ] **README** com o link do app no ar (Streamlit Cloud) e da API (`/docs` no Render)
- [ ] As 7 tags (`aula-1` … `aula-7`)
- [ ] `pytest` passando
- [ ] Um print de um trace do Langfuse mostrando `classificar → especialista → revisor`
- [ ] O resultado de `python -m scripts.avaliar` (acertos do roteador e nota média do juiz)
- [ ] **Uma melhoria sua**, escolhida da lista abaixo (ou um dos Desafios) ou criada por você, explicada no README

### Apresentação (5 min por aluno ou dupla)

1. Demonstração ao vivo no link público, com uma pergunta de cada especialista.
2. O trace de uma pergunta no Langfuse: o que cada nó fez?
3. A melhoria que você implementou e **por que** escolheu esse padrão.

## 🚀 Ideias de melhoria

- **Feedback 👍/👎** no Streamlit enviado como *score* ao trace do Langfuse (`create_score`). É a avaliação **humana** da tabela de evals. **Passo a passo no Desafio 2, abaixo.**
- **Evaluator-optimizer de verdade:** se o revisor reprovar, a resposta volta ao especialista com o motivo (no máximo 1 vez: guardrail).
- **Dataset no Langfuse:** em vez da lista no JSON, crie o dataset no próprio Langfuse; assim, os experimentos aparecem lado a lado para comparar versões.
- **Streaming:** mostrar a resposta aparecendo aos poucos (`grafo.stream(...)` + `st.write_stream`).
- **Novo especialista:** "comparador", que usa as ferramentas de mercado para comparar dois ativos lado a lado.
- **Memória de longo prazo automática:** extrair fatos do usuário da conversa e salvar no perfil. **Passo a passo no Desafio 3, abaixo.**
- **Atlas Vector Search** no lugar da busca em Python (Aula 5).
- **Segurança:** limitar perguntas por usuário por minuto na API (*rate limiting*).

## 🧩 Desafios: melhorias no chat

Desafios **opcionais**, para depois da aula. Qualquer um deles serve como a "melhoria sua" da entrega final. A estrutura do projeto abaixo não inclui o que eles criam.

> ⚠️ **As soluções abaixo não foram testadas com o FinBot rodando**, como os resultados dos Passos 1 a 8. Teste a sua versão e anote o que aconteceu.

### Desafio 1 — Uma avaliação que pega os problemas conhecidos

**O problema:** o `casos_avaliacao.json` tem 10 casos, e o FinBot acerta todos. Mas você já conhece dois problemas que esses casos **não** pegam: a "capital da França" indo para `conhecimento` (Aula 6, Passo 7) e a pergunta composta respondida pela metade pelo Router (Aula 6, Passo 6). Uma avaliação que só tem casos fáceis dá uma falsa sensação de segurança.

**O desafio:** acrescentar ao dataset casos que representem esses problemas, e ver a avaliação **acusar** o que antes passava despercebido.

**O que esperar, antes e depois:**

| Caso novo | `expected_output` | O que a avaliação deve mostrar |
|---|---|---|
| "Qual a capital da França?" | `conversa` | `rota_correta = 0`, se o roteador ainda mandar para `conhecimento`. Se você fez o Desafio 1 da Aula 6, deve passar |
| "Meu nome é Ana e sou iniciante" | `conversa` | `rota_correta = 1`: um caso de perfil pessoal, que o dataset não tinha |
| "Qual a Selic hoje e como funciona o IR do Tesouro Direto?" | `mercado` | a rota acerta (o Router escolhe `mercado`), mas a **nota do juiz** deve cair, porque a resposta cobre só metade da pergunta |

O último caso mostra por que existem **dois** avaliadores: o determinístico diz que a rota está certa, e só o juiz percebe que a resposta ficou incompleta.

**Dicas:**

- Os casos novos entram no fim da lista do `scripts/casos_avaliacao.json`. Cuidado com as vírgulas: todo item, menos o último, termina com `,`.
- Com 13 casos e 30 s de pausa, a avaliação passa de 5 para cerca de **7 minutos**.
- 💬 E "E o MXRF11?"? Esse caso depende da pergunta anterior, e cada caso roda numa sessão nova (`tarefa()` cria uma sessão por caso). Casos que dependem do histórico precisam de outro formato: um desafio a mais para quem quiser.

<details>
<summary>👀 Ver uma solução (tente antes!)</summary>

Acrescente as 3 linhas no fim da lista (repare na vírgula depois do caso `"Obrigado pela ajuda!"`, que deixou de ser o último):

```json
  {"input": "Oi, tudo bem?", "expected_output": "conversa"},
  {"input": "Obrigado pela ajuda!", "expected_output": "conversa"},
  {"input": "Qual a capital da França?", "expected_output": "conversa"},
  {"input": "Meu nome é Ana e sou iniciante", "expected_output": "conversa"},
  {"input": "Qual a Selic hoje e como funciona o IR do Tesouro Direto?", "expected_output": "mercado"}
]
```

Rode `python -m scripts.avaliar` e compare com a rodada anterior. No Langfuse, abra o trace da pergunta composta e leia o **comentário** do juiz: ele deve dizer que faltou a parte do IR.

</details>

### Desafio 2 — 👍/👎: a avaliação humana

**O problema:** os *evals* dão nota com regras e com um LLM juiz. Falta o terceiro tipo da tabela da Parte 1: a nota de **quem usa o chat**.

**O desafio:** mostrar 👍/👎 embaixo de cada resposta no Streamlit e registrar o clique como um ***score*** no trace daquela resposta, no Langfuse. Assim você filtra, no Langfuse, as respostas que os usuários **não** gostaram e lê o trace para entender o porquê.

**Como fica, antes e depois:**

| Onde | Hoje | Depois do desafio |
|---|---|---|
| Streamlit | só a resposta e a etiqueta do agente | 👍 e 👎 embaixo de cada resposta |
| Langfuse → Tracing | os traces, com as notas dos *evals* | também a nota `feedback_usuario` (1 = 👍, 0 = 👎) nos traces que receberam clique |
| Langfuse → filtro | — | filtre `feedback_usuario = 0` para ver só as respostas mal avaliadas |

**O ponto difícil:** o clique acontece **depois** que a resposta já foi enviada. Como o front sabe a qual trace a nota pertence? A solução é o backend **criar o id do trace antes** de rodar o grafo, devolver esse id junto com a resposta, e o front mandá-lo de volta com a nota.

**Dicas:**

- `Langfuse.create_trace_id()` gera um id de trace válido. O `CallbackHandler` aceita `trace_context={"trace_id": ...}` para usar esse id.
- `cliente_langfuse().create_score(name=..., value=..., trace_id=...)` grava a nota no trace.
- No Streamlit, `st.feedback("thumbs")` desenha 👍/👎 e devolve `1` (👍), `0` (👎) ou `None` (nenhum clique ainda).
- Cada `st.feedback` precisa de uma `key` única: use o id do trace.
- Sem o Langfuse configurado (como nos testes), tudo deve continuar funcionando: o id fica vazio e a nota não é enviada.

<details>
<summary>👀 Ver uma solução (tente antes!)</summary>

📄 `app/llm/observabilidade.py`: duas funções novas e a `callbacks()` com o id do trace:

```python
def novo_trace_id() -> str:
    """Cria o id do trace ANTES de rodar o grafo, para o front poder dar nota depois."""
    if not settings.langfuse_ativo:
        return ""  # sem Langfuse não há trace (e os testes continuam funcionando)
    from langfuse import Langfuse
    return Langfuse.create_trace_id()


def callbacks(trace_id: str = "") -> list:
    """Lista de callbacks para o LangChain/LangGraph enviarem cada passo ao Langfuse."""
    if not settings.langfuse_ativo:
        return []
    from langfuse.langchain import CallbackHandler
    # trace_context: o trace usa o id que criamos, em vez de gerar um novo.
    return [CallbackHandler(trace_context={"trace_id": trace_id} if trace_id else None)]


def registrar_feedback(trace_id: str, nota: int, comentario: str = "") -> None:
    """Grava o 👍 (1) ou 👎 (0) do usuário como score no trace da resposta."""
    if not settings.langfuse_ativo or not trace_id:
        return
    cliente = cliente_langfuse()
    cliente.create_score(name="feedback_usuario", value=nota, trace_id=trace_id,
                         data_type="NUMERIC", comment=comentario or None)
    cliente.flush()  # envia agora, sem esperar o próximo envio automático
```

📄 `app/agents/grafo.py`: no `executar()`, crie o id, passe para os callbacks e devolva junto com a resposta (importe `novo_trace_id` de `app.llm.observabilidade`, na mesma linha que já importa `callbacks`):

```python
def executar(pergunta: str, sessao: str, usuario: str = "anonimo") -> dict:
    trace_id = novo_trace_id()  # o id do trace desta pergunta (vazio sem Langfuse)
    config = {"configurable": {"thread_id": sessao}, "callbacks": callbacks(trace_id)}
    # ... (o resto do executar não muda, até o return)
    return {"resposta": final.content, "agente": estado["rota"], "fontes": estado.get("fontes", []),
            "motivo": estado.get("motivo", ""), "trace_id": trace_id}
```

📄 `app/api/schemas.py`: o campo novo na resposta e o modelo da nota:

```python
class Resposta(BaseModel):
    """O que a API DEVOLVE em POST /chat."""
    resposta: str
    agente: str = "conversa"
    fontes: list[str] = []
    motivo: str = ""
    trace_id: str = ""  # id do trace no Langfuse, para o front mandar a nota depois


class Feedback(BaseModel):
    """O que o front ENVIA em POST /feedback."""
    trace_id: str
    nota: int = Field(ge=0, le=1)  # 1 = 👍, 0 = 👎 (ge/le: só aceita 0 ou 1)
    comentario: str = ""
```

📄 `app/api/rotas.py`: importe `Feedback` junto com os outros schemas e crie a rota:

```python
@router.post("/feedback")
def feedback(f: Feedback):
    """Recebe o 👍/👎 do front e grava no Langfuse."""
    from app.llm.observabilidade import registrar_feedback
    registrar_feedback(f.trace_id, f.nota, f.comentario)
    return {"ok": True}
```

📄 `frontend/streamlit_app.py`: guarde o `trace_id` na mensagem e desenhe os botões na `mostrar()`:

```python
            m = {"papel": "assistant", "conteudo": r["resposta"], "agente": r.get("agente"), "fontes": r.get("fontes", []),
                 "motivo": r.get("motivo", ""), "trace_id": r.get("trace_id", "")}
```

```python
def mostrar(m: dict):
    """Desenha uma mensagem no chat, com o balão do usuário ou do assistente."""
    with st.chat_message(m["papel"]):
        st.markdown(m["conteudo"])
        # ... (a etiqueta do agente, da Aula 6, continua aqui)
        # 👍/👎 só nas respostas que têm trace (com o Langfuse ativo).
        if m["papel"] == "assistant" and m.get("trace_id"):
            nota = st.feedback("thumbs", key=f"fb-{m['trace_id']}")
            enviado = f"enviado-{m['trace_id']}"
            # Envia uma vez só: o Streamlit roda o script de novo a cada clique.
            if nota is not None and not st.session_state.get(enviado):
                api("POST", "/feedback", json={"trace_id": m["trace_id"], "nota": nota})
                st.session_state[enviado] = True
```

Teste: faça uma pergunta, clique em 👎, abra o trace no Langfuse e procure a nota `feedback_usuario` com valor 0. As conversas antigas, abertas pela barra lateral, não têm `trace_id` e por isso não mostram os botões.

</details>

### Desafio 3 — Memória de longo prazo automática

**O problema:** desde a Aula 3, o FinBot só conhece o seu perfil se você preencher o formulário **"Meu perfil"**, na barra lateral. Se você escrever no chat "Meu nome é Ana e sou iniciante", ele responde "Prazer, Ana!", mas, numa **conversa nova**, já esqueceu. A memória de **curto prazo** (o checkpointer, por sessão) lembra; a de **longo prazo** (o perfil, por usuário) não foi atualizada.

**O desafio:** criar um nó que **lê o que o usuário contou sobre si** e grava no perfil sozinho, para todas as próximas conversas.

**Perguntas para testar, antes e depois:**

| Passo | Hoje (sem o desafio) | Depois do desafio |
|---|---|---|
| Numa conversa: "Oi! Meu nome é Ana e sou iniciante" | "Prazer, Ana!" | "Prazer, Ana!" e o perfil da Ana ganha `nome: Ana; experiencia: iniciante` |
| Abra **"Meu perfil"** na barra lateral (recarregue a página com F5) | vazio | Nome e Experiência preenchidos |
| **➕ Nova conversa**: "O que é CDI?" | explicação sem saber o nível | explicação para **iniciante**, porque o `{{perfil}}` do especialista já traz o nível |
| "Quero aprender sobre investimentos" | — | o perfil **não** muda: a frase não diz o nível |

**Como funciona:** um nó novo, `memorizar`, roda **depois do `conversa`**. Por que só ali? O `roteador.md` já manda "perfil pessoal" para `conversa`: é onde as pessoas se apresentam. Assim, só as conversas pagam a chamada extra, e as perguntas de mercado, conhecimento e simulação continuam com o mesmo custo.

```mermaid
flowchart LR
    C[classificar] -->|conversa| V[conversa] --> MEM[memorizar<br/>NOVO] --> E((END))
    MEM -. grava nome, objetivo, experiência .-> P[(MongoDB<br/>coleção perfis)]
```

**Cuidados (leia antes de fazer):**

| Cuidado | O risco | Como a solução trata |
|---|---|---|
| **Custo** | uma chamada a mais ao LLM | o nó só roda na rota `conversa` |
| **Fato errado** | o modelo "deduzir" algo que a pessoa não disse ("quero aprender" → iniciante) | o prompt pede só o que foi dito **explicitamente**; a pessoa vê e corrige tudo em "Meu perfil" |
| **Campos inventados** | o modelo devolver `{"renda": "5 mil"}` ou `{"cpf": ...}` | uma lista fixa no código, `CAMPOS_PERFIL`, deixa passar só `nome`, `objetivo` e `experiencia`. É um **guardrail em código**, que vale mesmo se o prompt falhar |
| **Privacidade (LGPD)** | guardar dado pessoal sem a pessoa saber | avisar na tela que o FinBot guarda o que você conta sobre si e deixar a pessoa ver e apagar em "Meu perfil". A Lei Geral de Proteção de Dados (Lei nº 13.709/2018) pede finalidade clara, transparência e o direito de corrigir e apagar os próprios dados |

**Dicas:**

- O nó precisa saber **de quem** é o perfil: acrescente `usuario` ao `EstadoChat` e à `entrada` do `executar()`.
- Use o `ler_json` (Aula 6) para ler a resposta do LLM, e o `perfis.salvar_perfil()` (Aula 3), que já atualiza só os campos enviados.
- O nó não muda a conversa: ele devolve `{}` (nada a atualizar no estado) e só grava no MongoDB.
- O novo prompt precisa ser publicado no Langfuse, como os outros.

<details>
<summary>👀 Ver uma solução (tente antes!)</summary>

📄 Crie `app/prompts/memoria.md`:

```markdown
Você extrai FATOS sobre o usuário de um chatbot de investimentos, para lembrar nas próximas conversas.

Leia a mensagem do usuário. Guarde SOMENTE o que ela disser EXPLICITAMENTE:
- o nome da pessoa -> "nome"
- o objetivo com os investimentos (ex.: reserva de emergência, aposentadoria, comprar um carro) -> "objetivo"
- o nível de experiência: iniciante, intermediário ou avançado -> "experiencia"

Nunca deduza: "quero aprender" não diz o nível. Nunca guarde CPF, renda, endereço ou telefone.
Responda APENAS um JSON com os campos ditos, ex.: {"nome": "Ana", "experiencia": "iniciante"}.
Se a mensagem não disser nada disso, responda {}.
```

📄 `app/agents/grafo.py`, quatro mudanças:

```python
# 1. No EstadoChat, um campo novo:
    usuario: str  # de quem é o perfil (para o nó memorizar)


# 2. Um nó novo, logo acima de "# ---------- Montagem ----------":
CAMPOS_PERFIL = ("nome", "objetivo", "experiencia")  # guardrail: só estes campos podem ser gravados


def memorizar(estado: EstadoChat) -> dict:
    """Memória de longo prazo AUTOMÁTICA: guarda no perfil o que o usuário contou sobre si."""
    # A última pergunta do usuário (procurando de trás para frente).
    pergunta = next(m.content for m in reversed(estado["messages"]) if isinstance(m, HumanMessage))
    prompt = catalogo.obter("memoria")
    resposta = fabrica.criar_modelo(temperatura=0).invoke(
        [SystemMessage(prompt.compile()), HumanMessage(pergunta)], config=config_prompt(prompt))
    # Fica só com os campos permitidos e com texto de verdade (descarta vazios e campos inventados).
    fatos = {campo: valor.strip() for campo, valor in ler_json(resposta.content).items()
             if campo in CAMPOS_PERFIL and isinstance(valor, str) and valor.strip()}
    if fatos:
        perfis.salvar_perfil(estado.get("usuario", "anonimo"), fatos)
    return {}  # não muda a conversa: só grava no MongoDB


# 3. Em montar_grafo(), troque a linha  g.add_edge("conversa", END)  por:
    g.add_node("memorizar", memorizar)
    g.add_edge("conversa", "memorizar")  # quem se apresenta cai na rota conversa (roteador.md)
    g.add_edge("memorizar", END)


# 4. No executar(), o usuário entra no estado:
    entrada = {"messages": [HumanMessage(pergunta)], "perfil": perfis.texto_perfil(usuario), "usuario": usuario}
```

Publique o prompt novo (`python -m scripts.publicar_prompts --forcar`), reinicie a API e faça os passos da tabela. No Langfuse, o trace de "Oi! Meu nome é Ana e sou iniciante" termina em `memorizar`; clique nele e veja o JSON que o modelo devolveu.

Os testes continuam passando: o modelo falso do `conftest.py` não devolve JSON para esse prompt, o `ler_json` devolve `{}`, e nada é gravado.

> 💬 **Para discutir:** "Sou iniciante, o que é CDI?" vai para `conhecimento`, e não para `conversa`. O nível **não** é guardado. Vale rodar o `memorizar` em todas as rotas? O que muda no custo? E na privacidade?

</details>

## 📁 Estrutura do projeto ao final da aula

Esta é a estrutura final do projeto. Confira no painel **Explorer/Explorador** do VS Code se os arquivos estão nos caminhos indicados. Nesta aula, `grafo.py` e `roteador.md` foram atualizados; cada arquivo deve existir uma única vez.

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
│   │   ├── roteador.md
│   │   ├── mercado.md
│   │   ├── conhecimento.md
│   │   ├── supervisor.md
│   │   ├── simulador.md         # novo
│   │   ├── revisor.md           # novo
│   │   └── juiz.md              # novo
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── chatbot.py
│   │   ├── grafo.py
│   │   ├── base.py
│   │   └── supervisor.py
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
│   │   ├── conhecimento.py
│   │   └── simulador.py         # novo
│   └── utils/
│       ├── __init__.py
│       ├── mensagens.py
│       ├── http.py
│       └── json_seguro.py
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
│   ├── indexar.py
│   ├── casos_avaliacao.json     # novo
│   └── avaliar.py               # novo
└── tests/
    ├── conftest.py
    ├── test_aula1.py
    ├── test_aula2.py
    ├── test_aula3.py
    ├── test_aula4.py
    ├── test_aula5.py
    ├── test_aula6.py
    └── test_aula7.py            # novo
```

> A pasta `.venv/` existe no seu computador, mas é ignorada pelo Git. Não a envie ao GitHub.
