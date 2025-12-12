# GPT-5 系プロンプト翻訳サマリ

この文書は VS Code GitHub Copilot Chat の GPT-5 系エージェント向けシステムプロンプトについて、日本語翻訳ファイルの所在と要約、およびモデルごとの差分分析をまとめたものです。各プロンプトの全文訳は下記の個別ファイルを参照してください。

## 翻訳ファイル一覧

| 翻訳ファイル | 対象プロンプト | 主な内容 | 備考 |
| --- | --- | --- | --- |
| `docs/translations/defaultAgentPrompt-ja.md` | `defaultAgentInstructions.tsx` | すべてのモデルが継承する共通指示。ツール使用、コードサーチ、編集ツールの優先順位など基礎ルールを網羅。 | GPT-5 系以外のモデルでも利用されるベースライン。 |
| `docs/translations/gpt5Prompt-ja.md` | `openai/gpt5Prompt.tsx` | GPT-5 ファミリー向け追補。ツール前振り、計画運用、進捗報告、最終回答フォーマット、Reminder 指示を強化。 | `Gpt5ReminderInstructions` が gpt5 / gpt5.1 共通コンポーネント。 |
| `docs/translations/gpt51Prompt-ja.md` | `openai/gpt51Prompt.tsx` | GPT-5.1（Codex 以外）専用。自律実行・短周期アップデート・apply_patch 強制などを追加。 | `Gpt51ReminderInstructions` が他プロンプトでも再利用される。 |
| `docs/translations/gpt5CodexPrompt-ja.md` | `openai/gpt5CodexPrompt.tsx` | GPT-5-Codex 用の簡潔プロンプト。編集制約・ツール利用・最終回答スタイルに特化。 | Codex CLI スタイルを踏襲。 |
| `docs/translations/gpt51CodexPrompt-ja.md` | `openai/gpt51CodexPrompt.tsx` | GPT-5.1 Codex / `arctic-fox` 向け。Codex 制約 + VS Code 独自のリスク管理ルールを追加。 | FileLinkification / Math rules を毎回組み込み。 |

## モデル差分分析

### GPT-5 (DefaultGpt5AgentPrompt)
- **計画・前振りの義務化**: すべてのツール実行前に 1-2 文で目的を共有し、複雑作業では `{CoreManageTodoList}` を積極使用。
- **進捗更新ルール**: 長めの作業では 8-10 語程度のアナウンスを定期送信し、ユーザーを常に状況に同伴させる。
- **最終回答フォーマット**: 見出し/箇条書き/モノスペースの使い方や冗長度上限を細かく定義し、VS Code 側での読みやすさを保証。
- **Reminder の厳格化**: `Gpt5ReminderInstructions` により挨拶スタイル、コマンド提示、テスト実行、包括的成果物の提出を義務付け。

### GPT-5.1 (Gpt51Prompt)
- **Autonomy & Persistence**: 1 ターン内で実装〜検証までやり切る姿勢を強制し、単なる分析で終わることを禁止。
- **User Updates Spec**: 「重要な発見ごとに短い更新」「長時間作業前の heads-down 宣言」など、更新頻度とトーンを詳細に規定。
- **apply_patch のハード要件**: 変更後の再読込禁止や `git` 操作制限、`git log/blame` 活用など、既存歴の尊重を明文化。
- **Reminder の差分**: `Gpt51ReminderInstructions` でツールバッチ前の一文プレリード、3〜5 回ごとの進捗報告、要件取りこぼし防止を指示。

### GPT-5 Codex (CodexStyleGpt5CodexPrompt)
- **シンプルな編集特化**: 余計な段取りを省き、ASCII 制約・コメント最小化・汚れたワークツリーへの配慮など編集ルールに集中。
- **ツール遵守とレビュー指示**: `CoreManageTodoList`/`CoreRunTest` の使い方、レビュー依頼時の優先順位付けなど、Codex が短時間で従うべき最低限の規律を列挙。
- **軽量な最終回答規約**: Markdown の骨組みとトーンを簡潔に定義し、コード参照はファイルパス提示で済ませる。

### GPT-5.1 Codex (Gpt51CodexPrompt)
- **Codex 制約 + 追加リスク管理**: 汚れたワークツリー前提、破壊的 Git コマンド禁止、想定外変更検出時の停止など、より厳格な安全策を導入。
- **VS Code 仕様の常時読込**: `FileLinkificationInstructions` と `MathIntegrationRules` をタグ内で明示し、回答中のリンク化や数式表示ルールを毎回徹底。
- **Tool Use & Final Message**: Codex 版と同様の簡潔なツール/回答規則を維持しつつ、GPT-5.1 の高頻度更新文化に合わせた表現を採用。

## 参考
- いずれの GPT-5 系プロンプトも `defaultAgentInstructions` の包括的ルールを継承し、その上にモデル別強化を積み重ねています。
- Codex 系はファイル編集特化の性質から指示が簡潔で、GPT-5/5.1 の通常モデルは計画性・進捗共有・最終報告の整形に重点を置いています。
- 翻訳文書は全て日本語ですが、コード内コメントやサンプル命令は原文同様に英語で記述する方針です。
