# Kaggle CLI で 401 Unauthorized が止まらない時の真因
## kaggle.json は正しいのに弾かれる罠と、CLI 1.6.17 ピン留めの理由

---

## TL;DR

- **症状**: `~/.kaggle/kaggle.json` を正しく配置しても `kaggle` コマンドが `401 Unauthorized` を返す
- **真因**: Kaggle CLI **1.8.x / 2.x** は新しい gRPC 風エンドポイント (`api.kaggle.com/v1/<service>.<Service>/<Method>`) を叩くが、これが **`LEGACY_API_KEY` 認証（普通の kaggle.json）を 401 で拒否する**
- **解決**: `pip install "kaggle==1.6.17"` で旧エンドポイント対応版にダウングレード
- **おまけ**: PowerShell の永続化構文は bash の `export` と全く違うので、env 変数で運用するなら要注意

---

## 何が起きていたか

Windows 11 + miniconda の環境で、Kaggle API を「永続的に」使えるようにしたかった。やった事はシンプル:

1. Kaggle Settings から「Create New Token」で `kaggle.json` をダウンロード
2. `C:\Users\<user>\.kaggle\kaggle.json` に配置
3. `kaggle competitions list` で確認

期待: コンペ一覧が表示される。
現実:

```
401 Client Error: Unauthorized for url:
https://api.kaggle.com/v1/competitions.CompetitionApiService/ListCompetitions
```

トークンを再発行しても、`Expire API Token` で古い鍵を無効化してから入れ直しても、同じ 401。

---

## ハマりポイント①: 「永続化」を env 変数でやろうとした

最初に試したのは bash 風の以下:

```bash
export KAGGLE_API_TOKEN=...
```

これには **二重の罠** がある。

### 罠 1: kaggle CLI は `KAGGLE_API_TOKEN` を見ていない

公式が読むのは:

| 変数名 | 内容 |
|--------|------|
| `KAGGLE_USERNAME` | ユーザー名 |
| `KAGGLE_KEY` | API キー |

`KAGGLE_API_TOKEN` という変数はそもそも存在しない。いくら設定しても無効。

### 罠 2: PowerShell の `$env:` は揮発的

bash の `export VAR=value` に対応する PowerShell は:

```powershell
# 現在のセッションだけ（揮発）
$env:KAGGLE_USERNAME = "your_name"
$env:KAGGLE_KEY      = "your_key"

# ユーザー単位で永続化（再起動後・新シェルで有効）
[Environment]::SetEnvironmentVariable("KAGGLE_USERNAME", "your_name", "User")
[Environment]::SetEnvironmentVariable("KAGGLE_KEY",      "your_key",  "User")
```

`setx` でも永続化できるが、**値を 1024 文字に切り詰める**癖があり、現在のシェルにも反映されない（新しいシェルからのみ有効）。`[Environment]::SetEnvironmentVariable(..., "User")` の方が安全。

### そもそも env 変数は不要

**`~/.kaggle/kaggle.json` を置いた時点で永続化されている**（ファイルなので再起動後も残る）。env 変数を別途設定する必要はない。

ここで env 変数の話は終了し、本題の 401 に戻る。

---

## ハマりポイント②: 鍵は正しいのに CLI だけ通らない

鍵自体が壊れているのか、CLI 側の問題なのかを切り分けるため、**直接 HTTP で旧エンドポイントを叩いてみる**:

```powershell
$j   = Get-Content "$env:USERPROFILE\.kaggle\kaggle.json" -Raw | ConvertFrom-Json
$pair = "$($j.username):$($j.key)"
$b64  = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))

Invoke-WebRequest `
    -Uri 'https://www.kaggle.com/api/v1/competitions/list?page=1' `
    -Headers @{Authorization="Basic $b64"} `
    -UseBasicParsing
