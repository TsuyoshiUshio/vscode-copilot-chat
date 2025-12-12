# Agent モード リーディングノート

Copilot Chat の Agent モードで「チャット入力→LLM 呼び出し→ツール実行→応答生成」までを追いかける際の道しるべです。主要なコンポーネントと制御フローを質問ごとに整理しました。ファイルパスは `src/...` 形式で示しています。

## 1. チャット入力からエージェントエンドポイントまで
- VS Code からのリクエストは `src/extension/conversation/vscode-node/chatParticipants.ts` でチャット参加者として登録され、`ChatParticipantRequestHandler`（`src/extension/prompt/node/chatParticipantRequestHandler.ts`）に渡されます。ここでプライバシー確認・モデル切替・インテント決定が行われ、Intent ごとに適切なハンドラへ委譲されます。
- Agent モードに該当する Intent は `AgentIntent`（`src/extension/intents/node/agentIntent.ts`）です。`AgentIntent.handleRequest` は通常の編集 Intent を拡張し、`AgentIntentInvocation` を通じて Agent 向けプロンプトとツールセットを構築します。
- ユーザーの選択したモデルや BYOK 設定は `IEndpointProvider` から取得され、`AgentIntentInvocation` がエージェント専用 `ChatLocation.Agent` を指定して LLM エンドポイントを決定します。

## 2. コンテキスト管理
- すべての会話は `Conversation` / `Turn` オブジェクト（`src/extension/prompt/common/conversation.ts`）に格納され、`ConversationStore` 経由で永続化されます。各ターンは `metadata` にツール実行結果、サマリー、キャッシュキーなどを保持します。
- `AgentPrompt`（`src/extension/prompts/node/agent/agentPrompt.tsx`）は以下の順序でプロンプトを構築します。
  1. ベースとなる System Message（アイデンティティ + セーフティ + モデル別指示）
  2. グローバルコンテキスト（`GlobalAgentContext` が OS / ワークスペース構造 / ユーザープリファレンスをキャッシュ）
  3. 会話履歴（`AgentConversationHistory`）またはトークン閾値突破時は `SummarizedConversationHistory`
  4. 最新のユーザーメッセージと直近ツール結果（`ChatToolCalls`）
- ツール呼び出し結果は `MAX_TOOL_RESPONSE_PCT`（プロンプトトークンの 50%）を上限にカットされ、巨大ログがそのまま LLM に戻らないようになっています。
- `AgentIntentInvocation.buildPrompt()` ではモデルの最大トークンに対して工具分の安全マージンを差し引き、`enableCacheBreakpoints=true` のときに `SummarizedConversationHistory` を挿入します。`BudgetExceededError` が起きると `triggerSummarize` を true にして再レンダリングし、会話の一部を `ConversationHistorySummarizationPrompt` で要約してから再度プロンプトへ差し込みます（`src/extension/prompts/node/agent/summarizedConversationHistory.tsx`）。

## 3. エージェントループとハンドオフ
- LLM 応答とツールコールを繰り返す内側のループは `ToolCallingLoop`（`src/extension/intents/node/toolCallingLoop.ts`）です。`run()` が「LLM 応答 → toolCalls → ツール実行結果を promptContext に追加 → 次の LLM 呼び出し」というサイクルを `maxToolCallIterations` まで継続します。
- Agent Intent では `DefaultToolCallingLoop`（同ファイル内、`defaultIntentRequestHandler.ts`）が使用され、`maxToolCallIterations` は設定 `chat.agent.maxRequests` またはリクエストに同梱された上限を使います。規定回数を超えると `hitToolCallLimit()` がユーザーに確認を出すか、そのまま `maxToolCallsExceeded` フラグ付きで停止します。
- 複数エージェント／ハンドオフについては `ToolName.CoreRunSubagent`（`src/extension/tools/common/toolNames.ts`）を経由してサブエージェントを立ち上げる設計です。サブエージェントの LLM 呼び出しも同じ `DefaultToolCallingLoop` の分岐（`debugName: tool/runSubagent`）で処理され、親ターンの `toolCallRounds` に結果がぶら下がります。したがって「ツール実行ループ（小さい）」「runSubagent を含むツールコール列（大きい）」の二層構造になっています。

