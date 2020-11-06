## 本番環境について

### 構成

#### ネットワーク
VPC (bokin-vpc) の中に 三つサブネットがあります.
VPC のページからいろいろ確認できます

- bokin-db-subnet-group ()
  - bokin private subnet 1
  - bokin private subnet 2
- bokin public subnet

##### bokin-db-subnet-group

- 外部からのアクセス不可
  - bokin-db-securitygroup でネットワークへのアクセスを定義
- DB用
- subnet **group** はRDSのページから確認できる

##### bokin public subnet

- 外部からのアクセス可能
- ECS用

#### ECSについて

- `bokin-ecs-cluster`を用意

- デプロイの様子はここから確認

https://ap-northeast-1.console.aws.amazon.com/ecs/home?region=ap-northeast-1#/clusters/bokin-ecs-cluster/services/bokin-service/deployments

#### コンテナに渡す環境変数

- タスク定義で渡す環境変数などを定義しています.

https://ap-northeast-1.console.aws.amazon.com/ecs/home?region=ap-northeast-1#/taskDefinitions/bokin-task/status/ACTIVE

- 秘匿値はSystem Manager > パラメータストアで管理

##### 環境変数の追加
- タイプ　安全な文字列
- あとはデフォ
- Tagも追加 (app: bokin)

##### タスクの変更
- タスクの変更は 「新しいタスクの定義」 > EC2
- JSONで設定 (どんなJSONが必要かは木内に聞いて)

注: taskを変更したらもっかいデプロイ