Dockerおよびdocker-composeのコマンドから  
今回HyperLedgerFabricのネットワークを構築するにあたり利用する可能性のあるものを抜粋  
用意したスクリプトを使用する分には基本的には不要

# dockerコマンド
## コンテナの確認
```
docker ps
```
起動していないものも確認したい場合は「-a」オプションをつける
```
docker ps -a
```

## 停止中のコンテナ削除
```
docker rm コンテナID
```
起動中のものも消したい場合は「-f」をつける

## 全コンテナ削除
```
docker rm -f `docker ps -aq`
```

## イメージ一覧の確認
```
docker images
```

## イメージの削除
```
docker rmi イメージID
```

## コンテナの標準出力の確認
```
docker logs コンテナ名
```

## コンテナ内でコマンド実行
```
docker exec コンテナ名 コマンド
```
HyperLedgerFabric関連のコマンド実行時によく指定されているオプション「-e」は  
環境変数をコマンド実行時に与えるためのオプション

## コンテナ内で対話形式コマンド実行
```
docker exec -it コンテナ名 コマンド
```
### このコマンドにbashを指定するとコンテナに入った様な形で作業をすることができる
```
docker exec -it コンテナ名 bash
```

## 未使用の物を一括削除する
```
# 未使用コンテナ一括削除
docker container prune 
# 未使用イメージの一括削除
docker image prune 
# 未使用ネットワークの一括削除
docker network prune 
```

# docker-composeコマンド

サービスは設定ファイルの区分。HyperLederFabricの設定ファイルではpeerやcliなどがそれに当たる

## 共通
* 「-f」・・・利用する設定ファイルを指定。指定がなければ同じディレクトリの「docker-compose.yml」を参照する
* 「-d」・・・デーモンとして起動(バックグラウンド実行)。基本的にはこれをつける

## 起動
```
docker-compose up
```
### サービス指定で起動
```
docker-compose up サービス名
```
## 停止
```
docker-compose stop
```
### サービス指定で停止
```
docker-compose stop サービス名
```
## 停止してコンテナとネットワークを削除
```
docker-compose down
```





