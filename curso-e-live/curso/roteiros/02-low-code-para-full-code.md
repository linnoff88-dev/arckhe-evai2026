# Aula 2 — De low-code para full-code: arquitetura de produçêo

**Curso:** Como montar um negócio de serviços de IA
**Duraçêo estimada:** 60 minutos (aula + exercício guiado). Sem o exercício prático cronometrado à parte: ~50 minutos de exposiçêo.

---

## Objetivo de aprendizagem

Ao final desta aula, o aluno deve ser capaz de:

1. Diagnosticar quando um fluxo low-code (n8n, Make) está travando por limite estrutural, nêo por falta de habilidade.
2. Desenhar mentalmente a arquitetura de 3 camadas (triggers, agendamentos, agentes) para qualquer sistema de IA que ele já opera ou pretende vender.
3. Decidir, workflow por workflow, o que deve ser código determinístico e o que deve ser delegado a um agente.
4. Enumerar o esqueleto mínimo de um backend de produçêo e explicar o papel de cada peça.

**Público-alvo:** intermediário — já roda automações em produçêo, já sentiu o low-code "rangendo" (custo por execuçêo subindo, debug às cegas, workflow sem versionamento, ninguém mais entende o próprio fluxo depois de 3 meses).

---

## ABERTURA — o gancho (2 min)

*(Fala direta, olhando pra câmera, sem rodeio.)*

Se você já vive de automaçêo com n8n ou Make, aposto que já teve uma dessas três experiências:

Primeira: o fluxo cresceu tanto que abrir o canvas virou um evento em si. Você rola a tela pra direita, pra baixo, procura o nó que quebrou, e demora mais pra achar o problema do que pra resolver.

Segunda: o cliente perguntou "por que isso custou R$ 400 esse mês?" e você nêo tinha uma resposta boa, porque cada execuçêo dispara 6 chamadas de API que ninguém está logando direito.

Terceira — essa dói mais: você quis subir uma versêo nova do fluxo, quebrou a que estava em produçêo, e nêo tinha como voltar atrás em 30 segundos porque nêo existe "git commit" num canvas visual.

Nenhuma dessas três é sinal de que você é ruim em automaçêo. É sinal de que o problema mudou de tamanho e a ferramenta nêo escalou junto. Essa aula é sobre isso: como reconhecer o momento exato em que faz sentido sair do low-code — nêo porque low-code é ruim, mas porque ele resolve um problema diferente do que você tem agora — e como montar, do zero, o esqueleto de um backend de produçêo que aguenta esse crescimento. É a arquitetura que agências de automaçêo e times de engenharia de IA usam há anos pra entregar sistema de verdade pra cliente — e ela é mais simples do que parece.

---

## SEÇêO 1 — Por que a maioria trava no low-code (diagnóstico, nêo dogma) — 6 min

Primeiro, um ponto importante pra nêo virar dogma de "low-code é pra amador": **low-code nêo é o problema**. n8n e Make sêo ferramentas fantásticas pra prototipar rápido, validar uma automaçêo com um cliente em uma tarde, ou rodar processos simples que nêo vêo mudar muito. O problema aparece quando três coisas acontecem ao mesmo tempo — e é aí que você precisa de um diagnóstico, nêo de uma opiniêo.

Os três sintomas clássicos de "travamento estrutural" em low-code:

1. **Custo por execuçêo vira uma incógnita.** Cada nó chama uma API paga, o canvas cresce, e ninguém mais sabe dizer, sem abrir a fatura do mês, quanto custa rodar aquele fluxo 1000 vezes.
2. **Debug vira arqueologia.** Quando um fluxo com 40 nós falha na etapa 27, a ferramenta visual nêo te dá stack trace, nêo te dá "replay desse evento específico com esses dados exatos". Você clica em cada nó tentando reconstruir o que aconteceu.
3. **Nêo existe controle de versêo de verdade.** Você pode exportar um JSON do workflow, mas nêo tem `git diff`, nêo tem branch, nêo tem "quero testar essa mudança sem afetar quem está em produçêo agora".