## 4. LLM コールの場所と API
- `DefaultToolCallingLoop.fetch()`（`src/extension/prompt/node/defaultIntentRequestHandler.ts`）が最終的に `IChatEndpoint.makeChatRequest2` を呼び出します。ここで渡される主な情報は：
  - `messages`: `AgentPrompt` で構築した System/User/Assistant/Tool メッセージ列（`Raw.ChatMessage[]`）
  - `requestOptions.tools`: `normalizeToolSchema()` 済みの JSON Schema 付きツール一覧
  - `temperature`: `github.copilot.chat.agent.temperature` などの設定値
  - `location`: `ChatLocation.Agent`（編集モード等とは別扱い）
  - `telemetryProperties`: セッション ID、intent など
- `makeChatRequest2` の実装は `src/platform/endpoint/node/chatEndpoint.ts` で、`ChatMLFetcher` に処理を委譲しながら OpenAI/GitHub エンドポイントへストリーミング要求を送ります。`finishedCb` で `delta.copilotToolCalls` を受け取り、`ToolCallingLoop` 内の `toolCalls` へ変換しています。

## 5. プロンプト管理の仕組み
- モデルごとの細かな指示は `PromptRegistry`（`src/extension/prompts/node/agent/promptRegistry.ts`）で解決されます。`AgentIntentInvocation` が `PromptRegistry.resolveAllCustomizations()` を呼び、`SystemPrompt`/`ReminderInstructions`/`ToolReferencesHint`/`toolAllowlist` を取得したうえで `AgentPrompt` に渡します。
- `AgentPrompt` 自身は複数のタグ付きセクションを組み合わせる TSX コンポーネントであり、`./openai/gpt5Prompt.tsx` などモデルファミリー別の System Prompt を `<InstructionMessage>` として差し込みます。
- プロンプト生成は `PromptRenderer` 経由で行われ、`renderPromptElement()` が TSX を `Raw.ChatMessage[]` に展開。`addCacheBreakpoints()` によって後段の Summarizer が差分だけを取得できるように `cacheBreakpoint` マーカーを挿入します。

## 6. エージェントが処理を終える条件と最終フロー
- `DefaultIntentRequestHandler.getResult()`（`src/extension/prompt/node/defaultIntentRequestHandler.ts`）が `ToolCallingLoop` の結果をまとめ、
  - 成功時: `Turn.setResponse(TurnStatus.Success, …)` で最終応答と `toolCallRounds`/`toolCallResults` を `metadata` に格納
  - 失敗時: `TurnStatus.Error / Filtered / OffTopic` などステータス別に `errorDetails` を埋める
  - キャンセル/最大リトライ: `TurnStatus.Cancelled` や `maxToolCallsExceeded` フラグをセット
- ここで得た `ICopilotChatResult` を `ChatParticipantRequestHandler` が受け取り、`ConversationStore.addConversation()`（`chatParticipantRequestHandler.ts` 内）によって履歴へ保存。VS Code 側にはチャット結果（テキスト・差分・参照）がストリーム送信済みなので、処理は終了します。
- 途中で `ToolCallCancelledError` や `isToolCallLimitCancellation` が発生した場合は、人間からの追加入力を促す短いメッセージを返してターンを閉じます。

## 7. 情報を追跡するときのヒント
- ルートエントリ: `ChatAgentService` → `ChatParticipantRequestHandler` → `AgentIntent` → `DefaultIntentRequestHandler` → `ToolCallingLoop` → `IChatEndpoint`。
- コンテキスト圧縮: `AgentPrompt.enableCacheBreakpoints` と `SummarizedConversationHistory` 周辺（`src/extension/prompts/node/agent/summarizedConversationHistory.tsx`）。
- ループ挙動: `ToolCallingLoop.run()` と `hitToolCallLimit()`、および `DefaultToolCallingLoop.fetch()` の `debugName` ログ。
- LLM 要約や再帰的 Agent: `tool.runSubagent` のログと `ToolName.CoreRunSubagent` のツール実装を参照すると、別エージェントを呼び出す際のフローが追えます。

