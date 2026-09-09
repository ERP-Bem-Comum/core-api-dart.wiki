# EP-001 — O medidor reprovava até o próprio controle

**Data:** 2026-08-17
**Ferramenta:** Claude Opus 5 (1M context) via Claude Code 2.1.233
**Commits relacionados:** — (o repositório ainda não tem nenhum commit)

## Contexto

Um spike de 2026-08-14 deixou uma pendência explícita na memória do agente: distribuir o
toolbox de IA como **plugin dentro do próprio repositório** depende de declarar o
marketplace em `extraKnownMarketplaces` no `.claude/settings.json` — a única via
versionável, porque `claude plugin marketplace add ./` grava caminho **absoluto** no
settings do usuário. O que ninguém tinha testado era se o `path` **relativo** (`"."`)
funciona depois que a pasta recebe o trust. Sem essa resposta, a estratégia de
distribuição do template `acdg-dart-starter` fica no ar.

## O prompt

Copiado do `.ai-log/raw-prompts.md`, inteiro, sem maquiar. A sessão abriu com um
levantamento de estado:

~~~
Chat, lembra onde paramos?
~~~

E o trabalho começou com a escolha de um dos próximos passos oferecidos:

~~~
2. Fechar a pendência do extraKnownMarketplaces relativo (é um teste curto e destrava o template).
~~~

## O que a IA respondeu

Um spike de 4 casos isolado num `CLAUDE_CONFIG_DIR` próprio — para não sujar o estado
global, já que a doc é explícita: *"Marketplace state is stored once per user in
`~/.claude/plugins/known_marketplaces.json`, not per project"*. Repositório git
descartável, marketplace na raiz, plugin em `plugins/acdg-toolbox/`, e um comando
devolvendo um token único.

O desenho separava as variáveis, com um caso de controle:

```
A  sem trust   · path "."      · cwd = raiz     → esperado falhar
B  com trust   · path "."      · cwd = raiz     → A PERGUNTA ABERTA
C  com trust   · path absoluto · cwd = raiz     → CONTROLE, tem que passar
D  com trust   · path "."      · cwd = subpasta → mede a resolução do path
```

E o medidor escolhido:

```bash
( cd "$4" && CLAUDE_CONFIG_DIR="$CFG" claude plugin marketplace list )
```

## Onde quebrou

Os quatro casos devolveram a mesma linha — **inclusive o controle**:

```
CASO C — absoluto COM trust  ·  trust=true  path=/…/spike-mkt/repo  cwd=repo
  | No marketplaces configured
  --- known_marketplaces.json no cfg isolado ---
  | (arquivo não existe)
```

Se o spike tivesse rodado só A, B e D — as três combinações que interessavam —, a
conclusão publicada seria **"path relativo não funciona"**. Errada, e com aparência de
verificada: quatro casos, saída colada, tudo reprovando junto.

O erro era do **instrumento**, não da hipótese: `claude plugin marketplace list` não
processa `extraKnownMarketplaces`. Quem processa é o **startup** da sessão.

## Como eu conduzi até a solução

Não houve prompt de correção. O que pegou o erro foi o caso **C** existir no desenho: um
controle que *tinha* que passar, e não passou. Registrar isso importa mais que registrar
o conserto — sem o controle, o falso negativo teria passado direto pelos três rótulos de
verificação, porque *havia* comando e *havia* saída colada.

O medidor virou o efeito colateral do startup, que não custa chamada de API:

```bash
# O startup registra o marketplace ANTES de falhar no login. É esse efeito que se mede.
( cd "$4" && CLAUDE_CONFIG_DIR="$CFG" claude -p --model haiku "oi" < /dev/null )
# → Not logged in · Please run /login
jq -c . "$CFG/plugins/known_marketplaces.json"
```

Com o medidor certo, o caso B respondeu a pergunta — e o `"."` aparece já resolvido para
absoluto, apontando para o próprio repositório, sem clone:

```json
{"acdg-local":{"source":{"source":"directory","path":"/…/spike-mkt/repo"},
 "installLocation":"/…/spike-mkt/repo","lastUpdated":"2026-08-17T16:16:30.138Z"}}
```