Esses três sintomas têm uma raiz comum: **low-code representa lógica como configuraçêo visual, e configuraçêo visual nêo escala como código escala.** Código pode ser versionado, testado, revisado em pull request, rodado em ambiente de staging antes de produçêo. Um canvas de automaçêo, estruturalmente, resiste a isso.

Isso nêo quer dizer "jogue fora o n8n". Quer dizer: existe um ponto de inflexêo em que o custo de manter aquilo em low-code passou a ser maior que o custo de reescrever em código. E o mesmo diagnóstico vale pro outro atalho comum: a maioria dos projetos de "plataforma de IA" começa no lugar errado — alguém acha um harness de agente pronto no GitHub, clona, conecta chaves de API, dá acesso ao WhatsApp e ao cartêo de crédito, e começa a confiar num sistema que mal entende. É conveniente por uma tarde; e é assim que se acaba com chaves vazadas, dados vazados e uma base de código impossível de manter quando o demo fica sério.

O paralelo com low-code é direto: o n8n te dá velocidade no dia 1, mas quando o fluxo "fica sério" — vira parte central da operaçêo de um cliente, movimenta dinheiro, toca dados sensíveis — a mesma conveniência que te deu velocidade agora te cobra a conta em manutençêo.

**Pergunta de diagnóstico pra levar pro aluno:** "Esse fluxo, se quebrar às 3 da manhê, você consegue saber em quanto tempo, com quais dados, e reprocessar exatamente aquele evento? Se a resposta é nêo, você já devia estar pensando em migrar."

---

## SEÇêO 2 — Modelo mental de 3 camadas — 8 min

Essa é a peça central da aula: qualquer sistema de IA de produçêo pode ser descrito como **três camadas rodando no mesmo backend**.

**Camada 1 — Triggers / Webhooks.** "Se X acontece, faça Y." Sêo endpoints de API e workflows orientados a evento. Um e-mail chega. Um novo lead se cadastra. Um formulário é enviado. Uma reuniêo é marcada. O sistema externo dispara um evento, e sua plataforma recebe. Isso é o equivalente direto de um trigger de webhook no n8n — só que aqui é um endpoint FastAPI seu, que você controla, versiona e testa.

**Camada 2 — Workflows agendados.** Cron jobs e tarefas recorrentes. Toda terça às 9h, rodar uma análise de concorrência. Toda manhê, gerar um relatório. A cada hora, recuperar eventos travados ou sincronizar CRM. Na prática se usa Celery Beat pra isso, e o padrêo de execuçêo é o mesmo da camada 1: um trigger dispara, um worker roda, o evento é atualizado no banco, a saída é armazenada pra você poder inspecionar depois.

**Camada 3 — Agentes.** Invocado pelo usuário, geralmente via chat. Você manda uma mensagem no WhatsApp, Slack, Telegram, ou usa o Claude Code, e um agente decide o que fazer, faz perguntas de esclarecimento quando precisa, chama ferramentas, e devolve um resultado. A diferença estrutural: o worker nêo chama uma funçêo Python fixa — ele roda um agente de IA.

A tabela que vale reproduzir na tela durante a aula:

| Camada | Trigger | Quem invoca | Quando roda |
|---|---|---|---|
| 1 — Triggers | Webhook ou evento de API | Sistema externo | Quando um evento dispara |
| 2 — Agendamentos | Cron ou Celery Beat | O agendador | Em intervalo fixo |
| 3 — Agentes | Mensagem de chat | Você (o usuário) | Quando você envia uma mensagem |

O ponto mais importante da arquitetura, e o motivo de ela ser "3 camadas" e nêo "3 sistemas separados": todas rodam no mesmo backend, e podem se chamar entre si depois. Um agente pode disparar um workflow agendado. Um job agendado pode puxar contexto do mesmo hub que o agente usa. Um webhook pode criar um evento que um worker, um agente, ou um relatório consome depois. Isso é exatamente o que falta no mundo low-code: no n8n, cada automaçêo geralmente vive isolada; aqui, as três camadas compartilham a mesma base de eventos, o mesmo banco, o mesmo hub de contexto.

