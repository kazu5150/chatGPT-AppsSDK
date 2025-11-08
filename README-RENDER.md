# Apps SDK Examples - Render対応版

このリポジトリは、OpenAI公式の [openai-apps-sdk-examples](https://github.com/openai/openai-apps-sdk-examples) をRenderで簡単にデプロイできるように修正したバージョンです。

## 公式版との違い

公式版はローカル開発を想定しており、2つのプロセス（静的アセットサーバー + MCPサーバー）を別々に起動する必要があります。

このフォークでは、**Renderで1つのサービスとしてデプロイできる**ように以下の修正を加えています：

### 修正内容

1. **静的ファイル配信の追加** (`pizzaz_server_python/main.py`)
   - FastAPIに`/assets`エンドポイントを追加
   - ウィジェットのJS/CSSを配信可能に

2. **アセットパスの修正** (`build-all.mts`)
   - HTMLファイル内のパスに`/assets/`プレフィックスを追加

3. **ビルド済みアセットを含める** (`.gitignore`)
   - `assets/`ディレクトリをGit管理に含める
   - Renderのビルドプロセスを簡略化

## Renderへのデプロイ方法

### 1. このリポジトリをフォーク

GitHubでこのリポジトリをフォークしてください。

### 2. Renderでプロジェクト作成

1. [Render](https://render.com)にサインイン
2. 「New」→「Web Service」を選択
3. フォークしたリポジトリを選択

### 3. プロジェクト設定

- **Name**: 任意のプロジェクト名
- **Environment**: Python
- **Build Command**:
  ```bash
  pnpm install && pnpm run build && pip install -r pizzaz_server_python/requirements.txt
  ```
- **Start Command**:
  ```bash
  uvicorn pizzaz_server_python.main:app --host 0.0.0.0 --port $PORT
  ```

### 4. 環境変数設定

- **Key**: `BASE_URL`
- **Value**: `https://your-app-name.onrender.com` （デプロイ後に正しいURLに更新）

### 5. デプロイ

「Create Web Service」をクリックしてデプロイ開始。

### 6. 環境変数を更新

デプロイ完了後：
1. Environment → `BASE_URL`を正しいURLに更新
2. Manual Deploy → Deploy latest commit で再デプロイ

### 7. ChatGPTで接続

MCPエンドポイント: `https://your-app-name.onrender.com/mcp`


## ローカル開発

公式版と同じ手順でローカル開発できます：

```bash
# ウィジェットをビルド
pnpm install
pnpm run build

# 静的アセットサーバー（別ターミナル）
pnpm run serve

# MCPサーバー（別ターミナル）
python -m venv .venv
source .venv/bin/activate
pip install -r pizzaz_server_python/requirements.txt
python pizzaz_server_python/main.py
```

## クレジット

オリジナル: [OpenAI Apps SDK Examples](https://github.com/openai/openai-apps-sdk-examples)

このフォークはRenderデプロイ用の最小限の修正のみを加えています。

## ライセンス

オリジナルのMITライセンスを継承しています。
