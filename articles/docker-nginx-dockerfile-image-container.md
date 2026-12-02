---
title: "DockerでnginxとオリジナルのHTMLを動かして、「Dockerfile → イメージ → コンテナ」の流れを、自分の手で確かめた"
emoji: "🐳"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["docker", "初学者"]
published: true
---

おはようございます、YASUです。

今日は、Dockerを、実際に動かしてみました。AIに1つずつ手順を教えてもらいながら、進めました。

面接の練習や、これからの学習の計画の中で、Dockerが何度も出てきました。でも、使ったことがなかったので、まず自分の手で触ってみることにしました。

## 結論

Dockerで、nginx(Webサーバー)を動かして、さらに、自分で作ったHTMLを入れた「自分のイメージ」を作って、ブラウザに表示できました。

流れは、こうです。

```
Dockerfile → イメージ → コンテナ
            (build)    (run)
```

- Dockerfile: イメージの作り方を書いたファイル
- イメージ: できあがったテンプレート(読み取り専用のひな形)
- コンテナ: イメージから起動した、動いているもの

## 手順1: Docker Desktopを入れる

公式サイトから、Mac用のDocker Desktopをダウンロードして、入れました。利用規約の画面には、従業員250人以上、または年間売上が1,000万ドル以上の会社が、仕事で使う場合は、有料プランが必要、と書いてありました。サインインの画面は、「Skip」で飛ばせました。

入れたあと、新しいターミナルのタブで、バージョンを確認しました。

```bash
docker --version
```

「Docker version 29.10.1」と出ました。Docker Desktopの画面の左下には、「Engine running」と出ていました。Dockerが動いている、という意味です。

## 手順2: nginxを動かす

まず、すでに公開されているnginxのイメージを、そのまま動かしました。

```bash
docker run -d -p 8080:80 --name my-nginx nginx
```

- `docker run`: コンテナを動かす
- `-d`: 裏側で動かす(ターミナルを占領しない)
- `-p 8080:80`: 自分のMacの8080番を、コンテナの80番につなぐ
- `--name my-nginx`: コンテナの名前
- `nginx`: 使うイメージ

初回は、nginxのイメージを、ダウンロードしてくれました。そのあと、ブラウザで `http://localhost:8080` を開くと、「Welcome to nginx!」と表示されました。

## 手順3: HTMLとDockerfileを作る

次に、自分のイメージを作ります。新しいフォルダを作って、中でHTMLファイルを作りました。

```bash
echo '<h1>Hello from my Docker!</h1>' > index.html
```

そして、Dockerfileを、2行で作りました。

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

- `FROM nginx`: nginxのイメージを、もとにする
- `COPY ...`: 自分のindex.htmlを、nginxの表示用の場所に、上書きでコピーする

## 手順4: イメージを作る(build)

```bash
docker build -t my-hello .
```

- `docker build`: Dockerfileから、イメージを作る
- `-t my-hello`: イメージの名前
- 最後の `.`: 今いるフォルダの、Dockerfileを使う

「naming to docker.io/library/my-hello:latest」と出て、イメージができました。

## 手順5: 自分のイメージを動かす(run)

8080番は、nginxが使っているので、今度は8081番にしました。

```bash
docker run -d -p 8081:80 --name my-hello-container my-hello
```

ブラウザで `http://localhost:8081` を開くと、「Hello from my Docker!」と表示されました。自分で作ったイメージが、コンテナとして動きました。

## 手順6: 後片付け

```bash
docker stop my-nginx my-hello-container
docker rm my-nginx my-hello-container
docker ps -a
```

- `docker stop`: コンテナを止める
- `docker rm`: 止めたコンテナを消す
- `docker ps -a`: コンテナの一覧を見る(止まっているものも含む)

一覧が空になりました。

## 手順7: 中身を変えて、作り直す

翌日、復習として、中身を変えて作り直してみました。まず、HTMLを書き換えました。

```bash
echo '<h1>Hello again, version 2!</h1>' > index.html
```

そのあと、`docker build` で、イメージを作り直しました。ログに、「CACHED」と出ている行がありました。nginxの部分は、前に作ったものを使い回した、という意味で、0.1秒で終わりました。

そして、古いコンテナを止めて、消してから、もう一度 `docker run` しました。

## わかったこと

2つ、わかったことがありました。

- コンテナを消しても、イメージは残る。`docker images` で見ると、前の日に作った `my-hello` と、ダウンロードした `nginx` が、残っていました。そのおかげで、翌日は、ビルドなしで、すぐ動かせました
- ブラウザが、古い表示を覚えていることがある。作り直したあと、ブラウザは、古い表示のままでした。でも、`curl http://localhost:8081` でターミナルから確認すると、新しい中身が返ってきました。ブラウザで「command + shift + R」を押すと、新しい表示になりました

## 学んで整理したこと(実際には試していません)

調べた範囲で、次のように理解しています。

- nginxのように、公開されているイメージは、Docker Hubにあります。会社が作ったイメージは、ECRなどの、社内の置き場に置くことが多いようです
- 1つのイメージから、コンテナは、いくつでも起動できます
- 自分のファイルを、コンテナに渡す方法は、今回のCOPYのほかに、フォルダをつなぐ方法(-v)もあります
- Dockerfileは、独自の書き方です。複数のコンテナをまとめて動かすDocker Composeや、Kubernetesの設定は、YAMLで書きます
- Dockerのメリットは、「どこで動かしても、同じように動く」ことだと理解しています。環境の違い(ソフトのバージョンなど)による不具合を、防ぎやすくなります

ECRにイメージを置いて、ECS(Fargate)で動かす流れは、まだ試していません。次に、試してみたいです。

## まとめ

- Docker Desktopを入れて、nginxのコンテナを動かし、ブラウザで表示できた
- Dockerfileから、自分のイメージを作って、コンテナとして動かした(`docker build` と `docker run`)
- 流れは、Dockerfile → イメージ → コンテナ
- コンテナを消しても、イメージは残る
- 作り直したあと、ブラウザが古い表示を覚えていることがある。`curl` で確認できる

最初は、言葉の区別(イメージとコンテナ)で、少し混乱しました。でも、自分で build と run を打って、動くのを見ると、流れがつかめてきました。

それでは、また明日!
