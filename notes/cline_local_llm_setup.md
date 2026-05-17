# ローカルLLM（Ollama）でClaude Code風の開発体験を実現する：Cline導入記録

> VS Code拡張機能「Cline」とOllamaを組み合わせて、完全無料・完全ローカルなAIコーディングエージェント環境を構築した記録です。

---

## Clineとは

<img src="https://github.com/cline/cline/raw/main/assets/docs/demo.gif" alt="Cline demo" />

ClineはVS Codeの拡張機能として動作するオープンソースのAIコーディングエージェントです。

**Claude Codeとの比較：**

| 項目 | Claude Code | Cline |
|------|------------|-------|
| 料金 | Pro/Maxプラン必要 | 無料（BYOK） |
| モデル | Claudeのみ | 75以上のLLMプロバイダー対応 |
| ローカルLLM | ❌ | ✅ Ollama対応 |
| オープンソース | ❌ | ✅ |
| IDE | ターミナル | VS Code |

---

## 環境

- **PC**：RTX 5070 Ti（16GB VRAM）/ Windows 11 / WSL2
- **Ollama**：インストール済み
- **モデル**：qwen3:14b
- **VS Code**：最新版

---

## インストール手順

### Step 1: VS Code拡張機能のインストール

`Ctrl + Shift + X` → 検索欄に`Cline`と入力 → **Cline（cline.bot）**をインストール

### Step 2: 初期設定

1. 左サイドバーのClineアイコンをクリック
2. **「Bring my own API key」**を選択
3. **API Provider**を`Ollama`に変更
4. **Model**に`qwen3:14b`を選択
5. 以下を変更：
   - **Model Context Window**：`32768` → `40960`
   - **Request Timeout**：`30000` → `120000`（ローカルLLMはタイムアウトを延ばす）
6. **Continue**をクリック

---

## ハマりポイント

### 1. Pythonが見つからない（Windows側）

```
Python was not found; run without arguments to install from the Microsoft Store
```

**原因：** デフォルトシェルがPowerShellになっており、Windows側にPythonがない

**解決策：** デフォルトシェルをWSL Bashに変更

```
Ctrl + Shift + P → Terminal: Select Default Profile → WSL Bash
```

### 2. Cannot use checkpoints in Desktop directory

Desktopフォルダで作業するとチェックポイント機能が使えない警告が出る。

**解決策：** 専用の作業フォルダを作成してVS Codeで開く

```bash
mkdir ~/cline-projects
code ~/cline-projects
```

### 3. Shell Integration Unavailable

ClineがPowerShellのターミナル出力を読めない状態。

**解決策：** デフォルトシェルをWSL BashまたはGit Bashに変更（上記と同じ対処）

---

## 実際の使い方

### 基本的な指示

チャット欄に日本語でタスクを入力するだけ：

```
Next.jsとTypeScriptを使ったWebアプリを作成してください。
CLIではなくブラウザで動作するものにしてください。
```

**ポイント：** 実装方法（CLIかWebか等）を明示するとより意図通りに動く。

### ファイル参照を使った指示

`@`でファイルを参照させることができる：

```
@requirements.md を読んで実装してください
```

### 大きなプロジェクトの進め方

コンテキストウィンドウの上限（qwen3:14bは約40K）があるため、機能ごとに分割して実装するのが現実的：

```
project/
├── requirements/
│   ├── overview.md        # 全体概要・技術スタック
│   ├── feature_auth.md    # 認証機能の要件
│   └── feature_ui.md      # UI/デザインの要件
└── src/
```

```
# タスク1：認証機能
@requirements/overview.md @requirements/feature_auth.md
認証機能を実装してください

# タスク2：UI実装（認証完了後）
@requirements/feature_ui.md
UI部分を実装してください
```

---

## 動作確認

TodoリストのCLIアプリを作成させた結果：

```
Todo List CLI
1. Add task
2. List tasks
3. Delete task
4. Quit
Select an option (1-4):
```

qwen3:14bがコードを書いて実行まで自動でやってくれた。

---

## コンテキストウィンドウ問題

qwen3:14bのコンテキストウィンドウは約40Kトークン。大規模プロジェクトでは不足する場合がある。

**対策：**

| 解決策 | 方法 |
|--------|------|
| タスク分割 | 機能ごとにrequirements.mdを分けて個別に実装 |
| モデル変更 | コンテキストが長いモデルに切り替え |
| MacBook Air M5 | 24GBメモリでより大きなモデルが使える |

---

## まとめ

- **Cline + Ollama**でClaude Codeと同様の体験が完全無料・完全ローカルで実現できる
- **qwen3:14b**はコーディング用途に適しており、RTX 5070 Ti（16GB）で快適動作
- **デフォルトシェルをWSL Bashに変更**するのが重要なハマりポイント
- **要件定義書（md）を機能ごとに分割**してClineに渡すのが大規模プロジェクトの現実的なアプローチ
- コンテキストウィンドウの制約があるため、タスクは小さく分割して進める
