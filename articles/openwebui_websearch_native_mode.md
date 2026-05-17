# Open WebUIのWeb検索機能を強化する：Native ModeとカスタムToolの活用

> SearXNGで構築したローカルLLM環境のWeb検索機能を強化した手順をまとめます。検索結果が3件しか表示されない問題から、Native Modeへの移行までの記録です。

---

## 現状の問題

SearXNGをOpen WebUIと連携させても以下の問題があった：

- 検索結果のソースが3件程度しか表示されない
- 検索結果数を増やしても反映されない
- ページの中身を読みに行かず、スニペット（要約）だけを使っている

**原因：** Open WebUIのデフォルトのWeb検索はRAG方式（検索結果を単純注入）のため、情報量が少ない。

---

## 解決策の検討

2つのアプローチを検討した：

| アプローチ | 内容 | メリット | デメリット |
|-----------|------|---------|-----------|
| **カスタムTool** | SearXNG + スクレイピング | ページ本文まで読み込む | 設定が必要 |
| **Native Mode** | Open WebUI標準機能 | シンプル・推奨 | 高性能モデルが必要 |

Open WebUI公式が**Native Modeを推奨**しているため、こちらを採用した。

---

## Native Mode（Agentic Mode）とは

Native Modeを有効にするとモデルが自律的に以下のループを回す：

```
検索（search_web）
    ↓
結果を分析
    ↓
必要に応じてページを読み込む（fetch_url）
    ↓
再検索・深掘り
    ↓
回答生成
```

通常のRAG方式と違い、モデルが「どのページを読むべきか」を自分で判断する。

---

## 設定手順

### Step 1: Native Modeの有効化

Open WebUIの管理者パネルで：

1. **管理者パネル** → **設定** → **モデル**
2. 使用するモデルを選択
3. **詳細パラメータ**を開く
4. **Function Calling**を`Native`に変更
5. 保存

### Step 2: システムプロンプトの追加

同じモデル設定画面の**システムプロンプト**に以下を追加：

```
Web検索を行う際は、検索結果のスニペットだけに頼らず、最も関連性の高い検索結果のページをfetch_urlツールで実際に読み込んでから回答してください。
```

これにより：
- 検索結果のURLにアクセスしてページ本文を読み込む
- より詳細な情報を取得できる

---

## カスタムToolの導入（補足）

Native Modeとは別に、Open WebUI CommunityのカスタムToolも導入できる。

**Web Search Tool（constliakos作）：**
- SearXNGで検索後、各ページをスクレイピング
- ページ本文を直接読み込んで回答に使用

**インストール方法：**
1. 管理者パネル → **ツール** → **「+」ボタン**
2. `https://openwebui.com/t/constliakos/web_search`からコードをコピー
3. 貼り付けて保存・確認

ただしOpen WebUI公式はNative Modeへの移行を推奨している。

---

## ハマりポイント

### Native Modeはモデルの品質に依存する

公式ドキュメントより：

> Agentic tool calling requires high-quality models to work reliably. While small local models may technically support function calling, they often struggle with the complex reasoning required for multi-step tool usage.

**推奨モデル：** GPT-5、Claude 4.5、Gemini 3、MiniMax M2.5など

**ローカルLLMでは：**
- `qwen3:14b`以上がtool calling対応で比較的安定
- `gemma4:e4b`や`gemma4:26b`も対応
- 小さいモデル（8B以下）は不安定になりやすい

### 日付が古い回答が返ってくる場合

Web検索が正常に動いていないサイン。以下を確認：

1. チャット画面の地球儀アイコン（Web検索）がオンになっているか
2. モデルがNative Modeに設定されているか
3. より高性能なモデルに切り替えてみる

---

## 結果比較

| 設定 | ソース数 | ページ読み込み | 情報の鮮度 |
|------|---------|--------------|-----------|
| デフォルト（RAG） | 3件 | ❌ スニペットのみ | △ |
| Native Mode | 5件以上 | ✅ ページ本文 | ◎ |

---

## まとめ

- **Native Mode**に切り替えるだけでWeb検索の品質が大幅に向上する
- **システムプロンプト**でfetch_urlを使うよう指示するとさらに効果的
- **モデルの品質が重要**：`qwen3:14b`以上を使うと安定する
- 小さいモデルではtool callingが不安定になることがある
- 日付が古い回答が返ってくる場合はWeb検索が動いていないサイン
