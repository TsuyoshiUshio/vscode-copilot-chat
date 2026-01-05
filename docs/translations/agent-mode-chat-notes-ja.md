# Agent mode 解説メモ（今回の会話まとめ）

このドキュメントは、今回の会話で共有した内容（解説・コードポインタ・読み進め方の提案）を、後から参照しやすいように 1 つにまとめたものです。

対象リポジトリ: vscode-copilot-chat

---

## 0. 目的（最初に全体像）

- Agent mode の「入口 → intent 選択 → エージェントループ（tool calling loop） → コンテキスト管理（含める/含めない）」を一望できるようにする。
- TypeScript 初心者でも追えるように、DI（依存性注入）・イベント（Event）・サービス登録（SyncDescriptor）などの周辺要素も簡潔に整理する。

---

## 1. 拡張の起動と Contribution

### 1.1 起動（baseActivate）
- 共通起動ロジック: [src/extension/extension/vscode/extension.ts](src/extension/extension/vscode/extension.ts)
  - `baseActivate(configuration)` が DI 構築、contribution 起動、activation blocker 待機などの土台。

### 1.2 Node/Web の分類（Extension Host の違い）
同じ拡張でも「どこでコードが実行されるか」で実装が分かれます。

- Node.js Extension Host 用エントリ:
  - [src/extension/extension/vscode-node/extension.ts](src/extension/extension/vscode-node/extension.ts)
  - Node でしかできない処理（`require()`、`.env` 読み込み等）を扱える。
- Web(worker) Extension Host 用エントリ:
  - [src/extension/extension/vscode-worker/extension.ts](src/extension/extension/vscode-worker/extension.ts)
  - Web Worker 実行。Node API は原則使えない。

補足: 今回話題にした `configureDevPackages` は Node 側だけに存在。

### 1.3 configureDevPackages の実体
- Node 側で `baseActivate({ ..., configureDevPackages })` として渡される。
  - [src/extension/extension/vscode-node/extension.ts](src/extension/extension/vscode-node/extension.ts)
- 役割:
  - 開発時のみ `source-map-support` を入れる
  - `.env` を読む（dotenv）
  - 失敗しても起動を壊さないように `try/catch` で囲う

---

## 2. ActivationBlocker（「認証が確定するまで待つ」）

### 2.1 何をしているか
- `DeferredPromise` を使って「あとから resolve できる Promise」を作り、contribution の `activationBlocker` として公開。
- 認証トークンが存在する/変化したタイミングで `complete()` して「待ち」を解除。

典型箇所:
- `ConversationFeature.activationBlocker` の作成・解除:
  - [src/extension/conversation/vscode-node/conversationFeature.ts](src/extension/conversation/vscode-node/conversationFeature.ts)

### 2.2 どこで待っているか
- `baseActivate()` は contributions を作った後、activation blocker を待つ。
  - 起動側: [src/extension/extension/vscode/extension.ts](src/extension/extension/vscode/extension.ts)
  - 集約・待機: [src/extension/common/contributions.ts](src/extension/common/contributions.ts)
  - `Promise.allSettled` なので「全部の blocker が落ち着くまで」待つが、reject があっても待機自体は完走する。

---

## 3. Stable/Insiders 判定と Pre-release ガード

### 3.1 なぜ appName を複数条件で見るのか
- “Insiders でない”だけでは「Stable」とは限らないため。
- `Exploration` や `OSS` など、Stable 以外の配布形態が複数ある。

### 3.2 “stable VS Code で pre-release 拡張を起動しない”理由
- Stable ユーザーに実験版を誤って動かしたくない（安定性・サポート負荷・API差分など）。
- `setContext` を使って UI 側で「リリース版へ切り替えて」等を誘導し、早期 return する。

該当: [src/extension/extension/vscode/extension.ts](src/extension/extension/vscode/extension.ts)

---

## 4. DI（InstantiationService）とサービス登録

### 4.1 InstantiationService とは
- この拡張の DI（依存性注入）コンテナ。
- `createInstance(SomeClass)` のとき、constructor の `@IService` を見てサービスを自動注入する。

土台:
- DI 生成: [src/extension/extension/vscode/extension.ts](src/extension/extension/vscode/extension.ts)
- ビルダー: [src/util/common/services.ts](src/util/common/services.ts)

