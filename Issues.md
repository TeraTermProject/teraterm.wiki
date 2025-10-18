# issues の扱い方

1. 内容を確認する
   - Bug
     - 再現確認できるか
     - 仕様ではないか
   - Feature request
     - 使い方で対応できることではないか
     - リクエストに通りにするのが Tera Term / 端末エミュレータ / ソフトウェアとして妥当か
2. トリアージ
   - Issue Type
     - 内容に問題がなければ設定する
   - Labels
     - ↑に問題がなければ設定する
     - "Needs MFC" ... バグ修正は stable へマージする / "No MFC" ... 新機能はマージしない / 都度判断のものもある
     - "Needs Changelog" ... 変更履歴必要 / "No Changelog" 変更履歴不要 のどちらか
3. Milestone
   - 内容を確認した結果修正の目途がつく、次のリリースをめどに直す強い意志・または必要性がある、なら Milestone を設定する
   - Milestone は定期リリースのみ作成している