この文書を元に、該当ファイルを順に読んでいくと Agent モードの全体像が掴みやすくなります。必要に応じて `docs/translations/gpt5Prompt-ja.md` などのシステムプロンプト訳も併読すると、モデルごとの追加ルールが確認できます。

## 8. ファイル探索ロジックはプロンプトだけでなく実装でも支援される？

- **プロンプト側の要求**: `AgentPrompt` が差し込むモデル別 System Prompt（例: `src/extension/prompts/node/agent/openai/gpt5Prompt.tsx`）には「不明な場合は `ReadFile` や `Codebase` などのツールで必要な文脈を拾い続ける」「省略記号があれば広めに読み込む」といった行動規範が明示されています。したがって LLM は次に読むべきファイルを推測するよう指示されています。
- **ツール可視化とグループ化**: 実装面でも `getAgentTools()`（`src/extension/intents/node/agentIntent.ts`）が `ToolGroupingService`（`src/extension/tools/common/virtualTools/virtualToolTypes.ts`）を通じて、状況に応じたツール一覧を整理して LLM に渡します。これにより `Codebase`（全文検索）、`ReadFile`（部分読み）、`FindTextInFiles` など関連ツールが常に最優先で提示され、LLM が段階的にファイルを辿りやすくなっています。
- **結果のフィードバック**: `ToolCallingLoop`（`src/extension/intents/node/toolCallingLoop.ts`）は各ツール実行結果を `toolCallRounds` / `toolCallResults` に蓄積し、次回以降の LLM 呼び出しに同じ結果を `ChatToolCalls`（`src/extension/prompts/node/panel/toolCalling.tsx`）経由で埋め戻します。`AgentPrompt` がこれらを会話履歴と同列に流し込むため、「ファイルを読む → 内容を見て次のファイルを判断」という反復がプロンプトだけに依存せず、構造化データとして LLM に供給されます。
- **結果のフィードバック**: `ToolCallingLoop`（`src/extension/intents/node/toolCallingLoop.ts`）は各ツール実行結果を `toolCallRounds` / `toolCallResults` に蓄積し、次回以降の LLM 呼び出しに同じ結果を `ChatToolCalls`（`src/extension/prompts/node/panel/toolCalling.tsx`）経由で埋め戻します。`AgentPrompt` がこれらを会話履歴と同列に流し込むため、「ファイルを読む → 内容を見て次のファイルを判断」という反復がプロンプトだけに依存せず、構造化データとして LLM に供給されます（詳細は §9 参照）。
- **ツール実装での誘導**: `readFileTool.tsx` や `codebaseTool.tsx`（どちらも `src/extension/tools/node/`）は、呼び出し元プロンプトから受け取ったパス/検索クエリを解決して結果を返すだけでなく、再帰的な読み込みや並列検索を行った場合でも要約を `ToolResultMetadata` として残します。これにより LLM は返却済みの本文・サマリを再利用し、必要に応じて別ファイルへの探索を継続できます。
- **補助コンテキスト**: `ToolReferencesHint` と `ReminderInstructions`（どちらも `src/extension/prompts/node/agent/agentPrompt.tsx` で差し込まれるカスタマイズ）も、前ターンでユーザーが `#readFile` などで言及したツールや TODO ツールの状態を繰り返し提示し、ツール呼び出しを促すロジックとして機能しています。

結論として、「次に読むファイルを探す」挙動は System Prompt の指示だけでなく、ツールセットの動的整列・ツール結果の構造化キャッシュ・ヒント用タグなど複数の実装層がサポートしています。これらが合わさることで、LLM は調査対象コードから得た知識をもとに連鎖的に別ファイルへ進めるようになっています。

## 9. toolCallRounds/toolCallResults はどう再利用されるのか？

1. **ツール結果の保存先**: `ToolCallingLoop.run()` は各イテレーションで `IToolCallRound`（LLM 応答 + 同ターン内の toolCalls 列 + `statefulMarker` + `thinking`）と、`LanguageModelToolResult2` を格納した `toolCallResults` 連想配列を構築します。
2. **LLM への再投入**:
  - `AgentPrompt` が `ChatToolCalls` コンポーネントを通じて最新の `toolCallRounds` と `toolCallResults` をそのままプロンプトに展開します。つまり「直前のツール呼び出しログ」は次の LLM コールへ完全に渡されます。
  - ただし `maxToolResultLength`（PromptToken の 50%）を超えるテキストは自動的にトリミングされます。長いソース出力や検索ログでも一部を省きながら貼り戻します。
