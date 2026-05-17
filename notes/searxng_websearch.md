# ローカルLLMのWeb検索機能を強化する：SearXNG導入と検索プロバイダー比較

> Ollama + Open WebUIで構築したローカルLLM環境のWeb検索機能を強化するため、SearXNGを導入した手順と、各検索プロバイダーの比較をまとめます。

---

## 背景：Tavilyだけでは物足りなかった

最初にTavily Search APIを設定したが、以下の問題があった：

- ソースが3件程度と少ない
- 無料枠が月1,000クレジットに限られる
- 最新情報の取得精度にばらつきがある

より強力な検索環境を求めてSearXNGを導入した。

---

## 検索プロバイダー比較

| プロバイダー | 料金 | 最新情報 | ソース数 | 設定の手間 |
|-------------|------|---------|---------|-----------|
| **SearXNG** | 完全無料・無制限 | △ | ◎ 20件以上 | Docker追加が必要 |
| **Tavily** | 月1,000回無料 | ○ | △ 3件程度 | APIキーのみ |
| **Brave Search** | 月2,000回無料 | ◎ | ○ | APIキーのみ |
| **DDGS** | 完全無料 | △ | ○ | 設定不要 |
| **Perplexity API** | 有料 | ◎◎ | ◎ | APIキーのみ |

---

## SearXNGとは

SearXNGはオープンソースのメタ検索エンジンで、Brave・DuckDuckGo・Wikipedia等70以上の検索エンジンの結果を集約する。完全無料・自己ホスト型でプライバシーを守れる。

---

## SearXNGの導入手順

### Step 1: リポジトリのクローン

```bash
git clone https://github.com/searxng/searxng-docker.git
cd searxng-docker
```

### Step 2: settings.ymlの作成

```bash
mkdir -p searxng
cat > searxng/settings.yml << 'EOF'
use_default_settings: true

server:
  secret_key: "your-secret-key"
  limiter: false
  image_proxy: true

search:
  safe_search: 0
  formats:
    - html
    - json

ui:
  static_use_hash: true
EOF
```

**⚠️ `- json`の記述が必須。** これがないとOpen WebUIとの連携時に403エラーが発生する。

### Step 3: Dockerで起動

Open WebUIがポート8080を使用しているため、SearXNGは8081で起動する：

```bash
sudo docker run -d \
  --name searxng \
  -p 8081:8080 \
  -v $(pwd)/searxng:/etc/searxng \
  --restart always \
  searxng/searxng:latest
```

### Step 4: 動作確認

```bash
curl "http://localhost:8081/search?q=test&format=json"
```

JSONレスポンスが返ってくればOK。

### Step 5: Open WebUIの設定変更

1. 管理者パネル → 設定 → Web検索
2. **Web検索エンジン**を`searxng`に変更
3. **SearXNG URL**に以下を入力：

```
http://localhost:8081/search?q=<query>
```

4. **検索結果数**を`5`〜`10`に設定
5. 保存

---

## ハマりポイント

| 問題 | 原因 | 対処法 |
|------|------|--------|
| ポート競合 | Open WebUIが8080を使用中 | SearXNGを8081で起動 |
| 403エラー | settings.ymlにjson形式が未設定 | `- json`を追加して再起動 |
| HTMLが返ってくる | `--network=host`でポート競合 | `-p 8081:8080`でポートマッピング |
| 回答が古い | モデルの学習データを優先 | プロンプトで「Web検索して」と明示 |

---

## コンテキスト長の設定

Web検索で取得したページは大量のトークンを消費する。モデルのデフォルトのコンテキスト長を確認してから設定する：

```bash
ollama show gemma3:12b-it-qat
# context length: 131072
```

Open WebUIのモデル設定で`num_ctx`をデフォルト（131072）のままにしておくのが最善。下げると情報が切り捨てられ回答の質が下がる。

---

## 最新情報取得の限界と使い分け

SearXNGを導入してもGoogleが`access denied`を返すケースがあり、最新ニュースの取得精度はクラウドAIに劣る場合がある。

**現実的な使い分け：**

```
最新ニュース・リサーチ  → Claude / Perplexity（クラウドAI）
日記・壁打ち・翻訳      → ローカルLLM（プライバシー重視）
AtCoder解説            → ローカルLLM（コスト削減）
一般的なWeb検索        → SearXNG（無制限・無料）
```

ローカルLLMの強みはプライバシーとコスト削減。最新情報の収集はクラウドAIの強み。用途によって使い分けるのが最も賢い運用方法。

---

## まとめ

- **SearXNG**は完全無料・無制限で70以上の検索エンジンを集約できる強力なツール
- Open WebUIとの連携は`settings.yml`に`- json`を追加するだけで動作する
- ただし最新ニュースの取得精度はクラウドAIに劣る場面がある
- **ローカルLLM + SearXNG**はプライバシーとコストを重視する用途に最適
- **最新情報が必要な場面**はClaudeやPerplexityを使い分けるのが現実的