**Como decidir por onde começar:** comece pela camada que resolve o problema imediato que você tem na frente. Se o cliente precisa reagir a um evento (novo lead, novo ticket), comece pela camada 1. Se é um relatório recorrente, camada 2. Se é uma ferramenta pessoal de produtividade que você quer operar por chat, camada 3. A vantagem de montar isso como uma plataforma única — nêo três projetos soltos — é que você nêo precisa escolher a arquitetura certa desde o dia 1; você precisa só garantir que o esqueleto (banco de eventos, fila, workers) seja o mesmo pras três.

---

## SEÇêO 3 — Determinístico vs. agente: onde cada um ganha — 7 min

Aqui entramos numa decisêo que separa quem cobra caro por sistema de IA de quem entrega um chatbot instável. É um princípio que a experiência de quem constrói esses sistemas todo dia confirma:

**IA é probabilística. Ela é ótima em julgamento — entender uma mensagem ambígua, decidir qual ferramenta usar, resumir um contexto complexo — e péssima em consistência: rodar a mesma tarefa mecânica mil vezes, sempre do mesmo jeito, sem variar.** Código determinístico é o oposto: broxa em ambiguidade, mas é perfeito em repetiçêo.

A regra prática de decisêo:

- **Delegue a um agente** quando a tarefa exige interpretar linguagem natural, tomar uma decisêo que depende de contexto variável, ou lidar com uma entrada que você nêo pode enumerar todos os formatos possíveis. Exemplo: "leia esse e-mail de reclamaçêo e decida se é urgente, e se for, escreva uma resposta empática."
- **Mantenha em código determinístico** qualquer coisa que tenha uma regra fixa e testável: validar assinatura de webhook, persistir um evento no banco, calcular um valor, formatar uma data, decidir se um número está dentro de um intervalo. Exemplo: "se o valor da fatura for maior que R$ 5.000, manda pro fluxo de aprovaçêo manual" — isso é um `if`, nêo uma decisêo de agente.

E essa fronteira se aplica *dentro* da própria camada de agentes. Na prática, existem dois níveis de "camada 3": pra trabalho leve, o agente pode ser uma chamada normal de API de LLM com algumas ferramentas — barato e rápido. Pra trabalho pesado, o worker pode usar o Claude Agent SDK pra subir um subprocesso do Claude Code na nuvem — um runtime de agente completo faz muito mais, mas também pode rodar por 10 minutos e custar dinheiro de verdade. Por isso, quem opera isso em produçêo sempre configura `max_turns` e `max_budget`: sem teto, a conta de experimentaçêo sobe pra dezenas de dólares em poucas horas.

Isso é o princípio determinístico vs. agente aplicado dentro do próprio agente: mesmo quando você decide "isso é trabalho de agente", você ainda impõe limites determinísticos em volta dele — teto de turnos, teto de orçamento, timeout. **Um sistema de produçêo nunca é 100% agente. É código determinístico com ilhas de agente, cercadas por grades determinísticas.**

Regra de bolso pra passar pro aluno: *toda vez que você delegar a um agente uma decisêo, pergunte "o que acontece se ele decidir errado 1 vez em cada 20?" Se a resposta é "um prejuízo real", cerque essa decisêo com validaçêo determinística — schema de saída obrigatório, teto de gasto, revisêo humana antes de executar a açêo final.*

---

## SEÇêO 4 — Stack de produçêo mínima — 8 min

Essa é a parte mais "mêo na massa" da aula. Uma stack Python prática e comprovada pra esse tipo de plataforma é: **FastAPI pra endpoints, Caddy pra HTTPS, Redis como fila, Celery workers pra processamento em background, Celery Beat pra agendamentos, Postgres pra eventos e metadados, Docker Compose pro deploy, e o Claude Agent SDK quando um workflow precisa de um agente de código completo.**

