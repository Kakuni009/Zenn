# Kaggle MCPを設定しようとしたら詰みかけた話

## はじめに

Claude CodeからKaggleを直接操作できるようになる「Kaggle MCP」を設定しようとしたら、思わぬところで詰まりました。同じところで悩む人の参考になればと思い、ハマりポイントと解決策をまとめます。

---

## やりたかったこと

Claude CodeのMCP機能を使って、Kaggleのデータセットやコンペ情報にアクセスできるようにしたかった。

KaggleはリモートMCPサーバー（`https://www.kaggle.com/mcp`）を公式に提供しているので、これを使えば簡単に繋がると思っていた。

---

## 詰まりポイント①：OAuth認証が通らない

### 症状

```
Error: client_secret_basic authentication requires a client_secret
```

### 何が起きているか

Claude CodeのOAuthフローはOAuth 2.1のpublic client（client_secret不要）として動作する。しかしKaggleのOAuthサーバーはトークン交換時に`client_secret_basic`認証方式を要求してくる。この**仕様の不一致**が原因。

ブラウザでの認証画面（Approve）は正常に表示されるし、`Authentication Successful`まで進む。なのにClaude Code側ではずっとエラーのまま。一見すると何が悪いのかわからない。

### 結論

**KaggleのリモートMCPサーバーはClaude CodeのOAuthフローと現時点では相性が悪い。** Kaggle側の実装が修正されるまで待つか、別の方法を使う必要がある。

---

## 解決策：ローカルstdioサーバーに切り替える

リモートMCPの代わりに、ローカルで動くstdio方式のMCPサーバーを使う。

今回は [`Galaxy-Dawn/kaggle-mcp`](https://github.com/Galaxy-Dawn/kaggle-mcp) を使用。OAuth不要でAPIトークンだけで動く。

### 設定手順

**1. `~/.claude.json` を直接編集する**

`claude mcp add-json`コマンドはPowerShellのJSON引数の扱いで失敗しやすいので、設定ファイルを直接編集するのが確実。

```powershell
notepad $env:USERPROFILE\.claude.json
```

最外層のJSONオブジェクトに以下を追加：

```json
"mcpServers": {
  "kaggle-local": {
    "type": "stdio",
    "command": "uvx",
    "args": ["kaggle-mcp-server"],
    "env": {
      "KAGGLE_API_TOKEN": "KGAT_xxxxxxxxxxxxxxxxxx"
    }
  }
}
```

---

## 詰まりポイント②：JSONが壊れた

### 症状

```
Configuration Error
The configuration file at C:\Users\xxx\.claude.json contains invalid JSON.
JSON Parse error: Expected '}'
```

### 何が起きているか

`~/.claude.json`は`cachedGrowthBookFeatures`という巨大なオブジェクトを含んでいる。手動編集でそこに誤ってMCP設定を混入させてしまうと、JSONとして壊れる。

### 解決策

テキストエディタで`cachedGrowthBookFeatures`の**外側**、JSONの最外層に`mcpServers`を追加する。ファイル末尾の`}`の直前が安全。

---

## 詰まりポイント③：設定は正しいのに接続失敗

### 症状

JSONを直してClaude Codeが起動できたのに：

```
kaggle-local: uvx kaggle-mcp-server - ✗ Failed to connect
```

### 原因

`.claude.json`の`env`設定が、Claude Code起動時のシェル環境に`KAGGLE_API_TOKEN`がない場合、正しく渡されないことがある。

### 解決策

PowerShellで環境変数をセットしてからClaude Codeを起動する：

```powershell
$env:KAGGLE_API_TOKEN = "KGAT_xxxxxxxxxxxxxxxxxx"
claude mcp list
```

これで接続できた：

```
kaggle-local: uvx kaggle-mcp-server - ✓ Connected
```

毎回セットしなくて済むよう、PowerShellプロファイル（`$PROFILE`）に記載しておくのが良い。

---

## まとめ

| 問題 | 原因 | 解決策 |
|------|------|--------|
| `client_secret_basic`エラー | KaggleリモートMCPとClaude CodeのOAuth仕様の不一致 | ローカルstdioサーバーに切り替え |
| JSON破損 | `cachedGrowthBookFeatures`内に誤挿入 | 最外層に`mcpServers`を追加 |
| 接続失敗 | `KAGGLE_API_TOKEN`が環境変数に存在しない | PowerShellプロファイルに設定 |

公式リモートMCPがOAuth 2.1のpublic client仕様に対応すれば、将来的にはシンプルに繋がるようになるはず。それまでは`uvx kaggle-mcp-server`のローカル方式が現実的な選択肢。
