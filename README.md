# M&A CRM デモ（開発デモ版）

株式会社企業革新機構による、M&A特化 AIネイティブCRM の先行開発プロトタイプ（静的HTML・単一ファイル）。
すべてのデータは架空です。

## 構成
- `index.html` … デモ本体（依存なし・単一ファイル）
- `vercel.json` … noindex ヘッダー・キャッシュ無効化

## デプロイ手順（GitHub → Vercel）
1. GitHubで新規リポジトリを作成（**Private推奨**。例: `ma-crm-demo`）
2. このフォルダで:
   ```bash
   git init
   git add .
   git commit -m "M&A CRM demo"
   git branch -M main
   git remote add origin https://github.com/<あなたのアカウント>/ma-crm-demo.git
   git push -u origin main
   ```
3. https://vercel.com → Add New… → Project → 上記リポジトリをImport
4. Framework Preset は **Other** のまま、Build設定は変更不要（静的サイトとして自動配信）→ Deploy
5. 発行された `https://ma-crm-demo-xxxx.vercel.app` を共有リンクとして使用

## GitHubを使わない最短ルート（Vercel CLI）
```bash
npm i -g vercel
cd このフォルダ
vercel --prod
```
→ 表示されるURLがそのまま共有リンクになります。

## 更新方法
`index.html` を差し替えて `git push`（またはもう一度 `vercel --prod`）するだけで自動再デプロイされます。
