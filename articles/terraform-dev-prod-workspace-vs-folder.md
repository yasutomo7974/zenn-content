---
title: "Terraformでdevとprodを分ける方法をやってみた(workspaceとフォルダ)"
emoji: "🗂️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["terraform", "aws", "初学者"]
published: true
---

おはようございます、YASUです。

今日は、Terraformで「dev用とprod用を分ける方法」を、実際に手を動かして試しました。AIにステップごとに教えてもらいながら進めています。

## 結論

同じ場所でdevとprodを作ろうとすると、片方が消されそうになります。だから、場所(state)を分けます。分け方は2つ試しました。workspaceと、フォルダ分けです。

## 実際にやったこと

### 1. 変数(tfvars)で名前を切り替える

SNSトピックを使いました。無料で、すぐ消せるからです。

```hcl
variable "env" {}

resource "aws_sns_topic" "test" {
  name = "vars-test-${var.env}"
}
```

dev用とprod用の設定ファイルを、別に作りました。

```
dev.tfvars  →  env = "dev"
prod.tfvars →  env = "prod"
```

実行するときは、`-var-file`でファイルを指定します。

```bash
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
```

### 2. 同じ場所でprodを作ろうとした

devを作ったあと、同じフォルダでprodのplanを実行しました。

```bash
terraform plan -var-file=prod.tfvars
```

結果はこうでした。

```
Plan: 1 to add, 0 to change, 1 to destroy.
```

「1個作る」だけでなく、「1個消す」も出ました。devが消されそうになっています。そのままapplyしていたら、devが消えていました。

### 3. workspaceで場所を分けた

```bash
terraform workspace new prod
terraform plan -var-file=prod.tfvars
```

今度は「1 to add, 0 to destroy」になりました。applyでprodを作り、そのあとdestroyでdevもprodも消しました。`workspace delete prod`で、prodの置き場所も消しています。

### 4. フォルダ分けでも試した

Macにフォルダを2つ作り、それぞれにmain.tfを置きました。

```
terraform-envs/
  ├─ dev/main.tf   (name = "folder-test-dev")
  └─ prod/main.tf  (name = "folder-test-prod")
```

prodのフォルダで`terraform init`と`apply`、次にdevのフォルダで`init`と`apply`をしました。結果は「1 added, 0 destroyed」で、prodがあってもdevは邪魔されませんでした。

フォルダの中を見ると、`terraform.tfstate`がフォルダごとに別々にできていました。これが、お互いに邪魔しなかった理由です。最後は、それぞれのフォルダで`terraform destroy`して片付けました。

## 学んで整理したこと(試していません)

- 実務では、workspaceよりフォルダ分けのほうが多いと聞きました。理由は、フォルダだと「今どっちにいるか」が画面で見えるからです。workspaceは、prodにいることを忘れてdestroyを打つ事故が起きやすいそうです。
- stateは自分のPCではなく、S3に置いてみんなで共有します。dev用とprod用で、置く場所(key)を分けます。
- applyは、自分のPCで打たず、GitHub Actionsなどで自動実行することが多いそうです。
- フォルダ分けは、コードのコピーが増えます。それを減らす仕組みが「モジュール」だそうです。

## まとめ

- 同じstateでdevとprodを作ると、片方が消されそうになる
- workspaceでも、フォルダ分けでも、stateを分ければ安全に作れる
- 実務はフォルダ分けが多い(と理解している)
- 実行前にplanで「destroy」が出ていないか見るのが大事

正直、今日は途中で分からなくなる場面もありました。でも、画面に出た結果を見て、少しずつつながりました。

それでは、また明日!
