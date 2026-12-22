---
title: "自分で作ったDockerイメージを、ECRに置いてECS(Fargate)で動かしてみた"
emoji: "🚢"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "docker", "ecr", "ecs", "fargate"]
published: true
---

おはようございます、YASUです。

これまで、DockerイメージをECRにpushするところと、公開イメージをECS(Fargate)で動かすところを、別々にやってきました。今回は、その2つをつなげて、自分で作ったイメージをECRに置き、Fargateで動かしました。AIにステップごとに教えてもらいながら進めています。

## 結論

Dockerfileで作ったイメージをECRにpushし、タスク定義でそのイメージを指定すると、Fargateで動かせました。ブラウザに、自分で書いたHTMLが表示されました。

```
Dockerfile → イメージ作成 → ECRにpush → ECSのタスク定義 → Fargateで実行 → ブラウザで表示
```

## 実際にやったこと

### 1. イメージの材料

以前作った、2つのファイルを使いました。

```dockerfile
# Dockerfile:
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

```html
<!-- index.html: -->
<h1>Hello again, version 2!</h1>
```

### 2. ECRにリポジトリを作る

```bash
aws ecr create-repository --repository-name my-nginx
```

### 3. ECRにログインする

```bash
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin $(aws sts get-caller-identity --query Account --output text).dkr.ecr.ap-northeast-1.amazonaws.com
```

「Login Succeeded」と表示されました。アカウントIDは、コマンドの中で自動で入るので、自分で書いていません。

### 4. イメージを作ってpushする

```bash
docker build --platform linux/amd64 -t (ECRのURI)/my-nginx:v2 .
docker push (ECRのURI)/my-nginx:v2
```

タスク定義でOSを「Linux/X86_64」にするので、`--platform linux/amd64`をつけて、同じ形式で作りました。

### 5. ロググループを先に作る

タスク定義で、CloudWatch Logsにログを送る設定にします。前回、ロググループがなくてタスクが起動しなかったので、先に作りました。

```bash
aws logs create-log-group --log-group-name /ecs/my-nginx-task
```

### 6. クラスターとタスク定義を作る

ECSのコンソールで、クラスター`ecs-test`(Fargateのみ)を作りました。タスク定義は、次のとおりです。

- ファミリー: my-nginx-task
- 起動タイプ: AWS Fargate / Linux/X86_64
- CPU: 0.25 vCPU / メモリ: 0.5 GB
- コンテナ名: my-nginx
- イメージ: 「ECRイメージを閲覧」から、`my-nginx` の `v2`(タグ)を選択
- コンテナポート: 80
- ログ: awslogs-group = `/ecs/my-nginx-task`

イメージを選ぶ画面では、「イメージダイジェスト」と「イメージタグ」を選べます。今回は、名前で指定できる「イメージタグ」にして、`v2`を選びました。

### 7. タスクを実行して、ブラウザで確認する

「新しいタスクの実行」で、起動タイプをFargateにし、セキュリティグループは、HTTPの80番を、自分のIPだけに許可しました。パブリックIPは、オンにしました。

タスクが「実行中」になったあと、タスクのパブリックIPをブラウザで開くと、「Hello again, version 2!」が表示されました。

### 8. 片付ける

- タスクを停止
- クラスターを削除
- セキュリティグループを削除
- ロググループを削除: `aws logs delete-log-group --log-group-name /ecs/my-nginx-task`
- ECRのリポジトリを削除: `aws ecr delete-repository --repository-name my-nginx --force`

タスク定義は残っていますが、料金はかかりません。

## 学んで整理したこと(試していません)

- `FROM nginx`と書くと、LinuxとNginxが最初から入ったイメージを土台にできます。自分でOSやNginxを入れる必要はありません。コンテナの中のOSは、基本的にLinuxです。
- Nginxは、ブラウザからのリクエストを受けて、ページを返す「Webサーバー(ソフト)」です。ほかに、Apacheなどもあります。
- MacのApple Silicon(Mチップ)で、何も指定せずにイメージを作ると、Intel/AMD(X86_64)向けとは別の形式になるそうです。Fargateで、タスク定義をX86_64にする場合は、`--platform linux/amd64`で作ります。(ARM64のタスク定義にする方法もあるそうです)
- サーバー側のOSは、基本的にLinuxが多いそうです。

## まとめ

- 自分のイメージは、ECRに置いて、タスク定義で指定すれば、Fargateで動かせる
- タスク定義のOS(Linux/X86_64)と、イメージの形式(`--platform`)を、そろえる
- ログを送る設定なら、ロググループを先に作っておく
- 動かしたあとは、すぐ片付ける

Dockerfile、ECR、ECSが、1本につながりました。コマンドを打つだけでなく、「Nginxは何をしているのか」「OSは何のためにあるのか」まで考えると、理解が深まりました。次は、この構成をTerraformで作ってみたいです。

それでは、また明日!