### 4.2 createInstantiationService の流れ
- `InstantiationServiceBuilder` を作る
- `configuration.registerServices(builder, context)` でサービス登録
- `seal()` で確定（DIコンテナ本体）
- `IIgnoreService.init()` を invokeFunction 内で「ブロックせずにウォームアップ」

該当: [src/extension/extension/vscode/extension.ts](src/extension/extension/vscode/extension.ts)

### 4.3 なぜ invokeFunction で包むのか
- `builder` 側の “accessor” は登録用。
- `invokeFunction(accessor => ...)` の accessor は ServicesAccessor（解決済みサービス取得用）。
- 型・役割が違うので、`invokeFunction` で「解決済みサービスへアクセスするスコープ」を作っている。

### 4.4 IIgnoreService だけ先に init する理由
- ignore は後段の「参照/検索/収集」の正確性・効率に効く基盤。
- ただし起動を遅くしたくないので `await` せずに先行実行（ウォームアップ）。

### 4.5 registerServices の実装
- 共通（node/web）: [src/extension/extension/vscode/services.ts](src/extension/extension/vscode/services.ts)
- Node 追加: [src/extension/extension/vscode-node/services.ts](src/extension/extension/vscode-node/services.ts)
- Web 追加: [src/extension/extension/vscode-worker/services.ts](src/extension/extension/vscode-worker/services.ts)

### 4.6 SyncDescriptor とは / なぜ SyncDescriptor なのか
- `SyncDescriptor<T>` は「後で同期的に new するための設計図」。
- 起動時に全サービスを即時生成せず、必要になった時に DI が ctor と引数で生成できる。

定義: [src/util/vs/platform/instantiation/common/descriptors.ts](src/util/vs/platform/instantiation/common/descriptors.ts)

---

## 5. TypeScript 文法メモ（今回の質問範囲）

### 5.1 タプル配列 `([A, B][])`
- `[A, B]` は「2要素で型と順番が固定」のタプル。
- `X[]` は配列。
- よって `([A, B][])` は「タプルの配列」。

例（概念）:
- `Array<[ServiceIdentifier, unknown]>`

### 5.2 `??`（Nullish coalescing）
- `a ?? b` は `a` が `null/undefined` のときだけ `b` を使う。

### 5.3 `coalesce` と型ガード `(e): e is T => ...`
- `e is T` は TypeScript の type predicate。
- `filter` の結果型を `T[]` に絞るために使う。

注意:
- 実装は `!!e` なので `0` / `''` / `false` も落ちる（falsy 除去）。

定義: [src/util/vs/base/common/arrays.ts](src/util/vs/base/common/arrays.ts)

### 5.4 Event.chain / map
- `Event.chain(event, $ => $.filter(...).map(...))` でイベントをフィルタ・変換。
- ここでの `map` は「配列の map」ではなく「イベント値を変換する map」。

---

## 6. Chat / Request / References

### 6.1 request とは
- VS Code から participant handler に渡される「1 回のチャット要求（ChatRequest）」。
- pause などのイベントは `{ request, isPaused }` 形式で来るため、`e.request === request` で「今のリクエストだけ」を関連付けできる。

### 6.2 references はどう生成される？
- 通常は拡張が文字列をパースして生成するのではなく、VS Code 側が構造化して participant に渡す。
- 拡張は受け取った `request.references` を sanitize（ignore 除去）したり、range を使って本文置換したりする。

代表:
- sanitize: [src/extension/prompt/node/chatParticipantRequestHandler.ts](src/extension/prompt/node/chatParticipantRequestHandler.ts)

例外:
- 外部テキストから references を復元する用途（Copilot CLI 等）: [src/extension/agents/copilotcli/common/copilotCLIPrompt.ts](src/extension/agents/copilotcli/common/copilotCLIPrompt.ts)

---

## 7. Intent / Command / handleRequest と invoke の二重ルート

### 7.1 Intent とは
- 「Ask/Edit/Fix/Explain…」のような処理ルート。
- “種類名”としての enum と、“処理本体”としての `IIntent` がある。

定義:
- enum: [src/extension/common/constants.ts](src/extension/common/constants.ts)
- interface: [src/extension/prompt/node/intents.ts](src/extension/prompt/node/intents.ts)

### 7.2 なぜ handleRequest がある intent と無い intent があるのか
- `handleRequest?` は「共通パイプラインに載せにくい intent の脱出口」。
- 既存実装との共存/段階移行、特殊な確認UI（confirmation）や編集適用などの理由で、intent が全処理を握りたい場合がある。
- ない場合は `DefaultIntentRequestHandler` の標準ルート（invoke → tool loop）に乗る。

