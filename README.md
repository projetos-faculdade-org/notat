# Getting Started
This project is a starting point for a Flutter application.
A few resources to get you started if this is your first Flutter project:
- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)
For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, and guidance on mobile development
# Notat
 Notat is a simple note-taking app with a markdown editor and clean interface, it features: 
* creating, editing, and deleting notes
* markdown editor that allows making highly customizable notes
* organizing notes in folders and more
## Screenshots
<a href="https://ibb.co/3v31xpN"><img src="https://i.ibb.co/xYkhn1j/1-20221019-151648-0000.png" alt="1-20221019-151648-0000" border="0"></a>
<a href="https://ibb.co/TKgqFSC"><img src="https://i.ibb.co/q0rFPfZ/5-20221019-151648-0004.png" alt="5-20221019-151648-0004" border="0"></a>
<a href="https://ibb.co/gVPS1Lx"><img src="https://i.ibb.co/fvnkRzs/2-20221019-151648-0001.png" alt="2-20221019-151648-0001" border="0"></a>
<a href="https://ibb.co/Tkx1jsn"><img src="https://i.ibb.co/nbNBdFV/4-20221019-151648-0003.png" alt="4-20221019-151648-0003" border="0"></a>
<a href="https://ibb.co/ZT8cxWs"><img src="https://i.ibb.co/GP2CRcw/3-20221019-151648-0002.png" alt="3-20221019-151648-0002" border="0"></a>
## Planned features 🌱
* data encryption
* locking notes
* creating and editing notes offline, synced once the connection is back (delivered in Sprint 2, see "Entrega da US2")


## Used Packages List:
<details>
<summary>Expand</summary>

firebase_messaging: ^12.0.1 

uuid: ^3.0.6 

flutter_staggered_grid_view: ^0.6.2 

auto_size_text: ^3.0.0 

tab_indicator_styler: ^2.0.0 

flutter_quill: ^5.4.1 

loading_animation_widget: ^1.2.0+2 

google_fonts: ^3.0.1 

animated_text_kit: ^4.2.2

lottie: ^1.4.1

custom_timer: ^0.1.2

jiffy: ^5.0.0

focused_menu: ^1.0.5 

flutter_riverpod: ^1.0.4 

connectivity_plus: ^2.3.9 

flutter_launcher_icons: ^0.9.2 

flutter_native_splash: ^2.0.1+1 

firebase_storage: ^10.3.4 

cloud_firestore: ^3.4.2

firebase_auth: ^3.6.1 

firebase_core: ^1.20.0 

</details>

