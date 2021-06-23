Welcome to the ProjectS wiki!
エラー時の対処方法
Errno::EACCES: Permission denied  <---rails のバグなので気にしないでください。
Couldn't drop database 'db/development.sqlite3' <---これが出たら以下の手順で解決してくださいm(_ _)m
1.dbの中にあるdevelopment.sqlite3を削除してください
2.rails db:migrateをターミナルで実行してください
以上を実行してもエラーが起きたら原先生または坂根先生に聞いてください。
