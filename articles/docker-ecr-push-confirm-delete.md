---
title: "Dockerで作ったイメージを、AWSのECRにpushして、置かれたことを確認してから削除した"
emoji: "📦"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "docker", "ecr", "初学者"]
published: true
---

おはようございます、YASUです。

今日は、前回のDockerの続きです。自分で作ったDockerイメージを、AWSの「ECR」に送って、確認して、削除するところまでを、実際にやってみました。AIに1つずつ手順を教えてもらいながら、進めました。

前回は、Macの中だけで、イメージを作って、動かしました。でも、AWSで動かすには、イメージを、AWSから取れる場所に、置く必要があります。その置き場が、ECRです。

## 結論

ECRは、Dockerのイメージを、AWSに置いておく場所です。Macで作ったイメージを、タグ付けして、pushすると、ECRに置けました。

流れは、こうです。

```
リポジトリを作る → ECRにログインする → タグを付ける → push → 確認 → 削除
```

## 手順1: AWS CLIを確認する

```bash
aws --version
```

「aws-cli/2.34.30」と出ました。AWS CLIが入っていることを、確認しました。

## 手順2: ECRにリポジトリを作る

```bash
aws ecr create-repository --repository-name my-hello --region ap-northeast-1
```

- `aws ecr create-repository`: ECRに、リポジトリを作る
- `--repository-name my-hello`: 名前を `my-hello` にする
- `--region ap-northeast-1`: 東京リージョンに作る

リポジトリの情報が、表示されました。ここには、アカウントIDを含むURLが出ます。

## 手順3: DockerをECRにログインさせる

```bash
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin $(aws sts get-caller-identity --query Account --output text).dkr.ecr.ap-northeast-1.amazonaws.com
```

- `aws ecr get-login-password`: ECRに入るための、一時的なパスワードを作る
- `docker login ...`: そのパスワードで、DockerをECRにログインさせる
- `$(...)` の部分: 自分のアカウントIDを、自動で入れる

「Login Succeeded」と出ました。

## 手順4: タグを付ける

前回作った `my-hello` に、ECRの住所を含む名前を、もう1つ付けました。

```bash
docker tag my-hello:latest <アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com/my-hello:latest
```

中身は同じで、名前が増えるだけです。コマンドが成功しても、何も表示されません。

なお、`docker` のコマンドを使うときは、Docker Desktopが動いている必要があります。

## 手順5: ECRに送る(push)

```bash
docker push <アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com/my-hello:latest
```

途中に、「Pushed」という行が、並びました。最後に、`latest: digest: sha256:...` と出て、成功しました。

## 手順6: 置かれたことを確認する

まず、CLIで確認しました。

```bash
aws ecr list-images --repository-name my-hello --region ap-northeast-1
```

イメージが3つ出て、そのうち1つに、`"imageTag": "latest"` が付いていました。

そのあと、AWSコンソールでも確認しました。ECRの「プライベートリポジトリ」から `my-hello` を開くと、次の3行が、ありました。

- latest(Image Index): 約62MB
- タグなし(Image): 約62MB
- タグなし(Other): 0MB

3行ある理由は、調べた範囲では、Dockerが、イメージ本体のほかに、補足の情報も、一緒に送るためだと理解しています。

## 手順7: 後片付け

```bash
aws ecr delete-repository --repository-name my-hello --region ap-northeast-1 --force
```

`--force` は、イメージが入っていても、リポジトリごと、削除する、という指定です。そのあと、確認しました。

```bash
aws ecr describe-repositories --region ap-northeast-1
```

`"repositories": []` と、空で出て、削除できたことを確認しました。

## 学んで整理したこと(実際には試していません)

調べた範囲で、次のように理解しています。

- ECSなどで、AWS上でコンテナを動かすときは、イメージの置き場として、ECRを使うのが、一般的です。今回は、ECSで動かすところまでは、試していません
- 置き場は、ECR以外にも、Docker Hubなどが、あります。クラウドごとにも、似た役割のものがあります(AzureのAzure Container Registry、Google CloudのArtifact Registryなど)
- ECRは、保存しているイメージの量に応じて、料金がかかると理解しています。今回は、すぐ削除しました

次は、ECRに置いたイメージを、ECS(Fargate)で動かすところまで、試してみたいです。

## まとめ

- ECRは、Dockerのイメージを、AWSに置いておく場所
- 流れは、リポジトリ作成 → ログイン → タグ付け → push → 確認 → 削除
- pushするには、ECRの住所を含む名前を、タグとして付ける必要がある
- CLIと、コンソールの、両方で、置かれたことを確認できた
- `--force` を付けて削除し、リポジトリが空になったことも確認した

前回は、Macの中だけで動かしていたイメージが、AWSに置かれるのを見ると、「ここから、AWSで動かせる」という流れが、少し見えてきました。

それでは、また明日!