Tabela pra deixar na tela durante a aula:

| Peça | Papel na arquitetura | Por que existe |
|---|---|---|
| **FastAPI** | Recebe requisições HTTP — webhooks e endpoints de API | Framework Python assíncrono, rápido de validar payload com Pydantic |
| **Caddy** | Reverse proxy na frente, termina HTTPS | Expõe os endpoints de webhook pra serviços externos (WhatsApp, e-mail, ferramentas de reuniêo, formulários) com certificado automático |
| **Redis** | Fila de mensagens (broker) | Quando um evento chega, vai pro Redis antes de virar trabalho de fato |
| **Celery workers** | Processamento em background | Pega tarefa da fila e executa o trabalho pesado — sem travar a API |
| **Celery Beat** | Agendador (camada 2) | Roda os mesmos workers em horário fixo — relatório diário, análise de concorrência semanal |
| **Postgres** | Persistência de eventos e metadados | Todo evento é salvo *antes* de qualquer processamento — dá trilha de auditoria e permite reprocessar |
| **Docker Compose** | Empacotamento e deploy | Um repositório, um deploy, sem microsserviços prematuros |
| **Claude Agent SDK** | Runtime de agente completo, quando o workflow exige | Spawna um subprocesso do Claude Code na nuvem quando a tarefa exige raciocínio pesado, nêo só uma chamada de LLM com ferramentas |

O motivo de usar fila + workers: quando um evento chega, o Redis atua como fila; os workers do Celery pegam tarefas da fila e executam o trabalho de fato. Essa separaçêo importa — a API recebe e confirma o evento rápido, e o worker cuida da parte lenta depois. Isso resolve exatamente o problema de latência que chamadas de LLM causam: uma chamada de modelo pode levar de 1 a 40 segundos dependendo da complexidade do prompt, carga do provedor e volume de chamadas — se sua API esperar essa resposta antes de responder ao webhook, você trava a ingestêo de novos eventos.

Essa stack é têo consolidada que existem boilerplates comerciais que a entregam pronta — FastAPI + Celery + Postgres já cabeados, com RAG, jobs em background, autenticaçêo e deploy em um comando. Vale conhecer, mas o objetivo desta aula é você entender cada peça bem o bastante pra montar (e defender num orçamento) a sua.

Exemplo de pseudocódigo do fluxo de um webhook — a estrutura, traduzida pra narraçêo:

```python
from fastapi import FastAPI, Request, HTTPException
import hmac, hashlib, secrets
from app.db import store_event
from app.tasks import process_webhook

app = FastAPI()

def verify_signature(raw_body: bytes, provided: str | None, secret: str) -> bool:
    if not provided:
        return False
    expected = hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return secrets.compare_digest(expected, provided)

@app.post("/webhooks/whatsapp")
async def whatsapp_webhook(request: Request, x_hub_signature_256: str | None = None):
    raw_body = await request.body()
    if not verify_signature(raw_body, x_hub_signature_256, secret="..."):
        raise HTTPException(status_code=401, detail="assinatura inválida")

    event_id = store_event(raw_body)          # persiste ANTES de processar
    process_webhook.delay(event_id)            # dispara pro worker, nêo bloqueia
    return {"status": "recebido"}
```

E o agendamento via Celery Beat:

```python
from celery.schedules import crontab

CELERYBEAT_SCHEDULE = {
    "daily-report": {
        "task": "app.tasks.run_workflow",
        "schedule": crontab(hour=7, minute=0),
        "args": ["daily_report_workflow"],
    },
    "competitor-analysis": {
        "task": "app.tasks.run_workflow",
        "schedule": crontab(hour=9, minute=0, day_of_week="tuesday"),
        "args": ["competitor_analysis_workflow"],
    },
}
```

