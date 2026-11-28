# 沖縄魚市場 出荷・相場ナビ (`okinawa-fish-navi`) 引き継ぎ書

## 1. 目的と現在の状態・最新バージョン
- **目的**: 八重山（石垣島）および沖縄本島（JF泊・那覇）の魚市場セリ相場予測データをもとに、空輸/船便の送料・梱包費・輸送日数・生け保管（最大14日先）を加味して「地元出荷 vs 那覇出荷」の手取りを比較する漁師向けPWA。
- **現在の状態**: **完成・本番稼働中（毎日自動更新: 直近更新 `78da191`, 2026-11-29 07:13 JST）**
- **最新バージョン**: GitHub Pages `main` ブランチ運用（日次バッチから自動プッシュ）

## 2. フォルダ構成と主要ファイルの役割
```text
C:\Users\81909\Desktop\okinawa-fish-navi\  (GitHub: katoakira1114-png/okinawa-fish-navi, public)
├── index.html          # 相場ナビPWA本体（魚種選択・日別予測チャート・手取り比較・送料/手数料設定）
├── targets.html        # 対象魚種・市場ターゲット一覧ビュー
├── data/               # fish_market_system/export_and_publish_public_site.py が毎日書き出す予測JSON群
├── manifest.json       # PWA マニフェスト
├── icon-192.png / icon-512.png / favicon.ico # アプリアイコン
└── README.md           # 概要説明
```

## 3. 動かし方（Windows前提・1ステップずつ）
1. **データ更新（本リポジトリ単体では手編集しない）**:
   - 予測データは親システム `C:\Users\81909\Desktop\fish_market_system` 側で自動生成され、`export_and_publish_public_site.py` がこのフォルダの `data/` を書き換えて自動コミット＆`git push` する。
   - 手動で強制更新する場合:
```powershell
cd C:\Users\81909\Desktop\fish_market_system
python export_and_publish_public_site.py
```
2. **ローカルプレビュー**:
```powershell
cd C:\Users\81909\Desktop\okinawa-fish-navi
python -m http.server 8000
```
   - ブラウザで `http://localhost:8000/` を開く。

## 4. 外部サービスとデータの場所
- **公開URL (GitHub Pages)**: `https://katoakira1114-png.github.io/okinawa-fish-navi/`
- **GitHub リポジトリ**: `https://github.com/katoakira1114-png/okinawa-fish-navi`（public）
- **データ生成元**: `C:\Users\81909\Desktop\fish_market_system`（`katoakira1114-png/okinawa-fish-market-system`）
- **除外した大きなファイル**: なし（全体約1.9MB）

## 5. 必要なシークレット
- なし（完全静的クライアントアプリ。個人の設定・数量等はすべてブラウザ内 `localStorage` に保存され外部送信しない）。

## 6. 設計上の決定事項とその理由
1. **ログイン不要＋完全ブラウザ内計算**: 複数GoogleアカウントのスマホChromeや船上でもすぐ開け、漁師の出荷予定量や個人送料条件が外部サーバーへ漏れない設計。
2. **自動生成先としての分離**: バックエンド（`fish_market_system`, private）のDBやスクレイパーを非公開のまま、生成された公開可能JSONだけを本リポジトリ（public）へ分離配信している。

## 7. やりかけの作業・次のタスク・既知のバグ・未確認の点
- 単体でのやりかけ作業はなし（日次自動配信パイプラインの受信先として稼働中）。UI改善時は `index.html` / `targets.html` を編集して `main` へプッシュする。
- 自動プッシュが `export_and_publish_public_site.py` と競合しないよう、編集前には必ず `git pull --rebase` する。

## 8. 会話履歴の中だけで決まっている暗黙のルール・ユーザーの好み
- 予測データ（`data/`）は手編集しない（次回日次バッチで上書きされる）。
- スマホPWA（「ホーム画面に追加」）での片手操作性を最優先する。

## 9. このプロジェクトの絶対ルール
1. **公開（public）リポジトリのため、取引実績生DB・仕入コスト・APIキー等の機密情報を絶対に含めない。**
2. **編集前には `git pull` でバッチ自動コミットを取り込む。**
