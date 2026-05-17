# ローカルLLMにWeb検索機能を追加する（Ollama + Open WebUI + Tavily）

> Ollama + Open WebUIで構築したローカルLLM環境にTavily Search APIを組み合わせて、PerplexityのようなリアルタイムWeb検索付きAIチャットをAPIコストほぼゼロで実現する手順をまとめます。

## 完成イメージ

```
ユーザー（ブラウザ）
└── Open WebUI
    ├── Qwen3:4b（ローカルLLM / thinking mode）
    └── Tavily Search API（リアルタイムWeb検索）
        └── Web上の最新情報を取得して回答
```

回答例：
```
3件のソースを取得
50秒間の思考 ↓
今日の日本のニュースによると... [nikkei.com]
3件のソース ↓
```

---

## 前提条件

以下が構築済みであること：
- WSL2 + Ubuntu 22.04
- Ollama + Qwen3:4b
- Open WebUI（Docker）

構築手順は前回記事を参照。

---

## Step 1: Tavily APIキーの取得

1. `https://app.tavily.com` にアクセス
2. GoogleまたはGitHubアカウントでサインアップ
3. ダッシュボードにAPIキーが表示される（`tvly-xxxxxxxx`形式）

### 無料枠

| プラン | 料金 | クレジット |
|--------|------|-----------|
| Researcher（無料） | $0 | 1,000クレジット/月 |
| Project | $30/月 | 4,000クレジット/月 |

- Basic Search：1クレジット/回
- Advanced Search：2クレジット/回

**個人の日常使いなら無料枠で十分。クレジットカード不要。**

---

## Step 2: Open WebUIにTavilyを設定

1. Open WebUI（`http://localhost:8080`）を開く
2. 右上のアイコン → **管理者パネル**
3. 左メニュー → **設定** → **Web検索**
4. 以下を設定：
   - **Web検索**：オン
   - **Web検索エンジン**：`tavily`を選択
   - **Tavily APIキー**：取得したAPIキーを貼り付け
5. **保存**をクリック

その他の設定（埋め込みと検索をバイパス、Webローダーをバイパス等）はデフォルトのままでOK。

---

## Step 3: Web検索を使ってチャット

チャット画面の入力欄左下に**地球儀アイコン🌐**が表示される。

クリックしてWeb検索を有効にしてから質問する：

```
今日の日本のニュースを教えてください
```

回答に「〇件のソースを取得」と表示されればOK。

---

## 動作の仕組み

```
1. ユーザーが質問
2. Open WebUIがTavily APIにWeb検索リクエスト
3. Tavilyが最新のWeb情報を取得・構造化
4. 取得した情報をQwen3に渡す（RAG）
5. Qwen3がthinking modeで情報を整理して回答
6. ソース付きで回答を表示
```

Qwen3のthinking modeが有効なので、Web検索で取得した複数の情報を整理・推論してから回答する。

---

## Perplexityとの比較

| 項目 | Perplexity | ローカル構成 |
|------|-----------|-------------|
| 月額コスト | $20/月（Pro） | ほぼ無料※ |
| プライバシー | クラウド処理 | ローカル処理 |
| カスタマイズ | 不可 | 自由 |
| モデル変更 | 不可 | Ollamaで自由に変更可 |
| オフライン | 不可 | LLM部分は可能 |

※ Tavily無料枠1,000クレジット/月の範囲内

---

## ハマりポイント

| 問題 | 対処法 |
|------|--------|
| 地球儀アイコンが表示されない | 管理者パネルでWeb検索トグルをオンにして保存 |
| ソースが取得されない | Tavily APIキーが正しく設定されているか確認 |
| 回答が遅い | thinking modeが有効のため。`/set parameter think false`で無効化可能 |

---

## まとめ

- **Tavily**：LLM向けに最適化されたWeb検索API。無料枠1,000クレジット/月
- **Open WebUI**：GUIから簡単にWeb検索を有効化できる
- **Qwen3のthinking mode**：Web検索結果を推論して精度の高い回答を生成

Perplexityの代替として、プライバシーを守りながらAPIコストほぼゼロでリアルタイムWeb検索付きAIチャットが実現できる。
