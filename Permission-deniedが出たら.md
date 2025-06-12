# docker compose up が実行中のターミナルとは別ターミナルで実行してください。
# 以下のコマンドはアプリケーションフォルダに移動した後に実行してください。
 
# 以下のコマンドでappコンテナ内に入ります
$ docker compose exec app bash
 
# 上記コマンドが成功したら以下のコマンドを順番に実行してください
$ chown -R www-data:www-data /app/storage
$ chmod -R 775 /app/storage
 
# 上記コマンドを実行したら以下を入力してappコンテナから出ます
$ exit