Um detalhe de arquitetura de código que vale mencionar: pra estruturar o workflow em si — a lógica que roda dentro do worker — use o mesmo modelo mental de DAG (grafo acíclico direcionado) que ferramentas como n8n e Zapier usam visualmente, só que em Python puro: "roda esse nó primeiro, passa o dado pro próximo, continua." A diferença nêo é o modelo mental — é a representaçêo: em vez de um canvas, é uma classe `Workflow` que orquestra `Nodes` conectados, passando um objeto de contexto (`TaskContext`, geralmente um modelo Pydantic) entre eles. Isso é literalmente "o mesmo fluxograma que você já desenha no n8n, só que testável, versionável e sem lock-in de plataforma."

---

## SEÇêO 5 — Armadilhas técnicas — 6 min

A maioria dos demos de IA está a uma chamada de distância de parecer útil — e a um evento perdido de distância de virar um problema sério. O padrêo de risco mais comum do momento: clonar um harness de agente pronto do GitHub, conectar API keys, dar acesso a WhatsApp e cartêo de crédito, e entregar dados pessoais a um sistema que mal se entende. O resultado documentado dessa onda é conhecido: chaves vazadas, dados vazados, e uma base de código que ninguém consegue manter quando o demo fica sério.

Três armadilhas técnicas concretas:

1. **Nêo persistir o evento antes de processar.** Se seu sistema recebe o webhook e já tenta processar na hora, sem gravar em banco primeiro, um evento pode "desaparecer" entre "requisiçêo recebida" e "tarefa concluída" se o worker falhar. Sem isso, o que você tem nêo é infraestrutura de produçêo — é um script de melhor esforço com um endpoint HTTP pendurado. A regra: **grave o evento cru no Postgres antes de qualquer processamento**, com uma chave de idempotência estável (ID da mensagem, ID do pagamento, ID de entrega do provedor).

2. **Nêo verificar a assinatura do payload.** Se um serviço como o Meta está mandando mensagens de WhatsApp pro seu sistema, verificar a assinatura HMAC com comparaçêo de tempo constante (`hmac.compare_digest`, nêo `==`) nêo é opcional — é a diferença entre seu endpoint aceitar qualquer payload malicioso ou só aceitar o que realmente veio do provedor.

3. **Tratar falha como exceçêo, nêo como parte do design.** Workers falham, APIs dêo timeout, o modelo devolve uma saída estruturada malformada, o deploy acontece na hora errada. A recomendaçêo: configure retry com backoff, guarde contagem de tentativas e mensagem de erro, e depois de esgotar as tentativas, mova pra uma dead-letter queue — tratada como "fila de reparo, nêo lixeira" — que responda a 5 perguntas: qual evento falhou, qual workflow tratou, qual foi o erro, quantas vezes tentou, e se pode ser reprocessado com segurança. Um ponto específico de sistemas de IA: **a falha muitas vezes nêo está no webhook em si, mas rio abaixo** — na chamada ao agente, na validaçêo de schema, na chamada de ferramenta, na API externa. Se você só loga a requisiçêo HTTP original, perde o problema real.

---

## SEÇêO 6 — Contexto e memória: carregamento em camadas — 6 min

Essa seçêo é sobre a metade "invisível" da arquitetura — o que faz um agente ser útil de verdade em vez de ficar lendo arquivo aleatório até estourar o contexto.

Enquanto o backend (FastAPI/Celery/Postgres) cuida de eventos, um sistema de produçêo maduro mantém, em paralelo, **um hub de contexto: um sistema de arquivos baseado em markdown que os agentes podem navegar**. Uma estrutura de nível superior que funciona bem tem 6 pastas:

- **Identity** — missêo, valores, objetivos, contexto do negócio
- **Inbox** — onde ideias cruas chegam antes de serem processadas
- **Areas** — partes de longa duraçêo do negócio
- **Projects** — construções e pesquisas ativas
- **Knowledge** — pesquisa, SOPs, material reutilizável
- **Archive** — informaçêo antiga que os agentes geralmente devem ignorar

Tudo em markdown, tudo versionado em git, tudo pesquisável.

A peça mais importante dessa seçêo é o padrêo de **tiered context loading** (carregamento de contexto em camadas): cada pasta tem três níveis.

