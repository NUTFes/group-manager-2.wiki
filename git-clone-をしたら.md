0. 権限を与えてディレクトリ移動  
`sudo chown -R <username> group-manager2`  
`cd group-manager-2`

1. dockerのbuild  
`docker-compose build`
  
2. いろいろ環境を整える  
`docker-compose run --rm api rails db:create`  
`docker-compose run --rm api rails db:migrate`  
`docker-compose run --rm api rails db:seed_fu`  
`docker-compose run --rm admin_api rails db:migrate`  
`docker-compose run --rm view npm install`  
`docker-compose run --rm admin_view npm install`  
    
3. 確認  
`docker-compose up`    

以下にアクセスする．  
`http://localhost`（ユーザー用API）  
`http://localhost:3000`（管理者用API）  
`http://localhost:8080`（ユーザー用フロント）  
`http://localhost:8081`（管理者用フロント）  