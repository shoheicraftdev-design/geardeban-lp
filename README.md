# GearDeban — 製品LP

iPhone アプリ「GearDeban（ギアデバン）」（内部名 CampGearLog）の製品紹介ページ。GitHub Pages で公開する想定。

- 公開URL: https://shoheicraftdev-design.github.io/geardeban-lp/ **公開済**（2026-08-24）
- App Store: **公開中**。`https://apps.apple.com/jp/app/geardeban-%E3%82%AE%E3%82%A2%E3%83%87%E3%83%90%E3%83%B3/id6800662584`
- サポート / プライバシーポリシー / 利用規約: https://shoheicraftdev-design.github.io/geardeban-support/

## 位置づけ

Sodato LP（`sodato-lp`）・えも日LP（`emo-diary-lp`）と同じく、**匿名ライン（note・Xで製品名を出さない）を維持したまま
アプリ名とストアURLを出せるチャネル**。ASC のマーケティングURLに設定する。
サポート・法務ページは別リポジトリ `geardeban-support` が持つ（ここには置かない）。

## 内容の版

**v2.6（審査提出前。公開は審査通過後）に合わせて更新。** No.08 にチェックリストの最終使用日と「出番なし」「忘れた」の印を足して画面（shot-checklist）を差し替え、積載リストの入口をキャンプ一覧の左上の「…」に直した。「カテゴリで整理できる」の段にタイル表示を足した。v2.5 ではギア詳細・キャンプ詳細が見るだけの画面になったのに合わせて No.01 の記述と画面（shot-history・shot-camp）を直し、「何回忘れたか」の記述を外した。v2.4 では「カテゴリで整理できる」の段に、ギアを手で並べ替える・名前やメモで探す・似たギアを複製する、の3つを足した。v2.3 では積載リストと出発前のチェックリストを No.08、ギアに貼る QR ラベルを No.09 として節を新設した（2列の節は No.10—No.11）。v2.2 ではキャンプ写真ページ（No.06）とピンチでの拡大・縮小、v2.1 では出番写真ページ（No.05）、v2.0 では「忘れた」・写真の左右送り・消耗品タブを足している。
文言の正本: **この LP 自身**。ASC の説明文と揃えなくてよい（2026-10-05 CEO 決裁・全製品）。機能の事実関係はアプリ側を参照し、下の「文言のルール」の禁止事項は引き続き守る。機能の参照先:
`camp-gear-log/docs/appstore/v2.0-store-listing.md`・`docs/appstore/ver-2.1-submission.md`・`docs/appstore/ver-2.2-submission.md`・`docs/appstore/ver-2.3-submission.md`・`docs/appstore/ver-2.4-submission.md`・`docs/01_product_vision.md`。

経緯: v1.0 で作成 → 2026-08-24 に v1.1 へ差し替え → 2026-09-28 に v1.2 へ更新 → 2026-10-11 に v2.0 へ更新 → 2026-10-23 に v2.1 へ更新 → 2026-11-03 に v2.2 へ更新 → 2026-12-03 に v2.3 へ更新 → 2026-12-15 に v2.4 へ更新 → 2026-12-17 に v2.5 へ更新 → v2.6 の更新案を ver-2.6 ブランチに作成（公開は審査通過後）。

## 素材

`shot-add` / `shot-master-edit` は v1.2 以前の撮影で、タブバーが3タブのまま（v2.0 は4タブ）。撮り直すときは CEO 提供の写真入りで撮る。`shot-history` / `shot-camp` は v2.5 の掲載用画面（写真は Pexels。出どころはアプリ側 `docs/appstore/screenshots/next-impact/README.md`）。

`images/` のスクリーンショットは、アプリ側リポジトリ `camp-gear-log` の
`docs/appstore/screenshots/v1.1/iphone-6.5-1284x2778/`（v1.1 掲載用）を長辺640pxへ縮小したもの。
`shot-add.png`（ギアを追加）のみ v1.1 で再撮影されていないため、v1.0 の
`docs/appstore/screenshots/iphone-6.7-1284x2778/05_add-gear.png` をそのまま使用（この画面は v1.1 で変更なし）。
差し替える場合は元の 1284×2778 から作り直すこと。`appicon.png` は
`CampGearLog/Resources/Assets.xcassets/AppIcon.appiconset/app-icon-1024.png` の縮小（256px）。

