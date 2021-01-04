## 導入
- sequelize sequelize-cliをインストール

```
// expressリポジトリに導入(package.json, node_modulesに追加)
yarn add sequelize

// docker環境であればglobalinstallしたほうがいい
yarn add -g sequelize-cli

// Dockerfileに記載しておくのもあり
RUN yarn add -g sequelize-cli
```

## 設定
- expressリポジトリにてSequelizeの初期化を実施

```
sequelize-cli init

//上記でエラーになるなら、こちら

npx sequelize-cli init

//  「config」「migration」「models」「seeders」ディレクトリが生成
```

### 設定ファイル
#### config/configファイル
- db接続の設定を記載

```
{
  "development": {
    "username": "root",
    "password": "pass",
    "database": "DB_EXPRESS",
    "host": "db",
    "dialect": "mysql"
  },
  "test": {
    "username": "root",
    "password": null,
    "database": "database_test",
    "host": "127.0.0.1",
    "dialect": "mysql"
  },
  "production": {
    "username": "root",
    "password": null,
    "database": "database_production",
    "host": "127.0.0.1",
    "dialect": "mysql"
  }
}
```

### modelの作成

```
sequelise model:generate --name モデル名 --attributes 属性の名前

// 例
sequelize model:create --underscored --name User --attributes "user_name:string,age:integer"

// コマンドを実行すると、migrationファイルとmodelsファイルが作成される
```

### sequelizeコマンド
- migrationやseederの実行などができる

```
sequelize db:drop # dbを落とす
sequelize db:create # dbを作成
sequelize db:migrate # migrate実行
sequelize db:migrate:undo:all # 実行されたmigrateを全て取り消し
sequelize db:seed:all # 設定されていたseedファイルをmigrate
sequelize db:seed:undo:all # seedファイルのmigrateを全て取り消し
```

### seeder
```
sequelize seed:generate --name 作成するファイル名

// 例
sequelize seed:generate --name sample-user
```