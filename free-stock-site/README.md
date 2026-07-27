# 🚀 完全無料（ランニングコスト0円）在庫・入荷速報サイトプロジェクト

このプロジェクトは、**完全無料（0円）**で `nexxjp.com` や `tokkacat.com` と同等の超高速・自動更新型 在庫入荷速報ウェブサイトを運用するためのフルセットです。

---

## 🌟 主な特徴
- **完全無料・無制限**: サーバー代・ドメイン代・API利用料ゼロ。月数千〜数万ページの自動生成でも0円。
- **完全自動化 (GitHub Actions)**: 15分おき（カスタム可能）に最新入荷を全自動監視＆ページビルド＆公開。
- **SEO & スパム対策**: Google推奨の Schema.org 構造化データ (JSON-LD) と `sitemap.xml` / `feed.xml` を標準装備。
- **即時収益化**: Amazonアソシエイト・楽天アフィリエイト等のタグを全ボタンに自動適用。

---

## 🛠️ 公開手順（GitHub Pages での 3ステップ）

### Step 1: GitHubに新しいリポジトリを作成
1. GitHub (https://github.com/) にログインし、`free-stock-site` という名前で **Public (パブリック)** リポジトリを作成します。

### Step 2: このプロジェクトのファイルをプッシュ
ターミナルまたはコマンドプロンプトで本フォルダを開き、以下を実行します：

```bash
cd free-stock-site
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/あなたのユーザー名/free-stock-site.git
git push -u origin main
```

### Step 3: GitHub Pages の設定（クリック2回）
1. 作成した GitHub リポジトリの **[Settings]** ➔ **[Pages]** を開きます。
2. **Source** を `Deploy from a branch` に設定。
3. **Branch** で `gh-pages` / `/(root)` を選択して **[Save]** をクリック！

🎉 数分後、`https://あなたのユーザー名.github.io/free-stock-site/` でサイトが世界中に無料公開されます！

---

## ⚙️ ローカルでのテスト実行

```bash
pip install -r requirements.txt
python auto_builder.py
```

実行すると、`dist/` フォルダの中に公開用 HTML サイト一式が生成されます。`dist/index.html` をブラウザで直接開いて確認できます。
