## `[vite-node] [plugin:vite:vue] [VITE_ERROR] /pages/index.vue?macro=true`とでる
![image](https://github.com/NUTFes/group-manager-2/assets/50622120/df241feb-4388-4818-8038-d2ff8cd092a8)

解決方法
- node_moduleを削除する
- `docker compose run --rm user_front npm install`

原因解決slack https://nut-m-e-g.slack.com/archives/C0158CX350Q/p1684231903330569

これで解決するはず

## 本番環境で以下の画面が発生する
![image](https://github.com/NUTFes/group-manager-2/assets/50622120/55b0fddf-518d-4e46-89d6-2b84beb42d6f)
解決方法
- シークレットウィンドウで開く
- 適当なパス（/hogehoge）とか入力する
いずれかを選択することで開く
[解決slack](https://nut-m-e-g.slack.com/archives/C0158CX350Q/p1684905703588139)

## 開発環境で以下が発生する
![image](https://github.com/NUTFes/group-manager-2/assets/107479066/c120cb8e-8d6b-4a6e-ba26-75da613c59f0)
- `docker compose down`
- `docker compose up` で治る

## 開発環境で以下の画面が発生する
![image](https://github.com/NUTFes/group-manager-2/assets/107479066/c8af56ad-3b54-4699-8c50-0df96b39ed59)
解決方法
- apiも立ち上げる
- `docker compose down -v` `make db` を打つ

##  データベースにアクセスできない「Can't connect to MySQL server on 'db' (115)」がでる
make dbと打ったら出た

解決方法
- 再度 make dbを入力する
