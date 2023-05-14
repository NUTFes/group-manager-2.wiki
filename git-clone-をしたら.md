0. 権限を与えてディレクトリ移動  
`sudo chown -R <username> group-manager-2`  
`cd group-manager-2`

`webhook.env`ファイルがないというエラーが出るので  `webhook.env` などでファイルを追加後、[NUTMEG-envfile リポジトリの webhook.env](https://github.com/NUTFes/envfiles/blob/main/group-manager-2/webhook.env)をコピーする。その後 `source ./webhook.env` を実行する。

1. dockerのbuild  
`docker-compose build`
  
2. いろいろ環境を整える  
`docker-compose run --rm api rails db:create`  
`docker-compose run --rm api rails db:migrate`  
`docker-compose run --rm api rails db:seed_fu`  
`docker compose run --rm api rails db:seed_fu FIXTURE_PATH=db/fixtures/develop`

`docker-compose run --rm view npm install`  

`docker-compose run --rm admin_view npm install` 

`docker-compose run --rm user_front npm install` 
    
3. 確認  
`docker-compose up`    

以下にアクセスする．  
`http://localhost`（ユーザー用API）  
`http://localhost:8002`（ユーザー用フロント）  
`http://localhost:8000`(管理者用フロント)   


railsコンソールの確認コマンド
docker compose run --rm api rails c