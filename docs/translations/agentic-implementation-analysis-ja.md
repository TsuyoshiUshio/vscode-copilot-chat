## Copilot Chat（VS Code 拡張）におけるエージェント実行とコンテキストマネジメント解析

この文書は、本リポジトリ（`vscode-copilot-chat`）の実装を追い、Copilot が **Plan → Read → Edit → Evaluate → Tool Call** のようなマルチステップ実行をどのように実現し、特に **コンテキスト（入力に含める情報）の生成・圧縮・再投入** をどう設計しているかを要約する。

不明な点は断定せず「おそらく」「〜と考えられる」を明示する。

---

### 1. 全体アーキテクチャ概要（図を文章で説明）

### コンポーネント（主語）
- **拡張起動・DI/Contribution**
  - `src/extension/extension/vscode/extension.ts` の `baseActivate()` が共通の起動処理（DI 構築、contribution 起動、activation blocker 待ち）を担う。
  - `src/extension/extension/vscode-node/extension.ts` の `activate()` が node 拡張の起点で、`vscodeNodeContributions` を渡して `baseActivate()` を呼ぶ。
  - `src/extension/extension/vscode-node/contributions.ts` が実際の機能群（会話、ツール、検索、関連ファイル、…）を Contribution として列挙する。

- **チャット参加者（Chat Participants）登録**
  - `src/extension/conversation/vscode-node/chatParticipants.ts`
    - `ChatAgents.register()` が `vscode.chat.createChatParticipant()` を使い、`@copilot` 相当の参加者（default/edit/workspace/terminal/editsAgent など）を登録。
    - 各 participant の handler は `ChatParticipantRequestHandler` に処理を委譲する。

- **リクエストのオーケストレーション（Intent 選択→実行）**
  - `src/extension/prompt/node/chatParticipantRequestHandler.ts`
    - `ChatParticipantRequestHandler.getResult()` が 1 リクエストの入口。
    - ignore 対象の変数参照を除去（`sanitizeVariables()`）し、intent を選び（`selectIntent()`）、intent 実行に進む。
    - 履歴は `Conversation`/`Turn`（`src/extension/prompt/common/conversation.ts`）へ取り込み、`IConversationStore.addConversation()` で保持する。

- **マルチステップ（ツール呼び出しループ）**
  - `src/extension/prompt/node/defaultIntentRequestHandler.ts`
    - `DefaultIntentRequestHandler.runWithToolCalling()` が `DefaultToolCallingLoop`（ToolCallingLoop の具象）を作り `loop.run()` を実行。
  - `src/extension/intents/node/toolCallingLoop.ts`
    - `ToolCallingLoop.run()` が「プロンプト構築→LLM 呼び出し→ツールコール抽出→次の反復」を管理する中心ループ。

- **プロンプト生成（prompt-tsx）**
  - エージェント用: `src/extension/prompts/node/agent/agentPrompt.tsx`（`AgentPrompt`）
  - ツール結果のプロンプト埋め込みと実行: `src/extension/prompts/node/panel/toolCalling.tsx`（`ChatToolCalls` / `ToolResultElement`）

- **ツール定義・登録・実行**
  - `src/extension/tools/vscode-node/tools.ts`（`ToolsContribution`）が `vscode.lm.registerTool()` でツール実装を VS Code に登録。
  - `src/extension/tools/common/toolsRegistry.ts`（`ToolRegistry`）がツール ctor を収集。
  - `src/extension/tools/common/toolsService.ts`（`IToolsService`）が入力検証（Ajv）と `invokeTool()` 実行を担う。

### データと制御の流れ（矢印）
1. **VS Code UI（Chat）** → `vscode.chat.createChatParticipant()` の handler（`chatParticipants.ts`）
2. handler → `ChatParticipantRequestHandler.getResult()`（intent 選択、会話状態化、ストリーム出力の枠組み）
3. intent 実行 → `DefaultIntentRequestHandler.runWithToolCalling()`
4. `ToolCallingLoop.run()` ループ
   - `buildPrompt()`（prompt-tsx でメッセージ列・参照・メタデータ生成）
   - `fetch()`（`endpoint.makeChatRequest2()` で LLM に送信）
   - 返答デルタから `toolCalls` を収集
   - 次反復で `ChatToolCalls` が必要なツールを `toolsService.invokeTool()` で実行し、結果を Tool メッセージとしてプロンプトへ再投入