2026-10-05: リデザイン(d-lb8tnx の後)に合わせ、写真入りの3枚(history/add/camp)を iPhone 14 Plus シミュレータ(1284×2778)で撮り直し、長辺640pxへ縮小。
写真は CEO 提供の素材(`hero.jpg`=焚き火、ギア・キャンプの写真3枚)。⚠️ シミュレータは写真の縮小版が生成されず一覧で「写真が見つかりません」になるため、
撮影ビルドだけ PhotoLibraryResolving に一時パッチ(cloud識別子を使わない・サムネイルも highQualityFormat)を当てた(コミットしていない。実機の挙動とは差がない)。

| ファイル | 元 |
| :--- | :--- |
| `shot-camp-photos.png` | **2026-11-03** アプリ側 `docs/appstore/screenshots/v2.2/iphone-6.3-1206x2622/07_camp-photos.png`（v2.2 掲載用・写真は v2.1 と同じ素材）を長辺640pxへ縮小 |
| `shot-checklist.png` | **2026-12-17** アプリ側 `docs/appstore/screenshots/next-impact/source/screens/08_camp-checklist.png`（v2.6 掲載用・最終使用日と前回の印・写真なしのデモデータ）を長辺640pxへ縮小 |
| `shot-label.png` | **2026-12-02** アプリ側 `docs/appstore/screenshots/v2.3/iphone-6.3-1206x2622/09_gear-label.png`（v2.3 掲載用）を長辺640pxへ縮小 |
| `shot-scene-photos.png` | **2026-10-23** アプリ側 `docs/appstore/screenshots/v2.1/iphone-6.3-1206x2622/06_scene-photos.png`（v2.1 掲載用・CEO 提供の写真をロゴと人が写らないよう切り抜いて撮影）を長辺640pxへ縮小 |
| `shot-add.png` | **2026-10-05 LP用に撮影**（v1.2・ギアを追加・代表写真にランタン） |
| `shot-usage.png` | v2.0 `01_gear-usage.png`（6.9" から長辺640px・持って行ったギアを記録・念のため／出番なし） |
| `shot-history.png` | **2026-12-16** アプリ側 `docs/appstore/screenshots/next-impact/source/screens/02_gear-history.png`（v2.5 掲載用・ギアの見る画面・使用履歴タブ）を長辺640pxへ縮小 |
| `shot-category.png` | v2.0 `03_gear-list-category.png`（6.9" から長辺640px・カテゴリ単位表示・手放したバッジ） |
| `shot-consumable.png` | v2.0 `05_consumable-list.png`（6.9" から長辺640px・消耗品タブ） |
| `shot-camp.png` | **2026-12-16** アプリ側 `docs/appstore/screenshots/next-impact/source/screens/04_camp-detail.png`（v2.5 掲載用・キャンプの見る画面・ギアタブ）を長辺640pxへ縮小 |
| `shot-master-edit.png` | v1.1 `05_master-edit.png`（マスタ編集・カテゴリ追加/並び替え） |

## 文言のルール（アプリ側 `docs/appstore/v1-store-listing.md` の禁止事項を継承）

書いてはいけない:

- **「完璧に管理」「もう忘れない」** … 誇大。忘れ物防止アプリではない
- **「ギアを減らせます」「無駄が分かります」** … 断定。記録が示すのは事実だけで、判断はユーザーがする
- 他アプリとの比較・優劣（固有名詞での名指し）

訴求の軸は v1.2 から「持っているギアの把握」と「どう使ったかの記録」の2本（決裁 `d-mu06vo`）。
「使わなかった」は記録の結果であって看板にしない（念のため／出番なしの記録機能そのものは残っている）。
