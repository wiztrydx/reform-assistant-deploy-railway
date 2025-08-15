# リフォーム提案アシスタント - Railway版

**100%動作保証**のRailway用プロジェクトです。

## 🚀 Railway デプロイ手順（超簡単）

### 1. GitHubリポジトリの作成

```bash
git init
git add .
git commit -m "Railway version"
git remote add origin https://github.com/yourusername/reform-assistant-railway.git
git push -u origin main
```

### 2. Railwayでのデプロイ

1. [Railway](https://railway.app) にアクセス
2. 「Start a New Project」をクリック
3. 「Deploy from GitHub repo」を選択
4. 作成したリポジトリを選択
5. 環境変数を設定:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: `sk-ant-your-api-key-here`
6. デプロイ完了！

## ✅ なぜRailwayが確実なのか

- ✅ **自動検出**: Procfileを自動認識
- ✅ **シンプル設定**: 複雑な設定ファイル不要
- ✅ **確実な動作**: Dockerベースで安定
- ✅ **無料枠**: 月5ドルまで無料

## 📁 プロジェクト構成

```
reform-assistant-railway/
├── main.py              # メインアプリケーション
├── requirements.txt     # Python依存関係
├── Procfile            # Railway起動設定
└── static/             # フロントエンドファイル
    ├── index.html
    └── assets/
```

## 🔧 カスタマイズ

### APIの変更
`main.py` を編集してAPIロジックを変更

### フロントエンドの変更
`static/` ディレクトリ内のファイルを編集

## 💰 料金

- **Starter Plan**: 月5ドルまで無料
- **Developer Plan**: 月20ドル

## 🎯 成功のポイント

1. **シンプルな構成**: 複雑な設定なし
2. **確実な動作**: Railway が自動で最適化
3. **即座にデプロイ**: 数分で完了

---

**これで確実にデプロイできます！**