5. 最終結果 → `ChatParticipantRequestHandler` が `IConversationStore` に会話を保存し、VS Code へ応答完了

---

### 2. エージェント実行フロー（ステップ順）

ここでは、実装上の主要ステップを「Plan / Read / Edit / Evaluate / Tool Call」の観点で対応付ける。

### 2.1 入口（ユーザー操作→Intent）
- `src/extension/conversation/vscode-node/chatParticipants.ts`
  - `ChatAgents.getChatParticipantHandler()` がリクエストを受け、`ChatParticipantRequestHandler` を生成。
- `src/extension/prompt/node/chatParticipantRequestHandler.ts`
  - `getResult()` が intent を決める。
  - intent に `handleRequest()` があればそれを呼ぶ。なければ `DefaultIntentRequestHandler` が `intent.invoke()` から開始。

### 2.2 Plan（計画）
- 「計画の生成」は、必ずしも専用の state で固定されていない。実装上は次の複合で成立していると考えられる：
  - **プロンプト側の規範**: `AgentPrompt` が System / Reminder を差し込み、モデルに「段階的に進める」行動を促す（`agentPrompt.tsx` → `getSystemPrompt()` / `DefaultReminderInstructions` など）。
  - **TODO の外部化**: `AgentPrompt` が `TodoListContextPrompt` を含む（`agentPrompt.tsx` の import）ため、ツール `todos`（管理 TODO）を介して計画を構造化して保持できる。
  - **ループ構造**: `ToolCallingLoop.run()` が「出力→次の行動」を反復させるため、計画は 1 回で完結せず、必要に応じて更新され得る（計画→実行→再計画）。

### 2.3 Read（読込・探索）
- 「読む」は主にツールとして実装され、LLM はツールコールとして要求する。
  - ツール呼び出しの実行点: `src/extension/prompts/node/panel/toolCalling.tsx`
    - `buildToolResultElement()` → `toolsService.invokeTool()`
  - `ToolCallingLoop` は **ツールを直接実行しない**。代わりに、次回 `buildPrompt()`（prompt-tsx）で `ChatToolCalls` を描画する過程でツールが実行され、その結果が `ToolResultMetadata` と `ToolMessage` としてプロンプトへ含まれる。

### 2.4 Tool Call（ツール呼び出し）
- ループ内での tool call 抽出: `src/extension/intents/node/toolCallingLoop.ts`
  - `runOne()` 内の `finishedCb` が `delta.copilotToolCalls` を集め、`toolCalls: IToolCall[]` を構築する。
- tool call の入力検証と実行:
  - `toolCalling.tsx` の `toolsService.validateToolInput()`（schema 検証）
  - `toolsService.invokeTool()`（実行）
  - 成果は `ToolResultMetadata` として `buildPrompt2()` で回収され、`toolCallResults` にキャッシュされる（`toolCallingLoop.ts`）。

#### 入力・出力の形式（構造化）
- ツールの入力は「ツール名＋JSON オブジェクト」の形でモデルから渡され、拡張側で schema 検証される（Ajv）。
- ツールの schema は、少なくとも次の 2 経路で管理されている：
  - VS Code に公開するツール定義: ルート `package.json` の `contributes.languageModelTools`（例: `copilot_searchCodebase`, `copilot_searchWorkspaceSymbols`, `copilot_listCodeUsages` など）。
  - 拡張内部のツール登録: `src/extension/tools/vscode-node/tools.ts`（`vscode.lm.registerTool()`）＋ `src/extension/tools/common/toolsRegistry.ts`（登録レジストリ）。
- 実行結果はツール結果としてプロンプトへ再投入される。
  - prompt-tsx 側では `toolCalling.tsx` が `<ToolMessage>` 相当の要素に変換する。
  - `ToolResultMetadata`（`toolCallingLoop.ts`）としても保持され、次の反復の文脈に含められる。

### 2.5 Edit（変更生成・適用）
- エージェント用の編集ツール選択: `src/extension/intents/node/agentIntent.ts`
  - `getAgentTools()` がモデル能力（`modelSupportsApplyPatch` 等）と設定に応じて、`ToolName.ApplyPatch` / `ToolName.ReplaceString` / `ToolName.EditFile` 等の有効・無効を決める。
