# Day081 Story — Wet Shoe Dry Queue

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day081専用にテーマをseed固定して再生成時の見た目を安定化
- utility用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: wet_shoe_dry_queue
- Mechanic: tray_sort
- Input/Output: item_cards -> pickup_lanes
- Audience Promise: 翌朝困る靴から先に乾かせる。
- Publish Hook: 靴、濡れ具合、翌朝の出発時刻を入れると、乾かす順と置き場が見える。
- Complexity Tier: small
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day081｜濡れ靴乾かし順
濡れ靴を乾かす順番を決めるツールです。