分岐点:
- [src/extension/prompt/node/chatParticipantRequestHandler.ts](src/extension/prompt/node/chatParticipantRequestHandler.ts)

### 7.3 CommandDetails は何が入る？
- intent の `id/description/locations/commandInfo` から `CommandService` が組み立てる。

定義:
- [src/extension/prompt/node/intentRegistry.ts](src/extension/prompt/node/intentRegistry.ts)

生成:
- [src/extension/commands/node/commandService.ts](src/extension/commands/node/commandService.ts)

---

## 8. Agent mode の実行フロー（全体像）

### 8.1 Agent intent はどれ？
- `Intent.Agent = 'editAgent'`
  - [src/extension/common/constants.ts](src/extension/common/constants.ts)
- 実装: `AgentIntent`
  - [src/extension/intents/node/agentIntent.ts](src/extension/intents/node/agentIntent.ts)
- 登録: allIntents
  - [src/extension/intents/node/allIntents.ts](src/extension/intents/node/allIntents.ts)
- participant 側の紐付け（edits agent のデフォルト intent）:
  - [src/extension/conversation/vscode-node/chatParticipants.ts](src/extension/conversation/vscode-node/chatParticipants.ts)

### 8.2 入口→実行（ステップ）
1. participant handler が呼ばれる
2. `ChatParticipantRequestHandler.getResult()` が sanitize/intent 選択
3. Agent は `handleRequest` ルート
4. `EditCodeIntent.handleRequest` で confirmation（適用OK）なら適用して終了、そうでなければ標準の edit/agent 実行へ
5. 最終的に `DefaultIntentRequestHandler` に合流して tool calling loop を回す

中心:
- 入口: [src/extension/prompt/node/chatParticipantRequestHandler.ts](src/extension/prompt/node/chatParticipantRequestHandler.ts)
- Agent: [src/extension/intents/node/agentIntent.ts](src/extension/intents/node/agentIntent.ts)
- Edit: [src/extension/intents/node/editCodeIntent.ts](src/extension/intents/node/editCodeIntent.ts)
- 標準実行: [src/extension/prompt/node/defaultIntentRequestHandler.ts](src/extension/prompt/node/defaultIntentRequestHandler.ts)

---

## 9. ToolCallingLoop（エージェントループ）

### 9.1 ループの骨格
- `run()` が反復
- `runOne()` が 1 回分（prompt → LLM → toolCalls → 次反復の準備）

本体:
- [src/extension/intents/node/toolCallingLoop.ts](src/extension/intents/node/toolCallingLoop.ts)

### 9.2 runOne のどこで LLM を呼ぶ？
- `runOne()` 内の `await this.fetch(...)`。
- `fetch` は abstract で、具象実装が実際の LLM API 呼び出しを行う。

具象（Agent の通常ルート）:
- `DefaultToolCallingLoop.fetch()` → `endpoint.makeChatRequest2(...)`
  - [src/extension/prompt/node/defaultIntentRequestHandler.ts](src/extension/prompt/node/defaultIntentRequestHandler.ts)

### 9.3 ツール実行と結果の再投入
- ツール呼び出し結果は「tool メッセージとして次のプロンプトに埋め戻し」される。
- tool 結果はトークンでトリミングされる（長文対策）。

該当:
- [src/extension/prompts/node/panel/toolCalling.tsx](src/extension/prompts/node/panel/toolCalling.tsx)

---

## 10. コンテキストマネジメント（含める/含めない）

### 10.1 分離の基本
- 短期: 今回の入力・直近の tool results・直近の参照
- 中期: 会話履歴（Turn）・方針
- 長期: 検索/索引（必要なチャンクだけ tool で取得）

中核:
- [src/extension/prompts/node/agent/agentPrompt.tsx](src/extension/prompts/node/agent/agentPrompt.tsx)
- [src/extension/intents/node/agentIntent.ts](src/extension/intents/node/agentIntent.ts)

### 10.2 “含めない”ための具体策
- ignore 対象の references を落とす
  - [src/extension/prompt/node/chatParticipantRequestHandler.ts](src/extension/prompt/node/chatParticipantRequestHandler.ts)
- omitted references を UI に明示
  - [src/extension/prompt/node/defaultIntentRequestHandler.ts](src/extension/prompt/node/defaultIntentRequestHandler.ts)
