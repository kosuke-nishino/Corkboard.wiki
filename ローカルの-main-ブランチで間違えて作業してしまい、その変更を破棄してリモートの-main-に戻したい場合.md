✅ 方法１：すべての変更を完全に破棄して、リモートの状態に戻す

🚨 ローカルでの変更が一切不要な場合

# 1. ローカル変更をすべて破棄（危険）
git reset --hard origin/main

# 2. 不要なファイル（Untracked files）も削除
git clean -fd

これで 完全にリモートの状態に戻ります。
