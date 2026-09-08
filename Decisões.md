O "por quê" das escolhas deste repositório. Mora aqui porque
[`comentarios.md`](https://github.com/ERP-Bem-Comum/core-api-dart/blob/main/.claude/rules/comentarios.md)
proíbe justificativa dentro do código: prosa em arquivo envelhece sem que ninguém a
revise, e passa a afirmar com confiança o que deixou de ser verdade.

Cada seção diz **o que foi decidido** e **o que se perde ao decidir o contrário**.

---

# O harness

## Por que o harness é um binário Dart, e não um script

Os hooks rodam a cada prompt e a cada parada. Medido em 2026-09-08, mediana de cinco
execuções do mesmo comando nesta máquina:

| Forma | Latência |
|-------|----------|
| `dart run tool/harness/bin/harness.dart` | **778 ms** |
| `build/harness` (compilado AOT) | **11 ms** |

> **Legenda.** A diferença é de **71×** e é paga em toda interação, não uma vez por
> sessão. Setecentos milissegundos por prompt é o tipo de custo que ninguém atribui à
> causa certa — some na percepção de "hoje está lento".

Dart em vez de shell porque o harness tem lógica testável: são 21 testes hoje sobre
redação de segredo, protocolo de hook e descoberta de raiz. Script de shell dessa
complexidade é código sem rede de proteção.

## Por que a compilação é condicional

`just build-harness` recompila **apenas quando algum `.dart` é mais novo que o
executável**. Compilar sempre devolveria ao custo que a compilação veio eliminar; nunca
compilar serviria binário velho depois de uma edição, e o sintoma — hook que se comporta
como o código que você acabou de mudar não descreve — é caro de diagnosticar.

O `mkdir -p` antes do `dart compile` foi acrescentado em 2026-09-08: `build/` é
gitignorado, então existia na máquina de quem escreveu e **não** no runner. O CI reprovou
na primeira execução da vida com `PathNotFoundException`. É o modo de falha clássico do
portão que nunca rodou fora do laptop.

## Por que a saída do `dart compile` vai para `stderr`

A receita termina em `>&2`. O compilador imprime `Generated: <caminho>` no **stdout**, e
stdout de hook é **protocolo**: o Claude Code lê JSON dali. Uma linha de texto solta
misturada ao protocolo corrompe a resposta do hook — e corrompe em silêncio, porque um
payload inválido é descartado sem erro visível.

A regra que sai disto: **nada além do protocolo escreve em stdout dentro de um hook.**
Diagnóstico vai para stderr.

## Por que caminho explícito vence `CLAUDE_PROJECT_DIR`

`acharRaiz([partida])` sobe os diretórios até achar o `Justfile`. Quando recebe um
caminho, ignora o ambiente; `CLAUDE_PROJECT_DIR` é só o padrão de quem não sabe onde
está.

A ordem inversa faria uma variável de ambiente herdada sequestrar uma chamada que já
sabia seu alvo — o pior tipo de bug: intermitente, dependente de como a sessão foi aberta.

## Por que o hook `Stop` falha ABERTO

Se `just` ou `git` não existirem, o hook avisa e deixa passar. Um `Stop` que falha fechado
por dependência ausente trava a sessão inteira, e esse custo é maior que o do portão não
rodar uma vez.

O JSON é montado campo a campo, nunca por interpolação de texto: uma saída de comando com
aspas ou quebra de linha produz JSON inválido, e JSON inválido num hook de `Stop` é
descartado — o portão passaria a deixar passar sem ninguém perceber.

A `reason` é escrita como fato, não como ordem: texto imperativo vindo de hook dispara as
defesas anti-prompt-injection e acaba exibido ao usuário em vez de tratado como contexto.

---

# Workspace e dependências

## Por que `pubspec.yaml` na raiz é um workspace sem código

A raiz declara os packages membros para que `dart analyze`, `dart test` e `dart pub get`
enxerguem o monorepo inteiro de uma vez, com um único `pubspec.lock` e um único
`.dart_tool/`. Sem isso, cada bounded context resolveria dependências por conta e duas
versões da mesma lib conviveriam sem ninguém notar.

Para criar um bounded context: `packages/<bc>/pubspec.yaml` com `resolution: workspace`,
acrescentar `- packages/<bc>` na lista `workspace:`, e `dart pub get` na raiz.

## Por que a chave `workspace:` está ausente, e não vazia

O analyzer exige que `workspace:` seja uma lista de caminhos. Uma lista vazia produz
`workspace_field_not_list`, que com `dart analyze --fatal-infos` derruba o portão.
Descoberto em 2026-09-08: `dart pub get` aceita a lista vazia sem reclamar — só a análise
revela.

## Por que `pubspec.lock` é versionado

Ignorar o lock é convenção de biblioteca publicada. Este repositório é um backend
deployável com CI obrigatório: sem o lock no Git, o CI resolve versões novas a cada
execução e uma quebra aparece num dia em que ninguém tocou no código — vermelho sem causa
localizável no histórico.

## Por que `lints` e não um pacote de terceiros

O conjunto oficial acompanha o SDK e não traz opiniões de estilo que conflitem com
[`dart-style.md`](https://github.com/ERP-Bem-Comum/core-api-dart/blob/main/.claude/rules/dart-style.md).
Alternativa avaliada: `very_good_analysis` — rígido, porém com opiniões próprias de
arquitetura.

## Lints deliberadamente fora do `analysis_options.yaml`

| Lint | Por que fora |
|------|--------------|
| `one_member_abstracts` | Uma porta hexagonal com um método só é o desenho certo, não um cheiro |
| `public_member_api_docs` | Exigir dartdoc antes de existir código produz comentário cerimonial |
| `require_trailing_commas` | O formatter tall style (Dart ≥ 3.7) já decide vírgula final |
| `unnecessary_await_in_return` | Descontinuado no SDK 3.13 — gera `deprecated_lint`, que derruba o portão |

> **Legenda.** Um lint "fora" não é um lint esquecido: cada linha acima é uma escolha que
> alguém precisaria refazer para reativá-lo.

Os três modos estritos (`strict-casts`, `strict-inference`, `strict-raw-types`) fecham o
buraco pelo qual `dynamic` entra por inferência, sem ninguém escrever a palavra.

## Por que `mockito` e não fakes à mão

O mock do Dart é leve e o gerador cobre o caso comum sem cerimônia. Um fake manual é
código de produção que ninguém testa e que silenciosamente deixa de acompanhar a porta
quando ela muda. Decisão do Gabriel, 2026-09-08.

## Por que `.agents/skills/` e `.config/dart_skills/` são versionados

Skill é mutável e customizável. Fora do Git, a customização local se perde na primeira
máquina nova e a atualização de uma skill entra sem ninguém revisar. Versionada, vira
diff no PR — o único momento em que se repara que a prática mudou.

---

# Portão e CI

## Por que o CI chama `just check` em vez de listar comandos

Duas definições de "verde" divergem em silêncio, e a divergência só aparece quando já
custou caro. O hook `Stop` e o CI rodam exatamente a mesma receita.

O passo `just deps` é separado apenas para que o log distinga "falha ao baixar
dependência" de "falha na verificação".

## Por que `concurrency: cancel-in-progress`

Um push novo torna o anterior irrelevante; não faz sentido pagar por um portão sobre
código que já foi substituído.

## Por que o README é gerado

Um README desatualizado é pior que nenhum: afirma com confiança algo que deixou de ser
verdade, e quem lê não tem como saber. A correção não é lembrar de atualizar — é tirar a
lembrança do caminho.

O hook `Stop` regenera antes de medir, e `just check` reprova a divergência. A regeneração
existe para que a divergência quase nunca ocorra, não para escondê-la. O hook **não
commita**: hook que commita sozinho é surpresa.

O toolchain mostra o que o repositório **declara**, não o que está instalado na máquina —
a versão local varia por máquina e não vale como contrato.

## Por que o validador de fontes falha fechado

Um validador que passa quando não consegue validar é decoração.

`_FONTES.md` é exigido só no primeiro nível de `docs/`: exigir um por nível transformaria
dump gerado em obrigação de curadoria.