- tool 結果のトークン・トリミング
  - [src/extension/prompts/node/panel/toolCalling.tsx](src/extension/prompts/node/panel/toolCalling.tsx)

### 10.3 ツール定義を「全部渡さない」工夫
- 入口は `DefaultToolCallingLoop.getAvailableTools()`。
- tool grouping（仮想ツール）でサブセットを作って LLM に渡す。

該当:
- 選定入口: [src/extension/prompt/node/defaultIntentRequestHandler.ts](src/extension/prompt/node/defaultIntentRequestHandler.ts)
- grouping 本体: [src/extension/tools/common/virtualTools/toolGrouping.ts](src/extension/tools/common/virtualTools/toolGrouping.ts)

### 10.4 Embedding によるランキング（関連ツール Top N）
- クエリ embedding と、各ツールの embedding（`tool.name + "\n\n" + tool.description`）を比較。
- 類似度は内積（dot product）で並べる。
- 上位（例: 10件）を “predicted relevancy” グループとして優先的に展開。

該当:
- predicted tools 作成: [src/extension/tools/common/virtualTools/virtualToolGrouper.ts](src/extension/tools/common/virtualTools/virtualToolGrouper.ts)
- tool embeddings: [src/extension/tools/common/virtualTools/toolEmbeddingsComputer.ts](src/extension/tools/common/virtualTools/toolEmbeddingsComputer.ts)
- ranking（内積）: [src/platform/embeddings/common/embeddingsComputer.ts](src/platform/embeddings/common/embeddingsComputer.ts)

---

## 11. SearchPanelCommands / ToolsContribution / Memory

### 11.1 SearchPanelCommands（検索 UI のフィードバック）
- 検索パネルのボタン＝command ID を登録し、押されたら `feedbackReporter.reportSearch(...)` などを呼ぶ。

該当:
- [src/extension/search/vscode-node/commands.ts](src/extension/search/vscode-node/commands.ts)

呼ばれ方（概念）:
- UI から `vscode.commands.executeCommand('github.copilot.search.markHelpful')` が発火
- 登録済みハンドラが実行

### 11.2 ToolsContribution（LM tools の登録）
- `vscode.lm.registerTool(...)` でツールを登録
- いくつかのコマンドを追加（ツールグループリセット、memory フォルダを開く等）

該当:
- [src/extension/tools/vscode-node/tools.ts](src/extension/tools/vscode-node/tools.ts)

### 11.3 memory の保存場所
- `extensionContext.storageUri` 配下の `memory-tool/memories`

注意:
- コマンドが見えない場合、設定の enablement（例: `github.copilot.chat.tools.memory.enabled`）が無効の可能性。

---

## 12. getAPI / CopilotExtensionApi / DI で constructor 引数はどこから来る？

- `getAPI` 自体は `baseActivate()` が返すオブジェクトの関数（別実装があるわけではない）。
  - [src/extension/extension/vscode/extension.ts](src/extension/extension/vscode/extension.ts)
- 返す API 実体は `CopilotExtensionApi`（DI で生成）。
  - [src/extension/api/vscode/extensionApi.ts](src/extension/api/vscode/extensionApi.ts)
- constructor の引数は呼び出し側が手で渡すのではなく、`instantiationService.createInstance(...)` が `@IService` decorator を見て注入する。

---

## 13. 次に読むと理解が深まる（提案）

全体像→詳細の順で読むなら、以下の 3 本柱が最短です。

1) 入口と intent 選択
- [src/extension/prompt/node/chatParticipantRequestHandler.ts](src/extension/prompt/node/chatParticipantRequestHandler.ts)

2) ループ本体
- [src/extension/intents/node/toolCallingLoop.ts](src/extension/intents/node/toolCallingLoop.ts)
- [src/extension/prompt/node/defaultIntentRequestHandler.ts](src/extension/prompt/node/defaultIntentRequestHandler.ts)

3) ツールの実行と再投入（tool result が次の prompt にどう入るか）
- [src/extension/prompts/node/panel/toolCalling.tsx](src/extension/prompts/node/panel/toolCalling.tsx)

---

## 付記: VS Code 本体 API の実装について

- `vscode.commands.executeCommand` の実装はこのリポジトリには無く、VS Code 本体（microsoft/vscode）側。
- このリポジトリ内では型定義（`vscode.d.ts` 等）と呼び出し側のみが読める。