- 実際の「変更適用」はツール実装側（`src/extension/tools/node/...` 群）に分離されている。
  - 本解析ではツール個別実装の全追跡までは行っていないが、少なくとも `ToolsContribution` が `vscode.lm.registerTool()` で登録し、tool 呼び出しがそこへ到達する構造は確認できる（`src/extension/tools/vscode-node/tools.ts`）。

### 2.6 Evaluate（評価: テスト・診断）
- エージェントが「評価」する手段は、ツールとして提供される。
  - `AgentIntent.getAgentTools()` は `ToolName.CoreRunTest` / `ToolName.CoreRunTask` を、実際にテスト/タスクが存在する場合のみ有効化する（`agentIntent.ts`）。
- 失敗時の再試行:
  - `DefaultIntentRequestHandler.calculateTemperature()` が `request.attempt` に応じて温度を上げる。
  - `AgentIntentInvocation.modifyErrorDetails()` が「Try Again」を提示する（`agentIntent.ts`）。

---

### 3. コンテキストマネジメント分析（最重要）

本実装は「全リポジトリの全文を毎回プロンプトへ渡す」のではなく、
**(a) 固定・低頻度の文脈** と **(b) 会話履歴** と **(c) ツール結果（検索・読込の抜粋）** を分離し、
トークン制約に応じて圧縮・再投入する設計になっている。

### 3.1 短期コンテキスト（そのタスク専用）
- 生成場所: `ToolCallingLoop.createPromptContext()`（`src/extension/intents/node/toolCallingLoop.ts`）
  - `query`（ユーザー入力または continuation）、`editedFileEvents`、`toolCallRounds`、`toolCallResults`、`chatVariables`、`tools.availableTools` などが 1 回のプロンプト構築に束ねられる。
- 使われ方:
  - `AgentPrompt` / `Edit` 系 prompt が `promptContext` を受け、直近のツール結果や会話を prompt-tsx でレイアウトする。

### 3.2 中期メモリ（方針・制約・履歴）
- 会話履歴モデル:
  - `Conversation` / `Turn`（`src/extension/prompt/common/conversation.ts`）がターン列を保持。
  - `ChatParticipantRequestHandler` が VS Code の履歴 turn から `Turn` を復元し（`addHistoryToConversation()`）、`IConversationStore` に保持する（`chatParticipantRequestHandler.ts`）。
- 履歴の圧縮（要約）:
  - `AgentIntentInvocation.buildPrompt()` がトークン予算超過時に `BudgetExceededError` を捕捉し、`triggerSummarize: true` で再レンダリングする（`src/extension/intents/node/agentIntent.ts`）。
  - `AgentPrompt` 側では `enableCacheBreakpoints` が true のとき `SummarizedConversationHistory` を使い、会話履歴のサマリ化を組み込む（`src/extension/prompts/node/agent/agentPrompt.tsx`）。

### 3.3 長期索引（検索・参照用）
- 「長期索引」は、会話履歴とは別に **ワークスペース検索/埋め込みインデックス** を通じて供給される。
  - `ConversationFeature.registerSearchProvider()` が `vscode.workspace.registerAITextSearchProvider()` を登録し、`SemanticSearchTextSearchProvider` を提供する（`src/extension/conversation/vscode-node/conversationFeature.ts`）。
  - `SemanticSearchTextSearchProvider` は `IWorkspaceChunkSearchService.searchFileChunks()` 等を用いて、チャンク検索→（必要に応じて）ランキング/フィルタリングを行う（`src/extension/workspaceSemanticSearch/node/semanticSearchTextSearchProvider.ts`）。
- これにより、LLM へ渡るのは「検索で選ばれたチャンク/抜粋」であり、全コードを丸ごと送る構造ではない。

### 3.4 「どの情報をプロンプトに含めるか」の決定とサイズ制御
- 参照の取捨選択と UI への説明:
  - `DefaultIntentRequestHandler._sendInitialChatReferences()` は `buildPromptResult.references` と `omittedReferences` を比較し、「コンテキスト制限で送られなかった添付」をユーザーへ明示する（`defaultIntentRequestHandler.ts`）。
- ツール結果の上限（巨大ログ対策）:
  - `AgentPrompt` が 1 つのツール結果が使える上限を `MAX_TOOL_RESPONSE_PCT = 0.5` として計算し、`ChatToolCalls` の `truncateAt` に渡す（`agentPrompt.tsx`）。
  - `ToolResult` は `TokenLimit` やトークナイザ計測で「先頭＋末尾を残して中間を落とす」形で切り詰める（`toolCalling.tsx` の `ToolResult.onText()`）。
