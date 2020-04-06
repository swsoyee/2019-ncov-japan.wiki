## 概要
RStudioなど利用せずに、Kubernetesベースの無料コンテナホスティングサービスOktetoで試験環境を構築する方法を紹介します。

## 手順
### 1. Oktetoにアカウント登録＆ログイン
Githubアカウントを利用しOktetoにログインしてください。

https://cloud.okteto.com/#/login

![](https://i.ibb.co/tJYFgtV/RscEtpY.png)

ログイン後、公式ドキュメントの手順のStep１～２に沿って、Kubectl及びOkteto CLIをダウンロードし、ローカルからOktetoへデプロイする環境を構築する。

https://okteto.com/docs/getting-started

Kubectl のインストール方法は下記も参考にしてください。

https://kubernetes.io/ja/docs/tasks/tools/install-kubectl/

### 2. デプロイ
デプロイ用のYAMLファイルは予め用意してありますので、Kubectlで直接Oktetoへデプロイすれば良い。

```
curl https://gist.githubusercontent.com/Bob-FU/0f10fbe1493e230c37a99409c65728f9/raw/db373cae5a7b6b476bb75bf809065778e6676e85/covid-19.yaml -o covid-19.yaml
# Windowsユーザーならブラウザでダウンロードしてください。
kubectl apply -f ./covid-19.yaml
```

下記のような3行の文字が出たら、デプロイ指示の送信が完了です。

```
configmap/shiny-server-conf created
deployment.apps/shiny-covid created
service/shiny-service-covid-19 created
```

### 3. Ingress Hostアドレスを確認
再びOktetoの画面に注目、Application一覧に先程デプロイしたshiny-covidが表示されるはずです。

![](https://i.ibb.co/W07P7hm/image.png)

Deployment Overviewの部分にEndpointという項目がありまして、横にあるURLをクリックしたら、「新型コロナウイルス感染速報」の画面が表示されます。

※もしEndpointが表示されていないならば、アプリのデプロイ処理がまだ終わっていない可能性があるので、1分弱待ってて貰えば表示されると思います。

## おまけ
上記手順２でダウンロードしたYAMLファイルの51行目に、アプリソースコードのリポジトリアドレスが記載されています。

自分でForkしたモノをデプロイしたいなら、そこのアドレスを変更すれば可能です。