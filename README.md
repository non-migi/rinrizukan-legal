# rinrizukan-legal

「4コマでわかる 倫理・哲学図鑑 / Philosophy in 4 Panels」（bundle: com.rinrizukan.rinrizukan）のサポートサイト（GitHub Pages）。

- `/` — サポートトップ（FAQ 付き）
- `/privacy/` — プライバシーポリシー（日英）
- `/terms/` — 利用規約（日英）

公開URL: https://non-migi.github.io/rinrizukan-legal/

## メモ

構成と文面は姉妹アプリの `behavioraleconlab-legal` を元にしている。違いは次のとおり。

- 広告・感想送信は無い。分析は Aptabase（匿名の利用イベント。2026-12-18 に追加、送信の入口は `RinriZukan/Core/Services/Analytics.swift`）。
  思考実験・診断の答えと診断の結果はイベントに入れない。送るイベントを増やしたら、プライバシーポリシー2章の後半も直す。
- 思考実験の答えは CloudKit の公開データベース（`ExperimentVote`: 実験ID・問いの番号・選んだ番号）へ匿名で送る
  （`RinriZukan/Core/Services/ExperimentTally.swift`）。iCloud 未サインインの端末では送らない。記録に付く匿名の作成者IDもポリシーに書いてある。
  送る項目を増やしたら、プライバシーポリシー2章の表も直す。
- アプリ内に言語の切り替えは無く、端末の言語設定に従う（`LanguageManager`）。
- 課金は買い切り「完全版」（¥760）1つ。復元は「自分」タブの「購入を復元」。