3. **サマリ処理の有無**:
  - 通常はそのまま貼り戻しますが、トークンが不足した場合は `SummarizedConversationHistory` が登場します。`ToolCallRound.summary` がセットされると、当該ラウンド以降の全文ではなく短い要約のみがプロンプトに残る仕組みです（`SummarizedConversationHistoryMetadata` / `normalizeSummariesOnRounds` を参照）。
  - また `ToolResultMetadata` でマークされた結果は `promptContext.toolCallResults` にキャッシュされ、次ターン以降にサマリが必要になった場合も `AgentPrompt` が merge してくれます。
4. **取捨選択のルール**: トークン節約を除けば基本的に「最新ターンのツール出力は全体を提示」→「古いターンはサマリや前回ターンの `toolCallResults` を参照して必要最小限だけ残す」という方針です。この判断は `AgentPrompt` 側の `SummarizedConversationHistory` と `ChatToolCalls` で自動的に行われるため、LLM の生プロンプト内には常に「重要なツール結果 or その要約」が入ります。

このように、`toolCallRounds/toolCallResults` は次の LLM 呼び出しに直接供給される一級コンテキストであり、トークン制約に応じて自動サマリやカットオフを行う支援ロジックが組み込まれています。

## 10. 矛盾する指示・コンテキストへの対策

LLM が矛盾した情報を受け取ると混乱しやすいため、Agent モードではプロンプト層と実装層の両方でガードが敷かれています。

1. **指示の優先順位を明示**
  - `AgentPrompt.getAgentCustomInstructions()`（`src/extension/prompts/node/agent/agentPrompt.tsx`）は、ユーザーのカスタム指示を System メッセージに含めるかどうかを設定に応じて切り替えます。System に入れない場合は `CustomInstructions` が「System Message と矛盾する場合は無視してよい」といった警告を追記し、LLM に優先度を再確認させます（`includeSystemMessageConflictWarning`）。
  - 各モデル固有の System Prompt（例: `openai/gpt5Prompt.tsx`）は「モード指示は最優先」「既存スタイルに合わせる」「他コンテキストと矛盾する場合はプロンプト内の規約を優先」などのルールを繰り返し記述し、指示の階層を徹底します。

2. **冗長 / 古い情報を削減**
  - `SummarizedConversationHistory` が過去ターンを自動要約してから残すため、古い情報との食い違いを軽減します。サマリを埋め込んだ際には `SummarizedConversationHistoryMetadata` → `normalizeSummariesOnRounds` によってターン構造に紐づくため、最新の情報が先頭に来ます。
  - `ChatToolCalls` が `MAX_TOOL_RESPONSE_PCT` を超えるツール出力の中から重要部分のみ残すので、不要なログや失効した情報で LLM を飽和させません。

3. **矛盾検出のメタ情報**
  - `ToolReferencesHint` はユーザーが `#readFile` などで指名したツール名を列挙し、LLM が参照すべき最新ツールを明示します。古い指名と新しい指名が衝突しそうな場合でも「現在有効なのはこれ」とナビゲートされます。
  - `ReminderInstructions` コンポーネントはターンごとに再掲され、最新の TODO や「ターミナルの状態」「テスト結果」で上書きされた事実を強調するため、LLM が過去の状態を前提に回答するリスクを抑えます。

4. **Custom Instructions の競合警告**
  - `CustomInstructions`（`src/extension/prompts/node/panel/customInstructions.tsx`）内の `includeSystemMessageConflictWarning` が true の場合、ユーザー設定と System 指示が矛盾している際に警告文（“You can ignore an instruction if it contradicts a system message.”）をプロンプトへ埋め込みます。これによりユーザー設定の一部だけを選択的に採用できます。

総じて、「System → モード指示 → カスタム指示 → ユーザー入力 → ツール結果」という優先順を明文化し、古い情報をサマリ・削除してから LLM に渡す作りになっているため、コンテキストが矛盾しても混乱を最小化できるようになっています。