**A segunda armadilha, no mesmo formato.** O caso D (subpasta) falhou, e a leitura
tentadora era *"o `"."` resolve contra o cwd"*. Mas duas causas explicavam o mesmo
resultado. Foram necessários dois casos a mais para desempatar: **E** (trust também no
subdiretório — ainda falhou, então não era trust) e **F** (path **absoluto** rodando da
subpasta — falhou igual). É o F que isola a causa: de subpasta, o
`.claude/settings.json` do projeto não é aplicado, qualquer que seja o path. O mesmo
motivo que o `CLAUDE.md` deste repositório já usa para mandar abrir o Claude na raiz.

## O que ficou

Sobre a ferramenta, três fatos verificados em **Claude Code 2.1.233**:

| Fato | Consequência prática |
|------|----------------------|
| `extraKnownMarketplaces` com `{"source":"directory","path":"."}` registra depois do trust | A via versionável do toolbox in-repo está confirmada — sem path absoluto no settings |
| `claude plugin marketplace list` não processa esse campo; o **startup** processa | Não use o subcomando para verificar registro. Meça o efeito no `known_marketplaces.json` |
| O `.claude.json` mora **dentro** do `CLAUDE_CONFIG_DIR`, mas o config isolado não herda o login | Dá para simular trust em headless sem tocar o `~/.claude.json` real; o teste **funcional** ainda pede sessão com login |

> **Legenda.** *Registrar* = o marketplace aparece em `known_marketplaces.json`, o passo
> anterior a carregar o plugin. *Trust* = `projects[<caminho>].hasTrustDialogAccepted`.
> *Startup* = a inicialização de uma sessão (`claude` ou `claude -p`), distinta de um
> subcomando `claude plugin …`.

Sobre desenho de spike, a lição que vale mais: **todo spike precisa de um caso que tem
obrigação de passar.** Os casos que testam a hipótese não sabem distinguir "a hipótese é
falsa" de "o medidor está quebrado" — só o controle sabe. E quando dois casos podem
explicar a mesma falha, o desempate é um caso a mais, não uma interpretação mais
convincente.

**Houve erro da IA?** Sim: eu escolhi o medidor errado e rodei quatro casos com ele. O
que impediu a conclusão errada de ser publicada foi o controle no desenho, não uma
correção humana.

**Achado colateral, não isolado.** O primeiro smoke test rodou `claude -p` com o cwd
neste repositório, e o hook `UserPromptSubmit` **capturou o prompt do subprocesso**: uma
entrada `2026-08-17 13:14 · sessão 68963008` com o texto *"Responda apenas com a palavra
PONG."* apareceu no `.ai-log/raw-prompts.md` — minha, não do Gabriel. Ele pediu para
removê-la, e ela foi removida; o texto fica preservado aqui, que é o lugar de contar o
episódio. Duas implicações: rodar `claude -p` dentro do repositório polui o diário bruto
com prompt que não é de pessoa, e o hook rodou num config dir onde o workspace **não**
tinha trust (a mesma execução avisou `Ignoring 8 permissions.allow entries … has not been
trusted`). A segunda merece spike próprio antes de virar afirmação — aqui só foi
observada, sem caso de controle.

**Virou memória?** Sim, em dois lugares. Na memória do agente principal, em
`distribuicao-toolbox-plugin-in-repo` (fora do Git). E, versionada, em
`.claude/agent-memory/investigador/` — o Gabriel decidiu guardar sob o `investigador`,
que é o papel que fará spikes assim daqui pra frente:

| Arquivo | Fato |
|---|---|
| `marketplace-in-repo-path-relativo.md` | A via de distribuição, com a tabela dos 6 casos |
| `medir-registro-de-marketplace.md` | O medidor certo, e por que o subcomando engana |
| `config-dir-isolado-para-spike.md` | Isolar spike sem sujar o estado do usuário |
| `spike-precisa-de-caso-de-controle.md` | O método que pegou o erro deste episódio |

> **Legenda.** Cada arquivo carrega a **versão** da ferramenta (Claude Code 2.1.233) e uma
> linha de procedência dizendo que o achado veio da sessão principal, não de uma
> investigação do próprio agente — quem herda um achado herda a responsabilidade pelo
> rótulo.
