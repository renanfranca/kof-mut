[English](cli.md) | [Português](cli.pt_BR.md) | [KofMut](../README.pt_BR.md)

# Guia do CLI

Comece pelos [requisitos](../README.pt_BR.md#requisitos) e pelo [tutorial de uso](usage.pt_BR.md). Este guia é a referência de chamadas, configuração do projeto, isolamento e recuperação. Para o vocabulário dos resultados, leia [operadores](operators.pt_BR.md); para integração, use [JSON v1](report-format.pt_BR.md).

## Comandos e caminhos

No checkout do KofMut:

```bash
./bin/kof-mut --version
./bin/kof-mut --help
./bin/kof-mut run --project "my project" --files "my project/scope.json" \
  --config kof-mut.json --report-dir "mutation reports" \
  --run-id d7df680d-2304-43a3-9741-4b0ebd61686e
```

O último comando ilustra caminhos para seu projeto configurado. As [fixtures](../README.pt_BR.md#executar-uma-avaliação) prontas para executar retornam 0, 1, 3 e 1 para `detected`, `survived`, `invalid` e `equivalent`, respectivamente. Capture o exit de cada chamada mesmo quando diferente de zero; com `set -e`, coloque `run` numa condicional para inspecionar o resultado.

| Comando ou opção | Contrato |
| --- | --- |
| `--version` | Imprime `KofMut <VERSION>` e retorna 0; o fonte atual é `0.5.0` |
| Sem argumentos, `--help` ou `-h` | Imprime o uso e retorna 0; não é uma avaliação |
| `run` | Avalia escopo explícito de produção usando os comandos configurados do projeto |
| `--project PATH` | Obrigatório; raiz do projeto, resolvida canonicamente a partir do cwd do chamador |
| `--files JSON` | Obrigatório; arquivo JSON de escopo, resolvido a partir do cwd do chamador |
| `--config JSON` | Opcional; padrão `kof-mut.json`, relativo ao projeto salvo caminho absoluto |
| `--report-dir DIRECTORY` | Opcional; padrão `<project>/.kof-mut/reports`, nos demais casos relativo ao cwd do chamador |
| `--run-id UUID` | Opcional; string UUID na forma hexadecimal `8-4-4-4-12`; gerado quando omitido |

As flags recebem argumentos separados. Comandos ou flags desconhecidos, flags repetidas, valores ausentes ou vazios e inputs inválidos retornam 2. `run --help` não é um comando suportado. Coloque caminhos com espaços entre aspas. Os caminhos do escopo são relativos ao projeto, independentemente do cwd do chamador. O arquivo selecionado inteiro é avaliado, não apenas linhas alteradas; o KofMut não usa Git para escolher arquivos.

## Instalação local e gerenciamento

Execute o instalador em um checkout gravável com sua distribuição Linux/JVM do Kof selecionada no PATH:

```bash
./install.sh
./install.sh --prefix "$HOME/tools/kofmut"
./install.sh --help
```

Escolha a instalação padrão ou o exemplo de prefixo personalizado. O prefixo padrão é `$HOME/.local`; um `--prefix PATH` relativo é resolvido a partir do cwd do chamador. Não há `sudo`, downloads nem atualização do Kof. Argumentos vazios ou repetidos, flags desconhecidas, caminhos sobrepostos a este checkout e prefixos contendo o separador de classpath JVM `:` retornam 2 antes de alterar uma instalação existente. Comandos alheios existentes, links simbólicos em diretórios gerenciados e metadados de propriedade inválidos são recusados. Perfis de shell são preservados. Se `bin` não estiver no PATH, o instalador informa o local do executável; no prefixo padrão use `export PATH="$HOME/.local/bin:$PATH"`.

Quando `--prefix` é omitido, HOME deve estar presente, não vazio e ser absoluto antes da construção do caminho padrão. HOME ausente, vazio ou relativo retorna 2 com `HOME must be a non-empty absolute path when --prefix is omitted`, sem instalar no cwd nem em um local alternativo. Um `--prefix PATH` explícito usa esse caminho independentemente de HOME, inclusive caminhos relativos ao cwd. `./install.sh --help` retorna 0 mesmo com HOME inválido e não instala nada.

| Caminho relativo ao prefixo | Conteúdo |
| --- | --- |
| `bin/kof-mut` | Comando público gerenciado |
| `share/kof-mut/current` | Referência atômica à versão ativa |
| `share/kof-mut/releases/<id>` | Classes compiladas, runtime gerado, fontes de execução, bootstrap, VERSION, documentação pública, LICENSE, NOTICE e metadados da imagem |
| `state/kof-mut/compatibility/` | Imagens e aprovações geradas, bootstrap, locks e evidências de preparação |
| `state/kof-mut/owner.json` | Inventário de propriedade das versões publicadas |
| `state/kof-mut/manage.lock`, `state/kof-mut/usage.lock` | Arquivos persistentes de coordenação |
| `state/kof-mut/logs/run-<runId>-<unique-suffix>` | Logs das avaliações instaladas |

O conjunto instalado inclui `src/main/kof/` e os scripts necessários à recompilação, sem testes de desenvolvimento, metadados Git, cache do checkout, histórico, jar do Kof nem JDK. As verificações operacionais de compatibilidade fazem parte das fontes de execução. Os guias públicos copiados podem ser lidos sem checkout nem registros internos. O pacote pode ficar somente para leitura; a preparação usa `state/kof-mut/compatibility/`, as avaliações gravam logs no estado e os relatórios seguem `--report-dir`. Antes da primeira escrita no estado, uma verificação prévia recusa sobreposição com os inputs avaliados.

O recibo interno atual tem `schemaVersion: 2`: `buildDependency` registra versão e caminhos/conteúdos do Kof/Java usados na construção do pacote; `runtimeSources` lista caminhos relativos e hashes SHA-256 das fontes e scripts necessários à recompilação; `files` inventaria o pacote. `buildDependency` é proveniência da construção, não uma dependência que precise permanecer instalada. Recibos antigos com `schemaVersion: 1`, `dependency` e `files` continuam reconhecidos para propriedade, atualização e desinstalação; não são reescritos. Faça uma atualização inicial com `./install.sh` no mesmo prefixo para habilitar a adoção automática de Kof. Depois disso, selecionar outro Kof compatível no PATH dispensa checkout, reinstalação do KofMut e instalação antiga do Kof. `prefix`, `id`, `inputs` e `files` mantêm seus significados. `runtimeSources` e `files` são arrays de objetos `{ "path": "caminho/relativo", "hash": "<SHA-256>" }`. `buildDependency` mantém a forma anterior de `dependency`: `version`, `javaVersion`, `kof`, `java`, `jar` e `contents`; `contents` contém objetos `{path, hash}` com caminhos absolutos das dependências de construção.

Reinstale em um checkout atualizado com o mesmo prefixo para atualizar. Fontes, instalador, documentação e a dependência de construção determinam a identidade do pacote. Uma imagem compatível e íntegra, inclusive uma criada por reparo, é reutilizada. Mudanças estáveis somente na documentação ou em `install.sh` reutilizam as classes compiladas da aplicação e produzem o pacote correspondente. A preparação ocorre no filesystem de destino e executa provas reais de versão/ajuda antes da ativação atômica. Instaladores serializam a publicação. Preparação falha ou interrompida mantém a imagem ativa anterior utilizável; INT/TERM encerram os filhos do instalador e retornam 130/143, inclusive no início da criação do filho. Cada chamada resolve sua versão concreta no início, e imagens anteriores permanecem disponíveis enquanto chamadas antigas terminam. O filesystem precisa suportar bloqueios de arquivo e movimentos atômicos. Cada avaliação fixa os caminhos concretos do Kof selecionado no início; avaliações futuras podem adotar outro Kof. Para realocar a aplicação, instale em um prefixo novo; recibos existentes continuam indicando o prefixo original.

O instalador captura os caminhos participantes e hashes de conteúdo antes de preparar a aplicação. VERSION, lançador, licença, avisos e documentação copiados devem corresponder a esses inputs e à compilação selecionada. Após as provas da imagem, confere novamente o conjunto completo de arquivos participantes e seus conteúdos antes de publicar, registrar propriedade ou ativar. Mudanças detectadas retornam 2 com `checkout changed during installation; retry`, preservando a versão ativa anterior e o recibo de propriedade. Isso inclui fontes ou documentos adicionados/removidos e bytes alterados com timestamps intactos. Estabilize o checkout e tente novamente. Após a conferência final, nenhum componente do checkout é lido novamente para compor a imagem preparada.

Para reparar arquivos danificados da aplicação, execute `./install.sh` novamente com o mesmo prefixo e Kof compatível. O reparo publica uma imagem completa e mantém a versão danificada; arquivos alterados são preservados na desinstalação. A reinstalação pode usar outro identificador quando um diretório alheio ocupar o caminho de uma imagem. Arquivos de coordenação ausentes, recibos de propriedade corrompidos ou comandos alheios não autorizam reparo por sobrescrita: mantenha esses arquivos para inspeção e instale em outro prefixo. Encerramento abrupto pode deixar diretórios de preparação não ativados ou não registrados; eles nunca são usados como imagem ativa nem apagados apenas por seus nomes.

```bash
kof-mut uninstall
```

Somente a entrada instalada oferece `uninstall`; a execução pelo fonte mantém os comandos originais. Ajuda, `-h` e ausência de argumentos descrevem o gerenciamento instalado. A desinstalação obtém acesso exclusivo e retorna 2 sem remoção se houver uma chamada instalada ou gerenciamento da instalação ativo. Atualizações são permitidas durante avaliações. Desinstalação bem-sucedida retorna 0 e remove somente entradas com propriedade comprovada e arquivos intactos listados nos inventários das imagens. Preserva projetos, configurações, relatórios, logs, Kof, arquivos e diretórios desconhecidos e arquivos alterados da aplicação. O diretório de estado e os arquivos de coordenação permanecem para impedir que operações concorrentes obtenham inodes de bloqueio diferentes. Gerenciamento interrompido ou inválido não deve ser tratado como desinstalação concluída.

## Migrar de `--report`

A antiga opção `--report FILE` foi removida. Retorna 2 com `--report was removed; use --report-dir DIRECTORY` antes de criar diretórios de relatório ou executar comandos do projeto.

Use `--report-dir DIRECTORY` como raiz de relatórios e decodifique a string JSON `reportPath=` da própria chamada. Não a substitua por `DIRECTORY/report.json` fixo: cada execução reserva seu subdiretório. Um nome de arquivo antes passado a `--report` não é uma raiz de relatórios para reutilizar sem revisão. Veja [descoberta e publicação](report-format.pt_BR.md#descobrir-o-relatório-atual).

## Configurar um projeto

O [projeto mínimo completo](usage.pt_BR.md#criar-todos-os-arquivos-do-projeto) fornece um ponto de partida. A mesma configuração, com limite paralelo opcional explícito:

```json
{
  "schemaVersion": 1,
  "sourceRoots": ["src"],
  "testRoots": ["tests"],
  "inputs": ["kof.toml", "src", "tests"],
  "checkCommand": ["kof", "check", "src/math/Calc.kf", "--json"],
  "testCommand": ["kof", "test", "tests"],
  "commandTimeoutMs": 10000,
  "budgetMs": 90000,
  "maxParallelMutants": 1
}
```

Adapte caminhos e comandos ao seu projeto. Não há padrões implícitos para campos obrigatórios da configuração.

| Campo | Tipo e significado |
| --- | --- |
| `schemaVersion` | Inteiro JSON original `1`, obrigatório |
| `sourceRoots` | Array não vazio obrigatório de caminhos relativos de diretórios de produção |
| `testRoots` | Array não vazio obrigatório de caminhos relativos de diretórios de testes; arquivos sob eles não podem ser selecionados |
| `inputs` | Array não vazio obrigatório de caminhos relativos de arquivos/diretórios a copiar, incluindo tudo de que os comandos precisam |
| `checkCommand` | Array não vazio obrigatório de strings, executável seguido por argumentos separados; deve emitir o protocolo oficial de `kof check --json` |
| `testCommand` | Array não vazio obrigatório de strings; deve emitir o protocolo suportado de suítes nomeadas de `kof test` |
| `commandTimeoutMs` | Inteiro JSON original obrigatório, `1..9223372036854775807`; timeout de cada comando |
| `budgetMs` | Inteiro JSON original obrigatório, `0..9223372036854775807`; zero remove o orçamento global de mutação |
| `maxParallelMutants` | Inteiro JSON original opcional `1..4`; omitido ou JSON `null` significa `1` |
| `fastJvmCommands` | Booleano JSON opcional; omitido, JSON `null` ou `false` mantém o ambiente herdado; `true` acrescenta `-XX:TieredStopAtLevel=1` a `JAVA_TOOL_OPTIONS` de cada comando do projeto, ao final de um valor existente, e não altera esse valor quando ele já define `-XX:TieredStopAtLevel=` |
| `warmTestCompiler` | Booleano JSON opcional; omitido, JSON `null` ou `false` avalia todos os mutantes pelos comandos configurados; `true` permite que um compilador de testes aquecido detecte mutantes, como descrito em [Compilador de testes aquecido](#compilador-de-testes-aquecido) |
| `mutantSchemata` | Booleano JSON opcional; omitido, JSON `null` ou `false` mantém o mutant schemata desativado; `true` compila todos os sites selecionados uma única vez e executa os mutantes cobertos em workers JVM persistentes com isolamento por classloader, como descrito em [Mutant schemata](#mutant-schemata) |

Os números devem conservar forma inteira antes da decodificação tipada. Decimais (incluindo `0.0` e `1.0`), exponenciais como `1e0`, strings, booleanos, inteiros com overflow e tipos incompatíveis são inválidos. `budgetMs` ausente/null, orçamentos negativos e `commandTimeoutMs` ausente/null/não positivo retornam 2 antes de comandos do projeto ou alterações nos inputs. A exceção opcional de null vale apenas para `maxParallelMutants`, `fastJvmCommands`, `warmTestCompiler` e `mutantSchemata`; qualquer valor diferente de um booleano JSON ou `null` para `fastJvmCommands`, `warmTestCompiler` ou `mutantSchemata` também retorna 2. Configuração e relatório permanecem `schemaVersion: 1`.

Os comandos executam como argv com cwd na sandbox, ambiente herdado e stdin fechado. O KofMut não insere destino nem reúne argumentos num comando de shell. Declare em `inputs` cada script e dependência necessários na cópia, incluindo fontes e imports novos ainda não rastreados. Os comandos devem fazer check e testar o escopo selecionado. A JVM é o runtime do KofMut; o projeto avaliado usa o destino escolhido por seus próprios comandos.

`fastJvmCommands: true` serve a comandos do projeto que iniciam uma JVM e rodam por poucos segundos cada, como `kof check` e `kof test`: processos tão curtos gastam boa parte da CPU no compilador otimizador da JVM, e a opção os mantém no primeiro nível de compilação, mais rápido. Ela altera apenas o ambiente dos comandos da baseline e dos candidatos. O argv continua como configurado, então um executável `kof` literal continua redirecionado ao Kof selecionado para a invocação, e a JVM do próprio KofMut não é afetada. Computações longas nos testes podem ficar mais lentas, então compare os estados dos mutantes com e sem a opção antes de depender dela. A JVM imprime um aviso `Picked up JAVA_TOOL_OPTIONS` no stderr de cada comando.

Exit 0 sozinho é evidência insuficiente. O check da baseline exige JSON válido/coerente, `success: true`, zero erros e exit 0; os testes da baseline exigem suítes concluídas, casos executados e zero falhas. Contadores de check devem ser inteiros originais: `filesChecked` em `1..2147483647` e `errorCount` em `0..2147483647`; `filesChecked` conta arquivos de entrada, não imports. Rejeição coerente tem `success: false`, exit 1 e contagem positiva de erros correspondente aos diagnósticos ERROR. Wrappers devem preservar esses protocolos. Zero testes, SKIP sem casos executados, resumos ausentes, truncamento e saída contraditória nunca aprovam a baseline nem detectam mutantes. Veja [campos e estados da baseline](report-format.pt_BR.md#baseline-e-evidência-de-fase).

Um comando de testes pode emitir uma execução Kof completa ou concatenar várias execuções completas. Cada execução pode conter várias suítes nomeadas. Cada resumo final `N passed, M failed` conta arquivos de suíte e deve concordar com as suítes desde o resumo final anterior. Cada execução deve executar pelo menos um caso; resumo final duplicado sem novas suítes, suíte interrompida ou resumo final ausente é inválido. `executedTests` e `failedTests` acumulam casos de todas as execuções, sem contar SKIP como executado. Dois casos em uma execução mais um em outra resultam em `executedTests: 3`, independentemente da quantidade de resumos de arquivos.

Uma execução posterior aprovada não apaga uma falha anterior. O comando deve retornar 0 quando todos os casos executados passam e 1 quando algum caso falha. Diagnósticos `exit code:` de cada suíte são conferidos contra essa suíte. Saída ou retorno contraditório produz baseline reprovada ou `TestError` no mutante, nunca detecção.

### Compilador de testes aquecido

`warmTestCompiler: true` reduz o custo dos mutantes que os testes detectam. Depois que a baseline oficial passa, o KofMut inicia um processo duradouro do compilador Kof por vaga paralela, a partir do Kof selecionado para a invocação, e faz um ensaio numa cópia intacta: compila todos os arquivos `.kf`, `.kof` e `.ptkf` sob a raiz de testes num único programa de testes e o executa num processo `java` curto cujo diretório de trabalho é a cópia do projeto. O stdout então mostra exatamente uma linha, `warmTestCompiler=ready` ou `warmTestCompiler=disabled: <reason>`. O ensaio só fica pronto quando a compilação passa e o programa termina com 0, sem falhas, para a mesma quantidade de testes da baseline oficial. Esse modo executa a `main` que o Kof gera para a suíte; quando ela ultrapassa o limite de tamanho da JVM para um método, o modo fica desativado com o diagnóstico do compilador (`Method too large`). Para cada mutante, o KofMut então compila e executa os testes desse modo antes de `checkCommand`. A execução aquecida dos testes tem um prazo igual ao menor valor entre `commandTimeoutMs` e `5000 + 5 *` a duração do ensaio em milissegundos (e, quando `budgetMs > 0`, o orçamento global restante). Ele registra `Killed`, fase `test`, somente quando esse programa termina com 1 por conta própria, antes do prazo, com um único resumo reconhecido de falhas para a quantidade de testes da baseline; a evidência então diz `warm test compiler`. Qualquer outro resultado, incluindo erros de compilação, testes aprovados, timeouts e falhas abruptas, passa por `checkCommand` e `testCommand` numa cópia nova exatamente como sem a opção, então `Survived`, `Timeout`, `TestError` e candidatos descartados nunca dependem desse caminho. Como todo candidato não `Killed` executa essa tentativa aquecida antes de recorrer aos comandos oficiais, execuções com muitos sobreviventes, descartes, timeouts ou poucos mutantes podem ficar mais lentas com a opção ativa. Um ensaio desativado, um processo do compilador que falha e um erro inesperado nesse caminho recorrem aos comandos configurados; cancelamento e limpeza de processos não confirmada mantêm seus resultados habituais. A opção funciona apenas no destino JVM e exige exatamente um item em `testRoots`; arquivos de teste que declaram o mesmo nome de tipo não podem compartilhar um programa e a desativam. Cada processo do compilador roda com `-Xmx768m`, a menos que `JAVA_TOOL_OPTIONS` já defina `-Xmx`, `-XX:MaxHeapSize=` ou `-XX:MaxRAMPercentage=`. Incluindo a memória fora do heap da JVM, cada processo ativo pode usar cerca de 0,6 a 1,1 GiB (até cerca de 2,5 a 3 GiB em quatro vagas), e até `maxParallelMutants` processos permanecem ativos durante a execução. Se um projeto maior fizer o compilador ficar sem heap e recorrer aos comandos oficiais, aumente o limite via `JAVA_TOOL_OPTIONS`. O `timings.tsv` ganha as colunas `warmCompileMs` e `warmTestMs`.

Duas diferenças em relação aos comandos configurados afetam apenas `Killed`:

1. `checkCommand` não executa para um mutante detectado desse modo. Um mutante que falha nos testes aquecidos e também seria rejeitado por `checkCommand` — por exemplo, uma mutação que quebra um teste enquanto causa um erro de tipo em outro arquivo que nenhum teste importa, ou viola uma regra própria num wrapper — pode ficar `Killed` em vez de descartado.
2. Todos os arquivos de teste executam numa única JVM, enquanto `kof test` inicia uma por arquivo de teste. Um mutante que deixa estado em memória pode fazer um arquivo de teste posterior falhar e ficar `Killed` onde arquivos separados o deixariam sobreviver.

Compare os estados dos mutantes com e sem a opção antes de depender dela.

### Mutant schemata

`mutantSchemata: true` compila todos os sites de mutação selecionados de uma execução em um único build JVM instrumentado e protegido por `kofmut_schemata.KofMutSwitch`, evitando recompilação por mutante. Depois que a baseline oficial passa e os candidatos são selecionados, o KofMut exige exatamente um item em `testRoots` e inspeciona a AST de cada arquivo de teste `.kf`, `.kof` e `.ptkf` em busca de hooks de ciclo de vida `void` de nível superior sem parâmetros (`beforeAll`, `afterAll`, `setup`, `beforeEach`, `teardown`, `afterEach`). Quando qualquer hook existe, o schemata é recusado explicitamente porque compilar todos os arquivos de teste juntos mesclaria ou colidiria hooks.

Quando elegível, o KofMut reescreve expressões candidatas usando o lexer e o parser oficiais do Kof, expandindo parênteses de agrupamento ao redor de operandos binários (mutados ou não) e de receptores entre parênteses em chamadas, acessos a campos e acessos a arrays para manter o código balanceado. Cadeias máximas sem parênteses de `&&` e `||` usam reescrita plana na raiz da cadeia, preservando a precedência exata dos tokens originais (`&&` acima de `||`) em cada ramo mutado e mantendo `KofMutSwitch.is(id)` em toda condição de `IfExpr`; quando todos os sites de uma cadeia são excluídos, a cadeia permanece intacta. Um processo compilador `setsid` de vida curta (`-Xmx768m`, a menos que `JAVA_TOOL_OPTIONS` já defina `-Xmx`, `-XX:MaxHeapSize=` ou `-XX:MaxRAMPercentage=`) compila o build instrumentado, exclui iterativamente sites implicados por diagnósticos `ERROR` de compilação, restaura o código original de qualquer arquivo cujos erros persistam após a exclusão por site (mantendo os demais arquivos no schemata). Depois verifica o bytecode gerado sem executar código do projeto e exclui somente os mutantes de cada método inválido, registrando `arquivo:linha` e a mensagem do verificador no log da execução `schemata-compile.stderr`, e encerra para liberar a memória do compilador.

Em seguida, um worker `setsid` persistente executa o Pass 0 (sem mutação, gravando cobertura por teste) e exige zero falhas com a contagem exata de testes da baseline. O stdout então imprime exatamente uma linha de status: `mutantSchemata=ready`, `mutantSchemata=partial (excluded N file(s): <files>)` quando um ou mais arquivos caíram no fallback durante a compilação enquanto os demais seguem ativos, ou `mutantSchemata=disabled: <reason>`. Mutantes excluídos individualmente não alteram `ready`; eles usam os comandos de fallback. Quando a causa é bytecode inválido, vem uma segunda linha, `mutantSchemataExcluded=N (arquivo:linha, ...)`, com a quantidade de mutantes e até três locais; exclusões por erro de compilação não são listadas. Uma falha no Pass 0 informa o primeiro erro ou, quando o worker morre sem responder, os caminhos dos logs dele. Quando `mutantSchemata: true` e `warmTestCompiler: true` estão configurados juntos, `mutantSchemata` roda primeiro; se imprimir `mutantSchemata=ready` ou `mutantSchemata=partial (...)`, `warmTestCompiler` não é iniciado e não imprime linha de status. Se `mutantSchemata` ficar desativado na preparação ou no Pass 0, a execução recorre a `warmTestCompiler` (se ativado) ou aos comandos oficiais.

Durante a avaliação, um pool sob demanda de até `maxParallelMutants` workers persistentes (`-Xmx512m`, a menos que `JAVA_TOOL_OPTIONS` já defina um limite de heap) executa somente os testes que cobrem cada site com fail-fast. Cada mutante roda em um `URLClassLoader` novo (`freshcl`), fechado ao final, para que inicializadores `<clinit>` executem novamente sob o ID ativo e estado estático não vaze entre mutantes. Antes de aceitar um `Killed`, o KofMut confere sem mutação o prefixo de testes executado (`RUN 0 <prefix>`), a menos que esse prefixo já esteja provado seguro (prefixos contíguos a partir do índice `0` já são provados pelo Pass 0 sem custo extra, e os demais prefixos verificados ficam em cache entre mutantes). Se um prefixo sem mutação falhar, ele fica marcado como inseguro e os mutantes afetados recorrem aos comandos oficiais em vez de virarem falsos `Killed`. Os workers redirecionam `System.out` e `System.err` para seus arquivos de log e trocam mensagens enquadradas com `@@KM@@ ` no stdout original. Cada mutante tem prazo igual ao menor valor entre `commandTimeoutMs` e `5000 + 5 *` duração do Pass 0 em milissegundos (e `budgetMs` restante). Um timeout encerra e recria o worker sem aposentar a vaga; duas falhas consecutivas que não sejam timeout aposentam a vaga e caem para os comandos oficiais sem travamento quando todas as vagas forem aposentadas.

Somente `Killed` (fase `test`) vem do mutant schemata; sua `evidence` inclui a contagem fail-fast, o total da baseline, o nome legível do teste que falhou, `mutant schemata` e o caminho do log do worker. Sobreviventes, sites sem cobertura, sites excluídos na compilação, timeouts e erros de worker sempre recorrem a `checkCommand` e `testCommand` em uma cópia nova. O `timings.tsv` ganha uma linha de preparação `schemata` e as colunas `schemataCompileMs`, `schemataPass0Ms` e `schemataTestMs` quando `mutantSchemata` é solicitado.

Duas diferenças em relação aos comandos configurados afetam apenas `Killed`:

1. `checkCommand` não executa para um mutante detectado desse modo. Um mutante que falha nos testes do schemata e também seria rejeitado por `checkCommand` em outro arquivo não importado por testes (ou por uma regra própria num wrapper) pode ficar `Killed` em vez de descartado.
2. Todos os arquivos de teste são compilados em um único programa, sem a `main` que o Kof gera para executar uma suíte: o KofMut chama cada teste diretamente, então o limite de tamanho da JVM para essa `main` não se aplica. Uma `main` declarada pelos arquivos de teste nunca é executada. Cada mutante continua usando um `URLClassLoader` novo, isolando estado estático entre mutantes, mas os arquivos de teste rodam dentro de um mesmo loader por mutante.

Compare os estados dos mutantes com e sem a opção antes de depender dela.

## Selecionar escopo e inputs

Um arquivo de escopo como `fixtures/detected/scope.json` contém:

```json
["src/math/Calc.kf"]
```

Entradas não têm globs. Caminhos são normalizados, deduplicados e ordenados. Cada entrada deve existir, terminar em `.kf`, estar sob `sourceRoots`, fora de `testRoots` e incluída em `inputs`. Caminhos absolutos, escapes do projeto, links simbólicos selecionados ou em componentes dos caminhos selecionados são recusados antes dos comandos do projeto. Array vazio produz `no_scope/3` sem comandos de baseline ou aprovação de qualidade.

A captura dos inputs preserva bytes, caminhos relativos e permissões de scripts antes da baseline. Links internos dos inputs são materializados somente quando seus destinos também pertencem aos inputs; destinos externos e ciclos são recusados. `.git`, `.agent/tmp`, `build/cache/kof-launch-v2`, `build/cache/compatibility`, o padrão `.kof-mut/reports` e a raiz customizada escolhida de relatórios dentro do projeto são excluídos, inclusive com `inputs: ["."]`. Relatórios anteriores não entram nos snapshots seguintes.

Escolha uma raiz de relatórios fora das raízes de produção/testes e dos inputs explícitos. Ela não pode ser a raiz do projeto nem sobrepor fontes, testes, manifesto, configuração ou escopo protegidos, incluindo aliases canônicos por links. Com `inputs: ["."]`, um namespace interno seguro de relatórios é excluído da cópia. Se a configuração não puder ser validada, somente um destino externo seguro pode receber relatório de erro; um destino interno retorna 2 com explicação no terminal e sem criar diretórios de relatórios ou executar comandos do projeto.

## Avaliação e isolamento

Um check e um teste completos da baseline precedem a seleção de candidatos. Baseline reprovada ou inválida impede comandos de mutantes. Cada candidato parte de uma cópia independente do mesmo snapshot de inputs; alterações em fontes ou efeitos de comandos anteriores dentro da cópia não entram na variante seguinte. Testes são copiados e nunca sofrem mutação. Sandboxes são removidas antes da publicação final.

As cópias isolam arquivos, não recursos externos. Comandos herdam credenciais e ambiente como qualquer chamada local. Bancos de dados, portas fixas e caminhos fora da sandbox continuam compartilhados quando os comandos do projeto os usam. Use `maxParallelMutants: 1` para essas dependências.

Com limites `2`, `3` ou `4`, a baseline ainda executa uma vez. Cada vaga livre recebe imediatamente o próximo candidato. Mutantes e descartes finais preservam a ordem de seleção dentro de cada array; a ordem de início/conclusão de comandos pode variar. A avaliação paralela consome mais CPU e memória. O limite efetivo aparece como `maxParallelMutants=N` na saída humana; JSON v1 não tem campo de limite paralelo.

## Timeouts e cancelamento

Para `budgetMs > 0`, o orçamento global monotônico começa na entrada de `run` e inclui captura dos inputs, baseline e trabalho dos mutantes. Não inclui a inicialização do lançador antes da entrada da aplicação. Cada comando recebe o menor valor entre `commandTimeoutMs` e o orçamento global restante. Ao esgotar, a admissão fecha e grupos ativos são interrompidos; nenhum comando posterior começa. Fases interrompidas tornam-se `Timeout`; trabalho cuja próxima fase não começou torna-se `Pending` com duração zero.

Para `budgetMs: 0`, não há orçamento global. Cada comando da baseline/dos mutantes ainda tem timeout individual positivo. Timeout de comando com limpeza confirmada permite continuar os candidatos restantes; essa execução é inconclusiva. Zero não significa tempo infinito de comando nem aprovação de qualidade.

Cada comando começa com `setsid` em seu próprio grupo de processos. A limpeza sinaliza os grupos pertencentes à execução e confere membros ativos em `/proc`; zumbis não são ativos. O cancelamento sinaliza todos os grupos antes de esperar com prazo compartilhado de dois segundos, recolhe tarefas e então remove sandboxes. Após INT/TERM, o lançador dá até 30 segundos para essa limpeza antes de forçar a saída. Repetir INT/TERM pelo menos 0,5 segundo depois do primeiro força a saída na hora e pode deixar um sandbox ou um comando em execução para trás. Falha inesperada de tarefa ou limpeza fecha admissão e produz `error/2` quando publicável. Estados concluídos, IDs e evidências são mantidos, e candidatos não iniciados tornam-se `Pending/parse` com o motivo do erro. Falha de limpeza permanece explícita; não é encerramento confirmado.

SIGINT/SIGTERM durante comando ativo retornam 130/143 e limpam os grupos/sandbox daquela chamada, preservando chamadas simultâneas. Interrupção externa não promete relatório parcial. Comandos que deliberadamente abandonem seu grupo não têm garantia de cancelamento nesta versão.

## Relatórios e logs

A [referência do relatório](report-format.pt_BR.md#descobrir-o-relatório-atual) define reserva exclusiva, identidade canônica do projeto, `reportPath` atual, publicação atômica e validação. Falha de publicação retorna 2 sem relatório final utilizável. Nunca recorra a relatório anterior como alternativa.

No modo por fonte, logs separados de stdout/stderr dos comandos ficam em `.agent/tmp/run-<runId>-<unique-suffix>/` no checkout do KofMut. O modo instalado usa `<prefix>/state/kof-mut/logs/run-<runId>-<unique-suffix>/` e recusa sobreposição com inputs do projeto antes de gravar. São referenciados no `summary` da baseline e no `evidence` de mutantes/descartes. Rejeição no parse pode acrescentar `<index>-parse.log`; logs de comandos usam prefixos `baseline-check`, `baseline-test`, `<index>-check` e `<index>-test` com `.stdout`/`.stderr`. Os índices mantêm as posições originais de seleção após descartes. Esses caminhos são evidências locais, não um arquivo de logs portátil embutido. Preserve logs referenciados ao mover relatórios para revisão.

## Lançador e cache

Cada chamada resolve o caminho real de `kof` no PATH e consulta `kof info --json`. O bootstrap exige uma distribuição Linux com JDK embutido e versões declaradas coerentes (um release candidate como `1.0.0-RC-1` pode declarar os componentes com a versão base, `1.0.0`), sem baixar ou atualizar dependências. Ajuda, `-h`, ausência de argumentos e `--version` não preparam compatibilidade nem compilam o motor. Quando necessário, o lançador compila somente um bootstrap mínimo. Chamadas com bootstrap válido usam Java diretamente, sem compilação indireta por `kof run`.

Antes da primeira avaliação com uma combinação nova, o KofMut captura os conteúdos do executável, jar, Java, componentes do JDK e fontes/verificações do KofMut. Recompila uma candidata, verifica contratos do lexer/parser oficial, posições e operadores, e avalia projetos sintéticos com mutantes detectados e sobreviventes. A verificação exige relatórios e evidências coerentes de compilação e testes. Confere novamente os conteúdos antes de publicar atomicamente a aprovação. Versão declarada, caminho e timestamps não bastam. O relatório público permanece `schemaVersion: 1`; `kofVersion` identifica o frontend efetivamente usado.

A preparação mostra apenas em stderr:

```text
kof-mut: Kof <version> detected; preparing application...
kof-mut: checking compatibility...
kof-mut: ready; starting evaluation.
```

Uma chamada preparada de `run` usa uma JVM de trabalho do KofMut para o preflight instalado, validação completa dos conteúdos e da aprovação, e avaliação. A descoberta oficial do Kof e os processos configurados de check/test continuam separados. O índice interno `kofmut-prepared-v1` indica uma localização candidata, nunca comprova compatibilidade: o lançador confere caminhos e todo o inventário de classes antes de carregar código, e a JVM repete os fingerprints completos e a validação da aprovação. Candidatas geradas ausentes, malformadas ou desatualizadas usam a preparação normal com o mesmo Kof capturado e o prazo original. Cada chamada continua executando sua própria baseline e seus mutantes em cópias independentes.

Uma chamada que reutiliza aprovação válida não repete essas mensagens, compilação ou verificações comportamentais. O protocolo de stdout e `reportPath` permanece igual. Os comandos configurados mantêm argumentos, cwd e ambiente; um executável configurado literalmente como `kof` usa o caminho concreto selecionado naquela chamada. Scripts e executáveis explicitamente configurados mantêm sua própria resolução de dependências. A seleção do frontend de uma avaliação em andamento não muda quando um link no PATH é atualizado. Mantenha essa instalação concreta disponível e intacta até o término das chamadas que a utilizam.

Há 10 minutos totais para preparar, incluindo espera por outra preparação, até 200 segundos por comando de compilação ou ensaio de compatibilidade, até 60 segundos por comando de descoberta ou de verificação de checksums e dois segundos compartilhados para encerrar processos. Cada ensaio interno de mutação tem orçamento total de 170 segundos e limite individual de 60 segundos por comando. Os comandos do ensaio rodam com `-XX:TieredStopAtLevel=1` em `JAVA_TOOL_OPTIONS`, pelas mesmas regras de `fastJvmCommands`: a opção entra ao final de um valor existente e não é acrescentada quando esse valor já a define. Isso não altera os comandos configurados do projeto. Cada comando da preparação recebe o menor valor entre 200 segundos e o tempo restante do prazo original de 10 minutos; iniciar outra etapa não reinicia esse prazo. Esses limites só interrompem uma preparação travada: deixam folga para uma máquina muito carregada, e INT/TERM continuam cancelando a qualquer momento. Essa etapa termina na confirmação privada do lançador após a validação, antes de o motor iniciar seu próprio `budgetMs`. Uma avaliação confirmada com `budgetMs: 0` pode durar mais de 10 minutos; os limites individuais dos comandos continuam valendo. Falha, protocolo inválido ou mudança de componentes descarta a candidata e retorna 2 antes dos comandos do projeto, com versão, etapa, causa e caminho de evidências. INT/TERM retornam 130/143 e impedem aprovação tardia. Corrija a causa e tente novamente; não é necessária limpeza manual e não há retorno automático para Kof anterior. Sintaxe desconhecida no projeto avaliado continua sendo limitação explícita e resultado incompleto/3.

No checkout, `build/cache/kof-launch-v2/` contém o bootstrap e `build/cache/compatibility/` contém `images/`, referências `approved/`, índices candidatos `prepared/` e `locks/`. Evidências de preparação ficam em `.agent/tmp/m6/<UUID>/`. Na instalação, todos os componentes gerados ficam em `state/kof-mut/compatibility/`, com evidências em `logs/<UUID>/`. O pacote instalado permanece intacto. As identidades usam conteúdo SHA-256; o cache mínimo também usa BLAKE2b do jar completo. Uma aprovação inclui os hashes das classes geradas. Imagens selecionadas mantêm caminhos únicos; reconstruções publicam outra referência sem mover classes de avaliações em andamento.

Links simbólicos no estado gerenciado são recusados, inclusive links existentes ou quebrados em localizações do bootstrap, imagens e classes geradas, referências de aprovação, índices preparados, locks e logs. O lançador verifica os componentes dos caminhos antes de consultar caches que selecionam executáveis; a verificação prévia e a preparação repetem a proteção antes de usar o estado. Isso também vale quando um link aponta para um projeto avaliado fora do prefixo de instalação. A recusa retorna 2, identifica o link em stderr e mantém `launch-failure` ou o diagnóstico de preparação no diretório temporário privado indicado como evidência. O link não é seguido, substituído nem apagado.

As verificações do estado pressupõem propriedade confiável e não garantem proteção atômica contra substituição hostil e simultânea de caminhos após a validação. A recuperação manual exige aguardar chamadas ativas e preservar a propriedade do estado.

Para recuperar, aguarde o término das chamadas ativas, inspecione o caminho indicado e remova somente o link simbólico inválido com `unlink -- PATH`. Preserve o destino, o pacote instalado, os recibos, as entradas saudáveis do cache e os logs. Repita o comando original: diretórios gerados ausentes são recriados e aprovações saudáveis existentes são reutilizadas. Essa condição dispensa reinstalação ou remoção de todo o cache. Confira a finalidade do caminho antes de substituir um link por um diretório; a ausência de arquivos de propriedade ou coordenação continua exigindo a recuperação de gestão descrita acima.

Cache gerado danificado é reconstruído automaticamente. Fontes ou arquivos do pacote instalado danificados exigem reparar a instalação com `./install.sh --prefix PATH`; não são aceitos como novas fontes. Atualização e desinstalação preservam relatórios, logs e arquivos desconhecidos ou alterados. Para remover manualmente caches gerados, espere todas as chamadas terminarem e remova apenas imagens geradas, referências de aprovação, índices preparados e bootstrap, preservando logs. O filesystem precisa suportar locks e movimentos atômicos. Chamadas instaladas mantêm uma lease flock compartilhada durante toda a preparação e avaliação. Chamadas preparadas também mantêm uma única lease JVM compartilhada durante validação, confirmação e avaliação; os locks JVM continuam protegendo execuções antigas. A desinstalação precisa obter ambos os leases exclusivos.

Menos JVMs internas não garantem a mesma redução no tempo total dos testes. A preparação não promete duração fixa.