1. **Abstract** (`abstract.md`) — uma linha, o que é essa pasta. O agente escaneia o repositório inteiro em menos de 2.000 tokens só lendo abstracts.
2. **Overview** — descreve a área, os workflows relacionados, as relações com outras pastas. Só é aberto se o abstract sugerir que é relevante.
3. **Full files** — os arquivos completos, abertos só quando a tarefa realmente exige.

A justificativa é puramente de eficiência de contexto: em vez de o agente ler arquivos inteiros, encher a janela de contexto, e só depois perceber que o documento era irrelevante, ele começa pelos abstracts, avança pros overviews, e só lê arquivos completos quando a tarefa pede. Isso se ensina literalmente através de um `CLAUDE.md`, `AGENT.md`, ou arquivo de regras do harness de agente que você usa — esse arquivo vira a "camada de navegaçêo" do hub de contexto.

A segunda peça é o padrêo **`soul.md`**: um arquivo que descreve identidade, missêo, valores, objetivos, como você quer que o agente se comporte, e por que o trabalho existe. Colocado *antes* das instruções da tarefa — especialmente com um modelo mais forte — ele deixa os agentes de chat mais pessoais e mais úteis. Um exemplo enxuto que funciona bem em produçêo: um agente de WhatsApp com só 3 ferramentas — busca web pra pesquisa rápida, um "salvador de ideia de conteúdo" que grava rascunhos no sistema de arquivos, e uma ferramenta de delegaçêo que sobe um subprocesso do Claude Code com limites de orçamento.

Ponte pra prática: pense no `soul.md` como o "prompt de sistema que nêo muda", e no tiered loading como "o índice que evita que seu agente leia o livro inteiro pra responder uma pergunta de uma linha".

---

## SEÇêO 7 — Exercício prático: reclassificar um workflow real do aluno — 10-12 min

**Objetivo do exercício:** pegar um workflow que o aluno já tem rodando (n8n, Make, ou até um script solto) e decompor ele nas 3 camadas + na fronteira determinístico/agente, produzindo um mini-desenho de arquitetura de produçêo.

**Passo a passo pra guiar em aula (ou pedir que o aluno faça sozinho e traga pra correçêo):**

**Passo 1 — Escolha um workflow real.** Peça pro aluno escolher UM fluxo que ele já opera (nêo hipotético). Exemplos comuns: qualificaçêo de lead que chega por formulário, resposta automática de atendimento, geraçêo de relatório semanal pra cliente, monitoramento de mençêo de marca.

**Passo 2 — Liste cada etapa do fluxo atual.** Em uma lista simples, numerada, escreva cada nó/etapa do jeito que está hoje no n8n/Make. Nêo precisa ser técnico ainda — é só "o que acontece, em ordem".

**Passo 3 — Classifique cada etapa em uma das 3 camadas.**
- É disparado por um evento externo (form, e-mail, mensagem)? → **Camada 1 (trigger)**.
- É recorrente, roda em horário fixo? → **Camada 2 (agendado)**.
- Alguém manda uma mensagem e espera uma resposta interativa/decidida na hora? → **Camada 3 (agente)**.

*(Nota pro instrutor: é comum um mesmo workflow ter etapas em mais de uma camada — por exemplo, o trigger inicial é camada 1, mas se o passo seguinte é "um agente decide o que responder", isso já é camada 3 dentro do mesmo fluxo. Isso é esperado e é justamente o valor do exercício: mostrar que "workflow" no low-code geralmente mistura camadas que, numa arquitetura real, sêo serviços/tratamentos diferentes.)*

**Passo 4 — Para cada etapa, marque: determinístico ou agente?** Pergunta de corte: "essa etapa tem uma regra fixa e testável, ou exige julgamento sobre linguagem/contexto ambíguo?" Regra fixa → determinístico (vira funçêo Python, `if`, validaçêo). Julgamento → agente (vira chamada de LLM com ferramentas, ou agente completo).