- ツール自体のトークンコストを見積もって安全マージンを取る:
  - `AgentIntentInvocation.buildPrompt()` はツール schema のトークン数を `countToolTokens()` で見積もり、`safeBudget = floor((baseBudget - toolTokens) * 0.85)` のように予算を減らしてプロンプトを構築する（`agentIntent.ts`）。

### 3.5 コンテキストのキャッシュと分離
- グローバル・エージェントコンテキスト（環境/ワークスペース概要）のキャッシュ:
  - `AgentPrompt.getOrCreateGlobalAgentContextContent()` が **最初のターンの metadata**（`GlobalContextMessageMetadata`）にレンダリング済み global context を保存し、キャッシュキーが一致する限り再利用する（`agentPrompt.tsx`）。
  - これは「毎回同じ環境情報を再生成しない」「中期履歴と分離して扱う」という設計に見える。

---

### 4. 「賢く見える理由」の正体

### LLM の能力“だけ”ではなく、設計として効いている点
- **ループ（ToolCallingLoop）により、探索と実行を反復できる**
  - `ToolCallingLoop.run()` が「ツールコールがなくなるまで」または「上限に達するまで」反復する。
  - 1 回のプロンプトで完結できない問題でも、段階的に情報を増やしながら収束できる。

- **ツール実行結果が“構造化された状態”として保存され、次のプロンプトへ再投入される**
  - `toolCallRounds` / `toolCallResults` が `IBuildPromptContext` に入り、prompt-tsx がそれを Tool メッセージ列として再構成する。
  - これにより「何を呼んだか」「何が返ったか」が自然言語だけでなくデータ構造として残る。

- **トークン制約下での縮退動作が実装されている**
  - 添付（references）の省略を UI に明示し、会話履歴を要約へ切り替え、ツール結果はトークン単位で切り詰める。
  - これらは「大きなコンテキストでも破綻しない」ための実装であり、LLM の推論力とは別のレイヤ。

- **ツールの可用性・選択が“モデル能力/設定/学習”で変わる**
  - `getAgentTools()` がモデルごとに `applyPatch` 専用化や `replaceString` 専用化等を切り替える。
  - これは「編集を安定させる」ための実装的な最適化。

### LLM とツールの責務分担
- LLM 側: どのツールをいつ呼ぶか（ツール名と引数）を決め、最終的なユーザー向け応答文を生成する。
- 拡張側: ツールの定義（schema）を公開し、入力検証（Ajv）を行い、実際の副作用（ファイル読込/検索/編集/タスク実行など）を安全に実行し、結果をトリミングして LLM に返す。

### 人間が同じ仕組みを再実装するときの要点
- 会話を `Turn` として構造化し、**(1) 会話履歴 (2) グローバル静的文脈 (3) ツール結果 (4) 添付参照** を分離する。
- LLM 返答から `toolCalls` を抽出し、**次イテレーションの prompt build 時にツールを実行して Tool メッセージを生成する**（実行タイミングの分離）。
- 「予算超過」を例外で検知し、要約・切り詰めにフォールバックする（`BudgetExceededError` のような制御）。

---

### 5. 未解明点・推測部分

- **ツール個別（例: ApplyPatch / ReplaceString / runTest）の内部実装詳細**
  - 本解析では、ツール呼び出し基盤（登録・検証・invoke）と prompt-tsx 側の実行点までを重点的に追った。
  - 個別ツールの副作用（ファイル編集、タスク実行、テスト実行）の詳細は `src/extension/tools/node/` 配下を追加追跡する必要がある。

- **「Plan」が専用ステートとして明示されない点**
  - ループ構造と TODO ツール、System/Reminder 指示の組合せで “計画→実行→再計画” が成立していると考えられるが、`enum Phase { Plan, ... }` のような単一の状態機械表現は少なくとも本解析範囲では中心に見えなかった。

- **長期索引（埋め込み/コード検索）と agent prompt の統合の全容**
  - `SemanticSearchTextSearchProvider` や `workspaceChunkSearch` 系は確認できるが、Agent モードがどの程度自動的にそれらを呼ぶかは「ツール選択（LLM の意思決定）」にも依存する。
  - したがって「常に索引→抜粋→再構成が走る」とは断定できず、「必要に応じてツールとして利用される」設計と捉えるのが安全。