## Usage
* clone the project
```
https://github.com/Dev-Salem/notat.git
```
* Create a new Firebase project from the [console](https://console.firebase.google.com/).
* Configure the Firebase for each platform.
## Installation
Notat isn't available on the app store yet, but you can try it by installing the apk from [here](https://www.mediafire.com/file/wuhhrx7jiali3pc/notat+v2.apk/file)
## Contributing
You can contribute by reporting bugs, suggesting improvements, and/or by helping out in code.
## License
[MIT](https://choosealicense.com/licenses/mit/)
## Acknowledgement
Special thanks for these designers for inspiring me [1](https://dribbble.com/shots/11875872-A-simple-and-lightweight-note-app), [2](https://dribbble.com/shots/14995291--Notes-App-Dark-Mode)

---

## Sprint 2 (N2)

Disciplina: Análise, Projeto e Desenvolvimento Ágil.

### Sprint Goal

Garantir que as notas de uma pasta esvaziada desapareçam imediatamente e que notas escritas offline sejam sincronizadas uma única vez, com qualidade protegida por testes automatizados, revisão por Pull Request e integração contínua.

### User Stories

#### US1: Notas de uma pasta esvaziada somem imediatamente e por completo

**Como** usuário do NOtat, **quero** que, ao esvaziar uma pasta, suas notas desapareçam imediatamente e por completo, **para** não ver notas que já apaguei.

Critérios de aceite:

- Dado que uma pasta tem notas, quando o usuário a esvazia, então a lista da pasta fica vazia imediatamente, sem notas reaparecendo depois.
- Dado que a pasta foi esvaziada, quando o usuário fecha e reabre o app, então a pasta continua vazia.
- Dado que a exclusão remota falha ou está sem internet, quando o usuário esvazia a pasta, então a exclusão fica pendente e é concluída quando a conexão voltar, sem as notas reaparecerem.
- Dado que a exclusão falha por completo, quando o usuário esvazia a pasta, então aparece uma mensagem de erro e a lista não mostra um estado falso de “vazia”.

| Critério INVEST | Resultado | Justificativa |
|---|---|---|
| Independente | Sim | Não depende de outra história. Se a exclusão offline reutilizar a fila de pendências da US2, essa parte específica depende dela. |
| Negociável | Sim | A causa e a forma de corrigir ficaram em aberto até a investigação do código. |
| Valiosa | Sim | O usuário deixa de ver notas que já apagou. |
| Estimável | Sim | Estimada em 5 pontos no Planning Poker. |
| Pequena | Sim | Cabe em um sprint, com um desenvolvedor. |
| Testável | Sim | Cada critério Dado/quando/então pode ser convertido em teste automatizado. |

#### US2: Nota escrita offline é enviada uma única vez, sem duplicar e sem perder conteúdo

**Como** usuário do NOtat, **quero** que a nota que escrevi sem internet seja enviada ao servidor uma única vez quando a conexão voltar, **para** não perder conteúdo nem ter notas duplicadas.

Critérios de aceite:

- Dado que o usuário escreve uma nota sem internet, quando a conexão volta, então a nota é enviada ao servidor uma única vez.
- Dado que o envio falhou no meio, quando o app tenta de novo, então a nota não é duplicada.
- Dado que a nota tem texto, quando ela é sincronizada, então o conteúdo chega completo, sem perda.
- Dado que o usuário fecha e reabre o app antes de sincronizar, então a nota continua na lista e continua pendente.

| Critério INVEST | Resultado | Justificativa |
|---|---|---|
| Independente | Parcial | Pode compartilhar a fila de pendências com a US1; a equipe define qual implementar primeiro. |
| Negociável | Sim | O mecanismo de fila e de prevenção de duplicata pode ser decidido pela equipe. |
| Valiosa | Sim | O usuário não perde notas escritas sem conexão. |
| Estimável | Parcial | É o item de maior incerteza do sprint, estimado em 8 pontos; a estimativa poderia mudar após analisar o código. |
| Pequena | Parcial | É a maior história do sprint; se passasse de 8 pontos, poderia ser dividida em “não perde conteúdo” e “não duplica”. |
| Testável | Sim | Os critérios verificam envio único, reenvio sem duplicata, conteúdo completo e nota pendente após reabrir o app. |

### Backlog do Sprint 2

| # | Item | Tipo | Planning Poker | MoSCoW | Justificativa |
|---:|---|---|---:|---|---|
| 1 | US1: Notas de uma pasta esvaziada somem imediatamente e por completo | História (pedido do cliente) | 5 | Must | Pedido central da professora; inclui investigar a causa, escrever o teste que falha, corrigir e validar o app. |
| 2 | US2: Nota escrita offline é enviada uma única vez, sem duplicar e sem perder conteúdo | História (pendência da N1) | 8 | Must | Pendência da N1; envolve fila de pendências, reenvio e prevenção de duplicata. |
| 3 | Smell 1: verificação online no feedback | Dívida técnica | 3 | Must | A N2 exige pelo menos três smells reais, cada um com teste de regressão anterior à refatoração; esforço estimado para teste, refatoração pequena e PR revisado. |
| 4 | Smell 2: erro de sincronização do Firebase | Dívida técnica | 3 | Must | Mesmo requisito do item 3. |
| 5 | Smell 3: montagem da nota | Dívida técnica | 3 | Must | Mesmo requisito do item 3. |
| 6 | Pipeline de CI (GitHub Actions) | Técnica | 3 | Must | Executar `flutter analyze` e `flutter test` a cada push e PR, incluindo implementação do workflow e correção das falhas iniciais. |
| 7 | Atualizar o README com os artefatos do Sprint 2 | Documentação | 3 | Must | Entrega obrigatória; reúne backlog, DoD, smells, links e instruções de teste. |
| 8 | Vídeo e `.zip` de entrega | Entrega | 2 | Must | Entrega prevista até 03/11; dependia das histórias concluídas. |
| 9 | Proteção da branch `main` | Técnica | 1 | Should | Configuração rápida no GitHub para reforçar revisão; o processo também depende de a equipe cumprir a regra. |
| 10 | Smells adicionais além dos três | Dívida técnica | 3 | Could | Somente se sobrasse tempo; não era exigido e poderia atrasar a entrega. |
| 11 | Funcionalidades novas fora do pedido do cliente | Funcional | 21 | Won't | Fora do escopo do Sprint 2; não entra no total. |

**Total estimado:** 34 pontos, soma dos itens 1 a 10. O item 11 não entra no total.

### Definition of Done

Uma história só é considerada pronta quando:

- Tem teste automatizado cobrindo o caminho principal.
- O teste de correção de bug falhava antes da correção e passa depois.
- Não introduz code smell conhecido.
- Foi revisada por pelo menos um colega, com comentários registrados no Pull Request.
- Está mergeada na branch principal e o CI passou (`flutter analyze` e `flutter test`).
- Os critérios de aceite foram conferidos pelo Product Owner rodando o app.

### Estado final do Sprint 2

- **Concluído:** US1 (PR #11, commit `7d25008`), US2 (PR #13; teste `cae2c78` → correção `3ca587a` → documentação `00737e2`), os três smells (PRs #8, #9 e #10) e o pipeline de CI (PRs #3 e #7).
- **Não planejado, mas entregue:** correção das abas All/Folder invisíveis após a migração para o Flutter 3.44.9 (PR #14, commit `cc1323a`). O problema apareceu depois da migração e escondia o acesso à criação de pastas; a causa, a correção e o teste estão na seção "Correção não planejada".
- **Revisão e CI:** todos os PRs acima foram mergeados na `main` depois da revisão de um colega e com o CI verde (tabela de Pull Requests abaixo).
- **Sprint Goal:** atingido.

### Catálogo de code smells

Cada smell foi corrigido com um teste de regressão escrito **antes** da mudança (commit `test(...)`), seguido do commit da refatoração/correção. Rode com `flutter test`.
Os links do campo "Arquivo e trecho" apontam para o código **antes** da mudança (commit `6aa039931c3c4ff62e775508f8d3aee072d386b6` da `main`), onde o trecho original pode ser conferido.

#### Smell 1: verificação "está online?" duplicada no feedback ao salvar

| Campo | Descrição |
|---|---|
| **Arquivo e trecho** | [`create_note.dart` linhas 52-64](https://github.com/projetos-faculdade-org/notat/blob/6aa039931c3c4ff62e775508f8d3aee072d386b6/lib/screens/functionalities/create_note.dart#L52-L64) (callback do `CustomAppBar`, após `addDocument`) e [`edit_note.dart` linhas 69-81](https://github.com/projetos-faculdade-org/notat/blob/6aa039931c3c4ff62e775508f8d3aee072d386b6/lib/screens/functionalities/edit_note.dart#L69-L81) (após `updateDocument`). Os dois tinham o mesmo bloco: `if (value != null) feedback = value; else { hasInternet = await Connection.checkInternet(); feedback = hasInternet ? '...' : 'Nota salva localmente...'; }` |
| **Smell** | Código duplicado (*Duplicated Code*): a regra de "está online?" e a mensagem de offline estavam copiadas nas duas telas; mudar uma exigia lembrar da outra. |
| **Refatoração aplicada** | *Extract Function*: a regra foi para `saveFeedback()` em `lib/utils/save_feedback.dart`, com a verificação de internet injetável (`isOnline`, padrão `Connection.checkInternet`). As telas só passam o erro e a mensagem de sucesso. |
| **Teste de regressão** | `test/save_feedback_test.dart`: erro do Firestore é mostrado e a internet nem é verificada; online mostra a mensagem de sucesso de cada tela; offline mostra "Nota salva localmente...". Passa antes e depois da refatoração. |
| **Tipo** | Refatoração (comportamento idêntico). |
| **Commits e PR** | Teste `06ee02c` → refatoração `ec7e9da`; PR [#8](https://github.com/projetos-faculdade-org/notat/pull/8). |

#### Smell 2: escrita no Firebase sem `await` dentro de `try/catch` (erro engolido)

| Campo | Descrição |
|---|---|
| **Arquivo e trecho** | `lib/resources/firstore_folder_methods.dart`: [`addDocToFolder` linhas 42-52](https://github.com/projetos-faculdade-org/notat/blob/6aa039931c3c4ff62e775508f8d3aee072d386b6/lib/resources/firstore_folder_methods.dart#L42-L52) e [`deleteDocFromFolder` linhas 76-86](https://github.com/projetos-faculdade-org/notat/blob/6aa039931c3c4ff62e775508f8d3aee072d386b6/lib/resources/firstore_folder_methods.dart#L76-L86). As duas faziam `_firestore...doc('folders').update({...})` sem `await` dentro de `try { } on FirebaseException catch`. |
| **Smell** | Exceção engolida / operação assíncrona sem `await`: como o `Future` não era aguardado, o `catch` nunca era executado (código morto). A função sempre devolvia `null` (sucesso) e, se o servidor rejeitasse a escrita, a `FirebaseException` escapava como erro assíncrono não tratado, sem nenhum aviso ao usuário. |
| **Correção aplicada** | Não basta colocar `await`: sem internet o `Future` da escrita só termina quando a conexão volta, então a função travaria (mesma conclusão da US1 em `deleteDocsOfFolder`). A escrita continua sem ser aguardada, mas agora passa por `_syncInBackground`, que trata o erro e entrega a mensagem a um `onSyncError` opcional (ou `debugPrint`). `addDocument` e `deleteNote` repassam o `onSyncError`, e `create_note.dart` e `note_cards.dart` mostram a mensagem num snackbar. O `try/catch` morto foi removido. |
| **Teste de regressão** | `test/firestore_folder_methods_test.dart`. **Caminho feliz** (Firestore fake: a nota entra e sai da pasta) e **sem internet** (escrita que nunca termina: a função não pode travar) passam antes e depois. **Servidor rejeita a escrita**: falhava antes (o erro escapava sem tratamento) e passa depois. Depois da correção foi acrescentado um teste que verifica que a mensagem chega em `onSyncError`. |
| **Tipo** | Correção de bug. Por isso os testes de "servidor rejeita" não passam antes: eles provam o bug. O comportamento que já funcionava (sucesso e não travar offline) fica protegido pelos testes que passam antes e depois. |
| **Commits e PR** | Teste `b537329` → correção `c95b672`; PR [#9](https://github.com/projetos-faculdade-org/notat/pull/9). |

#### Smell 3: regra de montagem da nota duplicada

| Campo | Descrição |
|---|---|
| **Arquivo e trecho** | `lib/resources/firestore_methods.dart`: [`addDocument` linhas 22-29](https://github.com/projetos-faculdade-org/notat/blob/6aa039931c3c4ff62e775508f8d3aee072d386b6/lib/resources/firestore_methods.dart#L22-L29) e [`updateDocument` linhas 48-55](https://github.com/projetos-faculdade-org/notat/blob/6aa039931c3c4ff62e775508f8d3aee072d386b6/lib/resources/firestore_methods.dart#L48-L55). As duas montavam a `Note` repetindo `searchableDocument.toLowerCase().replaceAll('\\n', ' ')` e `title.isNotEmpty ? title : 'untitled'`. |
| **Smell** | Código duplicado e regra de domínio no lugar errado (*Duplicated Code* / *Feature Envy*): a regra de como uma nota é normalizada pertence ao model `Note`, mas estava copiada no service. Mudar o título padrão ou a normalização da busca exigia lembrar dos dois métodos. |
| **Refatoração aplicada** | *Extract Method* + *Move Method*: a regra virou a factory `Note.fromEditor(...)` em `lib/models/note.dart`, e `addDocument` e `updateDocument` passam a usá-la. |
| **Teste de regressão** | `test/firestore_methods_note_test.dart` (Firestore fake): em `addDocument` e `updateDocument`, título vazio é salvo como `untitled`, título informado é mantido, e o texto buscável é salvo em minúsculas e sem `\n`. Passa antes e depois da refatoração. |
| **Tipo** | Refatoração (comportamento idêntico). |
| **Commits e PR** | Teste `fee3ace` → refatoração `fdcb433`; PR [#10](https://github.com/projetos-faculdade-org/notat/pull/10). |

### Pull Requests do Sprint 2

| Item | PR | Autor | Revisão registrada no PR | Merge e CI |
|---|---|---|---|---|
| Workflow de CI | [#3](https://github.com/projetos-faculdade-org/notat/pull/3) | `Viniciusthilles` | `BernardoWehmuth`: comentou que validou o fluxo do CI. | Merge por `BernardoWehmuth` (`6aa0399`). 2 checks verdes. |
| Lints e testes automatizados | [#7](https://github.com/projetos-faculdade-org/notat/pull/7) | `Viniciusthilles` | `BernardoWehmuth`: aprovação em comentário detalhado. | Merge por `BernardoWehmuth` (`e550e50`). 2 checks verdes. |
| Smell 1: online feedback | [#8](https://github.com/projetos-faculdade-org/notat/pull/8) | `GustavoSora` | `BernardoWehmuth`: aprovação citando a extração para `saveFeedback()`, `save_feedback_test.dart`, `empty_folder_test.dart` e a migração para o Flutter 3.44.9. | Merge por `BernardoWehmuth` (`10b1742`). 2 checks verdes. |
| Smell 2: firebase sync error | [#9](https://github.com/projetos-faculdade-org/notat/pull/9) | `GustavoSora` | `CesarVinicius4`: aprovou as alterações e registrou que as funcionalidades foram revisadas e estavam funcionando. | Merge por `BernardoWehmuth` (`3f13a8b`). 2 checks verdes. |
| Smell 3: note factory | [#10](https://github.com/projetos-faculdade-org/notat/pull/10) | `GustavoSora` | `ValdeciNovak`: conferiu que o commit do teste de regressão vem antes do commit da refatoração e que `Note.fromEditor` centraliza o código repetido. | Merge por `ValdeciNovak` (`5265d17`). 2 checks verdes. |
| US1: pasta esvaziada | [#11](https://github.com/projetos-faculdade-org/notat/pull/11) | `CesarVinicius4` | `Viniciusthilles`: dois comentários no código (dublê `_SlowServerFirestore` em `test/empty_folder_test.dart` e risco de implementar a classe selada `Query`), sugestões de separar a migração do Flutter e de incluir o critério de aceite na descrição; depois aprovou o PR. | Merge por `BernardoWehmuth` (`908ab62`). Checks verdes. |
| US2: nota offline | [#13](https://github.com/projetos-faculdade-org/notat/pull/13) | `BernardoWehmuth` | `GustavoSora`: aprovou as alterações, destacando que a solução evita travar a interface e duplicar notas (id persistente) e que os testes cobrem falha, reenvio e conteúdo extenso. | Merge por `GustavoSora` (`64d9aa7`). 2 checks verdes. |
| Correção não planejada: abas All/Folder | [#14](https://github.com/projetos-faculdade-org/notat/pull/14) | `BernardoWehmuth` | `GustavoSora`: aprovou as alterações, destacando a correção de compatibilidade com o Material 3 e a extração do `HomeTabBar`, que permite testar o componente isolado. | Merge por `GustavoSora` (`967b94e`). 2 checks verdes. |

As branches dos três smells foram criadas a partir da branch da migração para o Flutter 3.44.9; por isso os PRs #8, #9 e #10 mostram também os commits da migração e o commit da US1 (`fix: notas somem na hora ao esvaziar ou apagar uma pasta`), além das mudanças próprias de cada smell (commits `test(smell-N)` e `refactor/fix(smell-N)` listados no catálogo).

### Integração Contínua

[![Flutter CI](https://github.com/projetos-faculdade-org/notat/actions/workflows/flutter-ci.yml/badge.svg)](https://github.com/projetos-faculdade-org/notat/actions/workflows/flutter-ci.yml)

A cada push e Pull Request, o GitHub Actions roda `flutter analyze` e `flutter test`. Se algum falhar, o pipeline fica vermelho.

Link do pipeline: https://github.com/projetos-faculdade-org/notat/actions/workflows/flutter-ci.yml

- Arquivo versionado: `.github/workflows/flutter-ci.yml`, criado no PR #3.
- Gatilhos: push em qualquer branch, Pull Request para qualquer branch e disparo manual (`workflow_dispatch`).
- Passos: leitura da versão do Flutter em `.fvmrc`, `flutter pub get`, `flutter analyze --no-fatal-infos` e `flutter test`. O `--no-fatal-infos` faz com que avisos de nível "info" não deixem o pipeline vermelho; erros e warnings continuam falhando.
- Validação do pipeline (PR #7): o commit `06a565c` quebrou um teste de propósito e o CI ficou vermelho; o commit `0d17134` corrigiu o teste e o CI voltou a ficar verde.
- Os merges dos PRs #3, #7, #9, #10, #11 e #13 na `main` geraram execuções do CI concluídas com sucesso.
- A execução do merge do PR #14 na `main` foi cancelada pelo próprio workflow, porque o merge do #13 entrou logo em seguida (`cancel-in-progress` cancela a execução anterior da mesma branch). A execução seguinte (#50, commit `64d9aa7`) já inclui as duas mudanças e passou.

### Entrega da US1: notas de uma pasta esvaziada

Entregue no PR [#11](https://github.com/projetos-faculdade-org/notat/pull/11) (commit `7d25008`, `fix: notas somem na hora ao esvaziar ou apagar uma pasta`).

**Sintoma:** ao apagar as notas de uma pasta, elas continuavam na tela por um tempo e só depois sumiam.

**Causa:** o `deleteDocsOfFolder` buscava as notas com `get()` antes de apagar. Essa leitura consulta o servidor primeiro, então nenhuma exclusão começava antes da resposta dele. Como a chamada não tinha `await`, a função ainda devolvia sucesso antes de qualquer nota ser apagada.

**O que a investigação encontrou:**

| Pergunta | Resposta |
|---|---|
| A tela atualiza antes ou depois da exclusão? | Depois. Ela só muda quando um listener do Firestore (`snapshots()`) recebe a alteração, e a exclusão só começava após a resposta do servidor. |
| Há cache, listener ou lista em memória com estado antigo? | Não há lista em memória, e o listener refletia corretamente o que ainda não tinha sido apagado. |
| A exclusão remota era aguardada? | Não. Nem a leitura nem os `delete()` tinham `await`, então o `try/catch` não capturava as falhas e a tela nunca recebia erro. |

**Outros problemas no fluxo antigo:**
- Cada nota era apagada em uma escrita separada, então elas podiam sumir aos poucos.
- O `deleteFolder` esperava a confirmação do servidor antes de apagar as notas. Sem internet, essa espera não terminava.
- O app não tinha a ação de esvaziar uma pasta mantendo a pasta. Ela foi criada como "Empty folder".

**Correção:**
- As notas são lidas do cache local (`Source.cache`), sem esperar o servidor.
- As notas e a lista da pasta são apagadas juntas em um `WriteBatch`. O Firestore aplica a escrita localmente na hora e a tela atualiza pelo listener.
- O fim da escrita não é aguardado, porque sem internet ele só acontece quando a conexão volta. A exclusão fica na fila local e sobrevive ao fechamento do app.
- Se o servidor rejeitar a exclusão, o Firestore desfaz a escrita local, as notas voltam e o app mostra uma mensagem de erro, sem um falso estado de "vazia".

**Limitações:**
- Uma nota criada em outro aparelho que ainda não chegou ao cache local não é apagada.
- Na Web a persistência offline está desligada, então uma exclusão pendente se perde ao recarregar a página.

**Testes:** `test/empty_folder_test.dart` simula um servidor lento ou indisponível (dublê `_SlowServerFirestore`) e falhava antes da correção. A causa foi identificada pela leitura do código e reproduzida nessa simulação. O comportamento offline, a reabertura do app e a rejeição real pelo servidor dependem do SDK do Firestore e precisam ser conferidos em um aparelho.

### Entrega da US2: sincronização das notas escritas offline

Entregue no PR [#13](https://github.com/projetos-faculdade-org/notat/pull/13) (teste `cae2c78` → correção `3ca587a` → documentação `00737e2`).

**Requisito:** a nota escrita sem internet deve chegar ao servidor uma única vez quando a conexão voltar, sem perder conteúdo e sem duplicar.

**O que a verificação encontrou:**

| Pergunta | Antes | Agora |
|---|---|---|
| A nota entra numa fila de pendências? | Sim, na fila local do Firestore (`persistenceEnabled: true`), que fica gravada no aparelho. Mas `addDocument` e `updateDocument` faziam `await set()`, e esse `Future` só termina quando o servidor confirma. Sem internet, a tela de criar/editar ficava travada esperando. | A escrita não é aguardada (`syncInBackground`): a nota aparece na lista na hora, fica na fila e a tela fecha. |
| O envio é repetido em caso de falha? | Sim, o SDK do Firestore reenvia a fila sozinho quando a conexão volta, inclusive depois de fechar e abrir o app. | Igual. Se o servidor **recusar** a escrita (ex.: `permission-denied`), não há reenvio: o SDK desfaz a mudança local e a mensagem aparece num snackbar (`onSyncError`). |
| Existe um identificador que impede duplicar? | Em parte. O id do documento era um UUID, mas gerado **dentro** de `addDocument`, a cada chamada. Com a tela travada offline, tocar em salvar de novo criava outra nota. | O id é gerado uma vez por tela (`CreateNote._noteUid`) e passado para `addDocument(uid: ...)`. Repetir o envio regrava o mesmo documento (`set`), e o `arrayUnion` não repete o id na pasta. |
| O usuário vê que a nota está pendente? | Não. | O card mostra um ícone de nuvem enquanto `metadata.hasPendingWrites` for verdadeiro. As listas usam `snapshots(includeMetadataChanges: true)` para o ícone sumir quando o servidor confirma. |

Ao editar, a troca de pasta agora é **uma** escrita (`arrayRemove` da pasta antiga e `arrayUnion` da nova no mesmo `update`), então a nota não fica fora de todas as pastas se só uma das duas escritas chegar.

**Testes:** `test/offline_note_sync_test.dart` simula a fila do Firestore com um "servidor" separado, para contar quantos envios foram feitos e quantas notas chegaram:
- sem internet, salvar não trava, a nota aparece na lista e fica pendente;
- quando a conexão volta, a nota chega ao servidor uma única vez;
- o conteúdo (acentos, emoji, quebras de linha, formatação, cerca de 46 mil caracteres) chega idêntico;
- o envio falha no meio (o servidor grava, mas a confirmação se perde) e é repetido: continua uma nota só, e a pasta lista o id uma vez;
- salvar a mesma nota duas vezes não cria outra;
- editar offline não trava e a troca de pasta não duplica.

Os testes foram escritos antes da correção (commit `test(...)`). No código antigo todos falhavam porque salvar ficava esperando o servidor (conferido removendo o parâmetro `uid`, que o código antigo não tinha).

**Conferir no aparelho** (a persistência da fila depende do SDK nativo e não roda em teste unitário):
1. Ligar o modo avião, criar uma nota com texto e salvar: a tela fecha, a nota aparece na lista com o ícone de nuvem.
2. Fechar o app pelo gerenciador de tarefas e abrir de novo, ainda em modo avião: a nota continua na lista e com o ícone.
3. Desligar o modo avião: o ícone some. No console do Firebase existe um único documento com o id da nota e o texto completo.

**Limitações:**
- Na Web a persistência offline está desligada: a nota pendente se perde ao recarregar a página.
- Se o servidor recusar a nota, ela some da lista (o SDK desfaz a escrita) e só fica a mensagem de erro.

**Complementos depois do #13:** o botão "Save" ignora novos toques enquanto salva, e apagar uma nota também não espera mais o servidor (`deleteNote`). O caminho completo da nota, as outras causas de ela não subir, o estado de cada funcionalidade e os bugs em aberto estão em [`docs/MAPEAMENTO.md`](docs/MAPEAMENTO.md).

### Correção não planejada: abas All/Folder invisíveis

Entregue no PR [#14](https://github.com/projetos-faculdade-org/notat/pull/14) (refatoração `83dc7f9` → teste `b71b39f` → correção `cc1323a`). O item não estava no backlog planejado: o problema apareceu depois da migração para o Flutter 3.44.9 e impedia o usuário de achar a criação de pastas.

| Campo | Descrição |
|---|---|
| Sintoma | Na tela inicial, as abas All e Folder não apareciam; sem Folder, a ação Add para criar pastas ficava inacessível. |
| Causa | Com Material 3, o indicador da `TabBar` passou a ter, por padrão, a largura do texto da aba (`TabBarIndicatorSize.label`). O `MaterialIndicator` com `horizontalPadding: 75` exige um indicador com mais de 150 px; com "All" (cerca de 30 px) a asserção falhava durante a pintura e a barra inteira não era desenhada. |
| Correção | `indicatorSize: TabBarIndicatorSize.tab` (comportamento de antes da migração) e `dividerColor: Colors.transparent` para remover a linha cinza do Material 3. As abas foram extraídas para o widget `HomeTabBar`, sem mudança de comportamento, para poderem ser testadas sem o Firebase. |
| Teste | `test/home_tab_bar_test.dart`: as abas são desenhadas sem erro em 360, 390 e 430 px de largura, e tocar em "Folder" troca de aba. O teste falhava antes da correção com a mesma asserção vista no navegador. |

### Testes automatizados

A pasta `test/` da `main` contém os arquivos abaixo.

| Arquivo em `test/` | Cobertura | PR |
|---|---|---|
| `empty_folder_test.dart` | US1: esvaziar/excluir pasta com leitura lenta, escrita pendente, rejeição do servidor e falha do cache. | [#11](https://github.com/projetos-faculdade-org/notat/pull/11) |
| `firestore_folder_methods_test.dart` | Smell 2: adicionar/remover nota de pasta, escrita que não pode bloquear offline e encaminhamento de erro de sincronização. | [#9](https://github.com/projetos-faculdade-org/notat/pull/9) |
| `firestore_methods_note_test.dart` | Smell 3: criação/atualização da nota, título padrão e normalização do texto buscável (ajustado no #13 para o id passado por parâmetro). | [#10](https://github.com/projetos-faculdade-org/notat/pull/10), [#13](https://github.com/projetos-faculdade-org/notat/pull/13) |
| `home_tab_bar_test.dart` | Renderização das abas em larguras de telefone e interação da aba Folder. | [#14](https://github.com/projetos-faculdade-org/notat/pull/14) |
| `models_test.dart` | Serialização do modelo `Note` e resultados da exclusão de conta (`DeletionResult`). | [#7](https://github.com/projetos-faculdade-org/notat/pull/7) |
| `offline_note_sync_test.dart` | US2: fila offline, envio/reenvio sem duplicata, preservação do conteúdo e edição offline. | [#13](https://github.com/projetos-faculdade-org/notat/pull/13) |
| `offline_sync_test.dart` | US2, com o dublê `support/offline_firestore.dart`: criar, editar e apagar offline, reenvio sem duplicata e erro do servidor. | — |
| `regex_test.dart` | Validação de e-mail e requisitos de força de senha. | [#7](https://github.com/projetos-faculdade-org/notat/pull/7) |
| `sprint_features_test.dart` | Funcionalidades das sprints anteriores: pastas, abrir nota (inclusive criada offline), limpar todas as notas e excluir meus dados. | — |
| `save_feedback_test.dart` | Smell 1: feedback de erro, salvamento online e salvamento local offline. | [#8](https://github.com/projetos-faculdade-org/notat/pull/8) |
| `widget_test.dart` | Ação e estado desabilitado de `CustomButton`; visibilidade de senha e validação de e-mail em `InputTextField`. | [#7](https://github.com/projetos-faculdade-org/notat/pull/7) |

Para executar todos os testes:

```shell
flutter pub get
flutter test
```

---

## Sprint 3 (N3)
 
### Pedido do cliente
 
**Fala do cliente:** “Escrevi uma nota no celular, sem internet, e quando abri o app em outro aparelho ela não estava lá. Em outro dia apareceu duplicada.”
 
**O que inferimos:** a nota escrita em um aparelho, com ou sem internet, deve aparecer em qualquer outro aparelho da mesma conta, uma única vez e com o conteúdo completo.
 
**O que investigamos:** como a nota é enviada depois de escrita offline e o que impede (ou permite) que ela seja enviada duas vezes. O caminho completo está em docs/MAPEAMENTO.md no repositório.
 
**Parte do pedido já funcionava:** a US2 do Sprint 2 (PR \#13) já resolveu o envio único da nota criada offline. Seguindo a regra da N3, esses itens entram no backlog como prontos, com o teste que comprova, e a equipe assumiu os outros itens do pedido (seção Backlog do Sprint 3).
 
### User Story do Sprint 3
 
**US3: Nota sincronizada entre aparelhos**
 
**Como** usuário do NOtat, **quero** que a nota que escrevi em um aparelho, com ou sem internet, apareça em qualquer outro aparelho da minha conta uma única vez e com o conteúdo completo, **para** não perder notas nem ter notas repetidas.
 
**Critérios de aceite:**
 
- Dado que o usuário escreve uma nota sem internet, quando a conexão volta, então a nota é enviada ao servidor uma única vez e aparece no outro aparelho.
- Dado que a tela de salvar está aberta, quando o usuário toca em “Save” mais de uma vez, então existe uma única nota.
- Dado que o envio falhou no meio, quando o app envia de novo, então a nota não é duplicada.
- Dado que a nota tem texto e está em uma pasta, quando ela é sincronizada, então o conteúdo chega completo e a nota aparece na pasta certa.
- Dado que a nota ainda não foi confirmada pelo servidor, quando o usuário olha a lista, então o card mostra que ela está aguardando sincronização.
- Dado que o usuário apaga ou edita uma nota sem internet, quando ele salva, então a tela não trava e a mudança sobe quando a conexão volta.
**Verificação INVEST:**
 
| **Critério** | **Resultado** | **Justificativa**                                                                                                             |
|--------------|---------------|-------------------------------------------------------------------------------------------------------------------------------|
| Independente | Sim           | O envio único já foi entregue na US2 (N2). Os itens que faltam não dependem de outra história.                                |
| Negociável   | Sim           | A forma de evitar a duplicata (id gerado no aparelho, upsert, envio em lote) foi decidida pela equipe depois de ler o código. |
| Valiosa      | Sim           | O usuário não perde notas nem vê notas repetidas em outro aparelho.                                                           |
| Estimável    | Sim           | A causa foi encontrada no código antes da estimativa, o que reduziu a incerteza.                                              |
| Pequena      | Sim           | Cabe no sprint. A parte maior (envio único) já estava pronta.                                                                 |
| Testável     | Sim           | Cada critério vira um teste automatizado com o dublê que simula o aparelho offline e o servidor.                              |
 
### Plano do release
 
**Objetivo do release:** a nota escrita em qualquer aparelho, com ou sem internet, aparece em todos os aparelhos da conta uma única vez e completa.
 
**MVP (o mínimo que resolve o pedido):**
 
| **\#** | **Item do MVP**                                                                            | **MoSCoW** | **Justificativa**                                                                              | **Situação**                  |
|--------|--------------------------------------------------------------------------------------------|------------|------------------------------------------------------------------------------------------------|-------------------------------|
| 1      | Nota criada offline é enviada uma única vez ao reconectar (id gerado no aparelho + upsert) | Must       | É o centro do pedido: a nota não aparecia ou aparecia duplicada.                               | Pronto na N2 (PR \#13)        |
| 2      | Salvar offline não trava a tela e o “Save” ignora toques repetidos                         | Must       | A tela travada era o que levava o usuário a salvar de novo e criar a duplicata.                | Feito no Sprint 3             |
| 3      | Ícone de “aguardando sincronização” até o servidor confirmar                               | Must       | O cliente quer saber se a nota subiu. A nota só aparece como enviada depois da confirmação.    | Pronto na N2 (PR \#13)        |
| 4      | Apagar e editar nota offline sem travar                                                    | Should     | Mesmo defeito do item 2 em outras telas. Não impede o pedido principal, mas o usuário percebe. | Feito no Sprint 3             |
| 5      | Nota e lista da pasta no mesmo envio (WriteBatch) e funcionando sem o documento de pastas  | Should     | Hoje são duas escritas: o outro aparelho pode ver a nota um instante fora da pasta.            | Fica para depois (ver abaixo) |
| 6      | Mapeamento das funcionalidades e do que não funciona                                       | Must       | Pedido da professora. Dá à equipe a lista do que falta corrigir.                               | Feito (docs/MAPEAMENTO.md)    |
 
**O que fica para depois e por quê:**
 
- **Envio em lote de nota e pasta (item 5):** muda o teste do PR \#13, que hoje exige duas escritas. A equipe precisa combinar a mudança com o autor antes.
- **Persistência offline na Web:** foi desligada em uma sprint anterior por problemas na Web. O pedido do cliente é no celular.
- **Aviso ao sair da conta com notas pendentes:** a nota só sobe quando a mesma conta entra de novo no mesmo aparelho. Caso raro, precisa de teste em aparelho.
- **Outros bugs do mapeamento** (limpar todas as notas sem confirmação, app que fecha sem o documento de pastas, pasta com “.” no nome, entre outros): não fazem parte do pedido deste cliente.
### Sprint 3
 
**Sprint Goal:** a nota escrita sem internet aparece no outro aparelho da conta uma única vez e completa, e salvar, editar ou apagar sem internet nunca trava a tela.
 
**Papéis no Sprint 3** (quem ainda não foi PO ou SM assume agora):
 
| **Papel**          | **Integrante**                                                 |
|--------------------|----------------------------------------------------------------|
| Product Owner (PO) | Vinicius Eduardo Thilles                                       |
| Scrum Master (SM)  | César Vinícius Micheluzzi                                      |
| Desenvolvedores    | Bernardo Wehmuth, Gustavo Henrique Sora e Valdeci Novak Junior |
 
**Backlog do Sprint 3** (pontos votados no Planning Poker, com as cartas reveladas ao mesmo tempo):
 
| **\#** | **Item**                                                        | **Tipo**           | **Planning Poker** | **MoSCoW** | **Responsável**                                   |
|--------|-----------------------------------------------------------------|--------------------|--------------------|------------|---------------------------------------------------|
| 1      | notat-1: Testar funcionalidades implementadas                   | Qualidade          | 21                 | Must       | Gustavo                                           |
| 2      | notat-2: Gravar vídeo da aplicação                              | Entrega            | 13                 | Must       | César                                             |
| 3      | notat-3: Prova de testes passando                               | Qualidade          | 8                  | Must       | Valdeci                                           |
| 4      | notat-4: Verificar funcionalidades que não funcionam            | Documentação       | 13                 | Must       | Bernardo                                          |
| 5      | notat-5: Compactar projeto em zip para envio                    | Entrega            | 13                 | Must       | César e Vinicius                                  |
| 6      | notat-6: Readme                                                 | Documentação       | 8                  | Must       | César e Vinicius                                  |
| 7      | notat-7: Montar planning poker                                  | Planejamento       | 3                  | Must       | César e Vinicius                                  |
| 8      | notat-8: Escrever a User Story                                  | Planejamento       | 8                  | Must       | César e Vinicius                                  |
| 9      | notat-9: Investigar o envio de notas criadas offline            | História (cliente) | 13                 | Must       | Gustavo                                           |
| 10     | notat-10: Corrigir nota offline que não chega em outro aparelho | História (cliente) | 13                 | Must       | Gustavo                                           |
| 11     | notat-11: Corrigir notas duplicadas na sincronização            | História (cliente) | 21                 | Must       | Gustavo                                           |
| 12     | notat-12: Testes da história do cliente                         | Qualidade          | 13                 | Must       | Gustavo                                           |
| 13     | notat-13: Item de reuso: teste de regressão antes da mudança    | Dívida técnica     | 8                  | Must       | Bernardo                                          |
| 14     | notat-14: Item de reuso: aplicar padrão de projeto              | Dívida técnica     | 8                  | Must       | Bernardo                                          |
| 15     | notat-15: Pull Requests revisados e CI passando                 | Qualidade          | 8                  | Must       | Equipe                                            |
| 16     | notat-16: Plano do release (MoSCoW)                             | Planejamento       | 5                  | Must       | César e Vinicius                                  |
| 17     | notat-17: Prints para o README                                  | Entrega            | 5                  | Must       | César e Vinicius                                  |
| 18     | notat-18: Roteiro do vídeo e link no README                     | Entrega            | 8                  | Must       | César e Vinicius                                  |
| –      | Bugs do mapeamento fora do pedido                               | Funcional          | –                  | Won't      | Fora do pedido deste sprint (não entra no total). |
 
Total estimado: 189 pontos.
 
#### Definition of Done (DoD)
 
Uma história só é considerada pronta quando:
 
- Tem teste automatizado cobrindo o caminho principal;
- O teste de correção de bug falhava antes da correção e passa depois;
- Não introduz code smell conhecido;
- Foi revisada por pelo menos um colega, com comentários registrados no pull request;
- Está mergeada na branch principal e o CI passou (flutter analyze e flutter test);
- O que já funcionava na N1 e na N2 continua funcionando (todos os testes passando);
- Os critérios de aceite foram conferidos pelo PO rodando o app em emulador ou aparelho.
### Itens do pedido que já funcionavam
 
A regra da N3 pede que o que já funciona entre no backlog como pronto, com o teste que comprova. Estes critérios da US3 já estavam atendidos pela US2 do Sprint 2:
 
| **Critério já atendido**                                 | **Teste que comprova**                                                                                                                                                                                             |
|----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nota offline é enviada uma única vez ao reconectar       | test/offline_note_sync_test.dart: “quando a conexao volta, a nota e enviada ao servidor uma unica vez”; test/offline_sync_test.dart: “e enviada ao reconectar” (único teste novo que já passava no código antigo). |
| Reenvio após falha não duplica                           | test/offline_note_sync_test.dart: “o envio falha no meio e e repetido: a nota nao duplica”.                                                                                                                        |
| Conteúdo chega completo                                  | test/offline_note_sync_test.dart: “o conteudo chega completo ao servidor” (acentos, emoji, cerca de 46 mil caracteres).                                                                                            |
| Salvar de novo com o mesmo id não cria outra nota        | test/offline_note_sync_test.dart: “salvar a mesma nota de novo (mesmo id) nao cria outra”.                                                                                                                         |
| Nota pendente aparece com ícone até o servidor confirmar | Conferência no aparelho (passo a passo no README).                                                                                                                                                                 |
 
### Entrega da US3: nota sincronizada entre aparelhos
 
Feita na branch fix/sync-notas-offline (testes 540815d e c93ffab - correção 6bcb419 - documentação 51eae9d - merge da main 44b04ca). PR: \#15 (fix/sync-notas-offline - main), revisado e aprovado por Valdeci Novak Junior (ValdeciNovak).
 
- **Caminho da nota:** a nota fica no cache local do Firestore (persistenceEnabled: true em main.dart). O próprio SDK guarda a escrita numa fila no aparelho e a envia quando a conexão volta. Nenhum código do app dispara o envio; o connectivity_plus só escolhe a mensagem mostrada.
- **Causa da duplicata:** addDocument fazia await na escrita, e esse Future só termina quando o servidor confirma. Sem internet a tela ficava parada depois do “Save”. O usuário tocava de novo e cada toque gerava um UUID novo, ou seja, uma nota nova na fila. (Corrigido na N2 com o id gerado uma vez por tela.)
- **Causas de a nota não aparecer no outro aparelho:** nota e lista da pasta sobem em escritas separadas (a nota pode subir fora da pasta se o documento de pastas não existir); na Web a fila fica só na memória e se perde ao recarregar; se o usuário sai da conta antes de sincronizar, a nota só sobe quando a mesma conta entrar de novo no mesmo aparelho.
- **O que o Sprint 3 acrescentou:** o “Save” das telas de criar e editar ignora novos toques enquanto salva (\_saving); deleteNote não espera mais o servidor e não trava offline (syncInBackground), com o erro do servidor indo para um snackbar.
- **Testes:** test/offline_sync_test.dart usa o dublê test/support/offline_firestore.dart, que separa o cache do aparelho do servidor e guarda as escritas numa fila que só sobe ao reconectar. Cobre: salvar sem travar, nota pendente até reconectar, envio ao reconectar, conteúdo completo na pasta certa, erro do servidor em onSyncError, salvar duas vezes sem duplicar, editar e trocar de pasta offline, e apagar offline. Antes da correção, só “e enviada ao reconectar” passava; os demais davam TimeoutException ou encontravam 2 notas.
- **Limitações:** nota e pasta ainda são duas escritas; Web sem persistência offline; notas pendentes presas à conta que as criou.
### Item de reuso: padrão de projeto
 
As tarefas notat-13 e notat-14 (item de reuso) não foram concluídas no Sprint 3. O padrão escolhido e o lugar onde será aplicado estão no quadro abaixo; o código ainda não foi feito. O quadro resume a aplicação:
 
| **Campo**         | **Descrição**                                                                                                                                                                                                                            |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Padrão            | Adapter.                                                                                                                                                                                                                                 |
| Problema real     | Os testes precisam simular o Firestore com três dublês diferentes (\_SlowServerFirestore, \_Network e OfflineFirestore), todos implementando classes seladas do SDK (subtype_of_sealed_class). Cada mudança no SDK pode quebrar os três. |
| Onde aplicar      | Uma interface do app para gravar notas e pastas (salvar, apagar, mover de pasta), com um adaptador que traduz para o Firestore. FirestoreService passa a depender da interface.                                                          |
| Teste que protege | Previsto: test/note_repository_test.dart, com testes de regressão sobre FirestoreService (salvar, apagar e mover nota de pasta), escrito e passando antes da refatoração. Ainda não implementado.                                       |
| Commits e PR      | Sem PR: o item não foi concluído no Sprint 3 (ver Resultado do Sprint 3).                                                                                                                                                                |
 
### Conferência do que já funcionava (N1 e N2)
 
Antes do vídeo, todos os testes foram rodados. O arquivo test/sprint_features_test.dart foi criado para conferir funcionalidades das sprints anteriores que não tinham teste: criar pasta, nota entrando e saindo da pasta, abrir nota (inclusive criada offline, antes de sincronizar), limpar todas as notas, contar notas e excluir meus dados, inclusive com mais de 500 documentos (vários lotes). Todos passaram sem precisar de correção.
 
**Resultado:** 78 testes passando no commit 44b04ca (flutter test), sem erros nem warnings no flutter analyze.
 
### O que não funciona
 
Levantado em docs/MAPEAMENTO.md, pela leitura do código e pelos testes. “Provável” indica que ainda não foi conferido em aparelho.
 
| **\#** | **Problema**                                                                         | **Efeito**                                                 | **Situação**                  |
|--------|--------------------------------------------------------------------------------------|------------------------------------------------------------|-------------------------------|
| 1      | Nota e lista da pasta sobem em escritas separadas                                    | Nota pode aparecer fora da pasta no outro aparelho         | Em parte corrigido            |
| 2      | “Clear All notes” não pede confirmação, não aguarda as exclusões e espera o servidor | Offline nada é apagado até reconectar; um toque apaga tudo | Confirmado no código          |
| 3      | Providers guardam o uid de quem entrou primeiro                                      | Ao trocar de conta, pode mostrar erro ou dados antigos     | Provável                      |
| 4      | Nome de pasta com “.” vira caminho aninhado                                          | Pasta “a.b” aparece como “a”                               | Confirmado no código          |
| 5      | Sem o documento de pastas, a aba Folder chama exit(0)                                | App fecha sozinho                                          | Confirmado no código          |
| 6      | Cadastro fecha a tela mesmo com erro                                                 | Usuário perde o que digitou                                | Confirmado no código          |
| 7      | Login de conta não verificada deixa o botão desabilitado                             | Precisa sair da tela para tentar de novo                   | Confirmado no código          |
| 8      | EditNote recria os controllers a cada build                                          | Vazamento de memória; pode perder texto digitado           | Provável                      |
| 9      | Em release, qualquer erro de Flutter fecha o app (exit(1))                           | App fecha sem aviso                                        | Confirmado no código          |
| 10     | Web sem persistência offline                                                         | Nota offline se perde ao recarregar                        | Confirmado (decisão anterior) |
| 11     | Não existe tela de busca, embora o texto buscável seja salvo                         | Funcionalidade inexistente                                 | Confirmado                    |
 
### Pull Requests do Sprint 3
 
| **\#** | **Item**                                                                                               | **PR**     | **Autor**   | **Revisão registrada no PR**                                                                      | **Merge e CI**                                                              |
|--------|--------------------------------------------------------------------------------------------------------|------------|-------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| 1      | US3: nota sincronizada entre aparelhos (Save sem toques repetidos, apagar offline, testes, mapeamento) | \#15       | GustavoSora | ValdeciNovak (Valdeci): aprovou após analisar as alterações; sem problemas que impedissem o merge | Mergeado na main (a17ae99); CI com 2 checks passando                        |
| 2      | Item de reuso                                                                                          | Não aberto | —           | —                                                                                                 | Não concluído no Sprint 3                                                   |
| 3      | README Sprint 3                                                                                        | Não aberto | —           | —                                                                                                 | Feito neste README |
 
### Testes automatizados
 
A pasta test/ contém os arquivos abaixo. Para rodar: flutter pub get e depois flutter test.
 
| **Arquivo**                             | **O que cobre**                                                                                                                           | **Origem** |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|------------|
| test/offline_sync_test.dart             | US3: salvar, editar e apagar offline sem travar, envio ao reconectar, conteúdo completo, salvar duas vezes sem duplicar, erro do servidor | Sprint 3   |
| test/sprint_features_test.dart          | Funcionalidades da N1 e N2: pastas, abrir nota, limpar notas, excluir meus dados                                                          | Sprint 3   |
| test/support/offline_firestore.dart     | Dublê: cache do aparelho, servidor e fila de escritas                                                                                     | Sprint 3   |
| test/offline_note_sync_test.dart        | US2: envio único, reenvio sem duplicata, conteúdo completo, edição offline                                                                | \#13       |
| test/empty_folder_test.dart             | US1: esvaziar pasta com servidor lento ou indisponível                                                                                    | \#11       |
| test/home_tab_bar_test.dart             | Abas All/Folder desenhadas sem erro e troca de aba                                                                                        | \#14       |
| test/save_feedback_test.dart            | Smell 1: mensagem ao salvar                                                                                                               | \#8        |
| test/firestore_folder_methods_test.dart | Smell 2: escritas na lista de pastas                                                                                                      | \#9        |
| test/firestore_methods_note_test.dart   | Smell 3: montagem da nota                                                                                                                 | \#10, \#13 |
| test/regex_test.dart                    | Validação de email e senha                                                                                                                | \#7        |
| test/models_test.dart                   | Models Note e DeletionResult                                                                                                              | \#7        |
| test/widget_test.dart                   | Componentes CustomButton e InputTextField                                                                                                 | \#7        |
 
### Prints
 
**Votação do Planning Poker** (com os votos de todos):
 
![Votação do Planning Poker]
<img width="1031" height="682" alt="image" src="https://github.com/user-attachments/assets/5456b6fc-436a-45e4-8ca4-a46c0c3ef957" />

 
**Resultado dos testes** (flutter test passando):
 
![CI do PR #15: job Analyze & Test passou (78 testes)]
<img width="809" height="400" alt="image" src="https://github.com/user-attachments/assets/9a0b832b-f2eb-4c93-a1ae-f923a75e34bf" />

 
*CI do PR #15 (commit 44b04ca): o job “Analyze & Test”, que roda flutter analyze e flutter test, passou (78 testes).*
 
### Resultado do Sprint 3
 
**Sprint Goal atingido?** Sim, para a história do cliente (o item de reuso ficou de fora). Pelos testes automatizados, a nota escrita offline sobe uma única vez e completa, e salvar, editar e apagar offline não travam a tela.
 
**O que ficou de fora e por quê:**
 
- Nota e pasta no mesmo envio: muda o teste da N2 e precisa ser combinado com o autor.
- Persistência offline na Web e aviso ao sair com notas pendentes: fora do pedido, que é no celular.
- Bugs do mapeamento que não fazem parte do pedido (tabela “O que não funciona”).
- Item de reuso (padrão Adapter, notat-13 e notat-14): não deu tempo de concluir no sprint; fica para o próximo, com o teste de regressão escrito antes da mudança.
**Link do vídeo:** [https://drive.google.com/file/d/1YPIlD1zl09-hEJ6K8yUH9KIk5xnpxdRL/view?usp=sharing](https://drive.google.com/file/d/1YPIlD1zl09-hEJ6K8yUH9KIk5xnpxdRL/view?usp=sharing)
 