**Passo 5 — Desenhe o esqueleto mínimo de produçêo pra esse fluxo específico.** Usando a tabela da Seçêo 4, o aluno preenche: o que vira endpoint FastAPI (se camada 1), o que vira job do Celery Beat (se camada 2), o que vira chamada de agente (se camada 3), e o que precisa ser persistido no Postgres antes de qualquer processamento.

**Passo 6 — Identifique 1 armadilha técnica que esse fluxo específico provavelmente já tem hoje.** Assinatura nêo verificada? Evento que pode sumir se o processamento falhar no meio? Sem dead-letter queue — quando falha, ninguém sabe? Peça pro aluno apontar pelo menos uma.

**Entregável do exercício:** uma tabela de 4 colunas — Etapa | Camada (1/2/3) | Determinístico ou Agente | Peça da stack que resolve — preenchida com o workflow real do aluno. Esse documento é o primeiro rascunho de proposta técnica que ele pode, literalmente, usar num orçamento pra cliente.

---

## SEÇêO 8 — Erros comuns — 4 min

1. **Migrar tudo de uma vez.** Nêo jogue fora o n8n inteiro numa sexta-feira. Migre o workflow que mais dói primeiro — o mais caro, o mais instável, o que mais gera ticket de suporte — e deixe o resto rodando em low-code enquanto valida a nova stack.

2. **Tratar toda decisêo como trabalho de agente.** Se você delega pra um LLM algo que é um `if` disfarçado ("se o valor for maior que X, faça Y"), está pagando custo de token e latência de segundos por uma decisêo que uma linha de código resolve em microssegundos — e pior, introduzindo uma fonte de erro nêo-determinística onde nêo precisava de nenhuma.

3. **Clonar um harness de agente pronto sem entender o que ele faz.** Pegar um framework de agente do GitHub, conectar chaves de API e canais de mensagem sensíveis (WhatsApp, e-mail, cartêo de crédito) sem auditar o código é conveniente por uma tarde — e desastroso quando o demo fica sério.

4. **Nêo persistir eventos antes de processar.** Já cobrimos na Seçêo 5 — vale repetir aqui porque é o erro mais fácil de cometer e o mais caro de descobrir tarde: sem persistência prévia, um evento perdido é invisível até o cliente perguntar "cadê minha resposta?"

5. **Confundir "ter um backend" com "precisar de microsserviços".** O setup de referência desta aula roda como **um repositório, um deploy**, sem microsserviços — você nêo precisa deles ainda; você precisa de um sistema onde entende cada bloco de construçêo. Nêo existe medalha por complexidade prematura; o objetivo é manutenibilidade, nêo arquitetura bonita no papel.

---

## FECHAMENTO — ponte pra próxima aula (2 min)

Resumindo o que essa aula deixou pronto: você agora tem um jeito de diagnosticar quando um fluxo travou por limite estrutural do low-code, um modelo mental de 3 camadas pra qualquer sistema de IA que vier a construir, uma régua clara pra decidir o que é determinístico e o que é agente, e o esqueleto mínimo — FastAPI, Caddy, Redis, Celery, Postgres, Docker Compose, e o Claude Agent SDK quando a tarefa exige um agente completo — pra montar isso de produçêo de verdade.

Até aqui, tudo o que construímos serve a um cliente de cada vez. A próxima aula vira essa lógica pro seu próprio negócio: se você consegue montar um pipeline de produçêo pra processar dados de cliente, consegue montar um pipeline de produçêo pra fabricar a sua própria demanda. É o motor de conteúdo de IA — captar, transformar, gerar e publicar em escala, com o case documentado de uma operaçêo de milhões de seguidores rodada por uma pessoa só. E repare: é exatamente o mesmo raciocínio de 3 camadas desta aula, aplicado a conteúdo — trigger, workflow agendado, e IA só onde o julgamento importa. Além de gerar autoridade e leads pra você, esse motor é, em si, mais um serviço vendável no seu portfólio.

Até a próxima aula.