```

結果:

```
HTTP 200 - OK
[{"titleNullable":"ARC Prize 2026 - ARC-AGI-3", ...
```

**鍵は完全に有効**。問題は CLI の方にある。

`kaggle config view` を見ると:

```
- username: taku09
- auth_method: LEGACY_API_KEY
- path: None
```

CLI 自身は「自分は legacy API key を使っている」と認識している。なのに新エンドポイントを叩いて 401 を食らっている、というチグハグな状態。

---

## 真因: Kaggle CLI 2.x の認証移行バグ

Kaggle CLI のバージョンとエンドポイントの対応はこうなっている:

| CLI バージョン | 叩くエンドポイント | LEGACY_API_KEY 認証 |
|---|---|---|
| `1.6.x` (例: 1.6.17) | `https://www.kaggle.com/api/v1/...`（旧 REST） | ✅ 通る |
| `1.8.x` | `https://api.kaggle.com/v1/<service>.<Service>/<Method>`（新 gRPC 風） | ❌ 401 |
| `2.x` | 同上 | ❌ 401 |

**`pip install kaggle` でデフォルトで入る最新版（2.x）は kaggle.json 認証を受け付けない**。これが「永続化したのに動かない」の正体。

---

## 解決: 1.6.17 にダウングレード

```powershell
pip install "kaggle==1.6.17"
kaggle competitions list -p 1
```

```
Warning: Looks like you're using an outdated API Version,
please consider updating (server 2.0.2 / client 1.6.17)

ref                                                            deadline             reward
https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3   2026-11-02 23:59     850,000 Usd
https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2   2026-11-02 23:59     700,000 Usd
...
```

**動く**。outdated 警告は無視で OK。

### `pip install --upgrade kaggle` の罠

何かの拍子に `pip install --upgrade kaggle` を叩くと 2.x に上がって再び 401 になる。確実にピン留めするには:

```powershell
# requirements.txt を作って固定
"kaggle==1.6.17" | Out-File -Encoding utf8 "$env:USERPROFILE\.kaggle\requirements.txt"

# 復旧時
pip install -r "$env:USERPROFILE\.kaggle\requirements.txt"
```

---

## 401 が出たときの切り分けフロー

```
401 Unauthorized
  │
  ├── まず `kaggle config view` を確認
  │     │
  │     └── auth_method: LEGACY_API_KEY が出ている？
  │           │
  │           ├── Yes → CLI バージョン問題の疑い
  │           │         → pip install "kaggle==1.6.17"
  │           │
  │           └── No  → kaggle.json の場所/形式が間違っている
  │                     → ~/.kaggle/kaggle.json に正しいJSONで置く
  │
  └── 鍵自体の有効性を疑うなら、上記の Invoke-WebRequest で
      旧エンドポイントを直接叩く
        │
        ├── 200 → 鍵は OK、CLI 側の問題
        └── 401 → Kaggle Settings で Expire → Create New Token
```

---

## 配置とアクセス権の作法

`kaggle.json` は API 鍵そのもの。本人以外が読めないように ACL を絞る:

```powershell
icacls "$env:USERPROFILE\.kaggle\kaggle.json" /inheritance:r /grant:r "${env:USERNAME}:F"
```

これで継承を切って、現在のユーザーだけにフルコントロールを付与。CLI が「kaggle.json is readable by others」と警告を出す挙動への対策にもなる。

---

## まとめ

- **kaggle.json は `~/.kaggle/` に置けばその時点で永続。env 変数は不要**
- **読まれる env 変数は `KAGGLE_USERNAME` + `KAGGLE_KEY`、`KAGGLE_API_TOKEN` ではない**
- **PowerShell の永続化は `[Environment]::SetEnvironmentVariable(..., "User")`**
- **CLI 1.8.x / 2.x は LEGACY_API_KEY を 401 で弾く → `kaggle==1.6.17` にピン留め**
- **401 切り分けは「直接 HTTP で旧エンドポイントを叩いて鍵単体の有効性を見る」が最速**

「`pip install kaggle` で最新版を入れたら動く」という素朴な期待が裏切られる、地味だが嵌りやすい落とし穴の記録。

---

## 環境

- Windows 11 Home (10.0.26200)
- PowerShell 5.1
- miniconda3 (Python 3.11)
- Kaggle CLI 1.6.17（ピン留め）
- 検証日: 2026-05-09
