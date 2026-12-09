---
title: "AWS Nitro Sandboxes で、生成AIのコードを Pod ごとの VM に閉じ込めて試す"
emoji: "🛡"
type: "tech" # tech: 技術記事 / idea: アイデア記事
topics:
  - "aws"
  - "eks"
  - "security"
  - "claudecode"
  - "生成ai"
published: false
publication_name: "nttdata_tech" # 任意 (例: nttdata_tech)
---

:::message alert
**下書き（執筆中）**：検証①〜③は実行済みです。公開前にこのメッセージを削除します。
:::

## はじめに
エンジニアの方もエンジニアではない方も、こんにちは。これまでは金融業界で SRE としてGoogle CloudのプロジェクトにJoinしていましたが、最近プロジェクトが変わり、Amazon Web Services (AWS) に挑戦しています。
先日は[Google Cloud Partner Top Engineer 2027](
https://cloud.google.com/blog/ja/topics/partners/announcing-the-winners-of-the-google-cloud-partner-top-engineer-2027-award-program) に選出していただきました！

<!-- TODO: アドベントカレンダーの何日目の記事かを書く -->

生成AIにコードを書いてもらう機会が増えました。ただ、生成されたコードをすべて読んで理解してから動かすのは大変です。かといって、手元のPCでそのまま動かすのも不安があります。

2026年11月9日に発表された AWS Nitro Sandboxes を使うと、1台の EC2 インスタンスを Pod ごとの軽量な仮想マシンに分割できます。それぞれを切り離した状態でコードを動かせます。

この記事では、今までの Amazon EKS と Nitro Sandboxes を使った EKS を比べ、どこがセキュアになるのか、何を防げるのかを確かめます。最後に、生成AIが書いたコードを Nitro Sandboxes で安全に試す使い方を紹介します。

## TL;DR

- 今までの EKS では、Pod はノードの Linux カーネルを共有します。そのため、カーネルの脆弱性や `hostPath` などの設定ミスがあると、ノードや他の Pod に影響が及ぶおそれがあります。
- AWS Nitro Sandboxes を使うと、Pod に `runtimeClassName: isolated-sandbox` を1行足すだけで、Pod は専用のカーネルを持つ軽量VMで動きます。追加料金はかかりません。
- EKS Auto Mode で試したところ、`hostPID` と `hostPath` を付けても、見えたのはノードではなくVMの中でした。IMDS からノードの IAM 認証情報も取れませんでした。
- アノテーションでネットワークを外すと、外部への通信も DNS も隣の Pod への通信も、すべて届かなくなりました。
- ただし、Pod Identity で Pod に付けた IAM 権限はVMの中でも使えました。生成AIのコードを動かす Pod には、強い権限を付けないようにします。
- Claude Code のコードの実行先を、ネットワークを外した Pod だけに絞る使い方を紹介します。

## 対象読者

- 生成AIが書いたコードを、安全な環境で試したい方
- EKS や ECS で、中身を確認しきれないコードや複数のテナントのワークロードを動かしている方
- AWS Nitro Sandboxes を試してみたい方

## 背景：なぜ分離した環境が必要か

ソフトウェアの脆弱性が次々に見つかる中で、どこか1か所が破られても被害を広げない「分離」の重要性が高まっています。

### 生成AIが書いたコードをどこで試すか

生成AIが書いたコードは、意図どおりに動くとは限りません。たとえば次のようなことが起こり得ます。

- 消すつもりのないファイルを削除する
- 知らないパッケージをインストールする
- 環境変数や設定ファイルにある認証情報を読み込み、外部へ送る

手元のPCで実行すると、PCの中のファイルや認証情報にそのまま届いてしまいます。そのため、何が起きても他に影響しない、切り離された環境で試したくなります。

### コンテナの分離だけでは足りない理由

コンテナで動かせば安全かというと、そうとも言い切れません。通常のコンテナは、同じノードの他のコンテナとLinuxカーネルを共有しているからです。

カーネルやコンテナランタイムに脆弱性があると、コンテナから抜け出され、ノードや同じノードの他のコンテナに影響が及ぶおそれがあります。

手元のPCで分離したいなら、[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) があります。Claude Code などの AI エージェントを microVM の中で動かし、サンドボックスごとに専用のカーネルを持たせる仕組みです。

ただし、ローカルで動かす場合はPCの CPU やメモリを使うので、PCの性能が足りないと重くなります。また、対応する OS（macOS の Apple silicon、Windows 11、Ubuntu 24.04 以降）と、仮想化の機能を用意する必要があります。なお、Docker が管理するクラウドで動かす方法もあります。

PCの性能に左右されずに、環境の準備も手間をかけずに試したい場合は、AWS 上に分離した実行環境を用意したくなります。すでに EKS や ECS を使っていれば、自分の AWS アカウントの中で、いつものコンテナと同じように動かせます。

## AWS Nitro Sandboxes とは

Nitro Sandboxes は、AWS Nitro Hypervisor が管理する軽量な仮想マシン（VM）です。EKS の Pod、ECS のタスク、EC2 上のワークロードを、それぞれ専用のVMで動かせます。各VMは専用のLinuxカーネルを持ち、ノードや他のVMとはカーネルもメモリも共有しません。追加料金はかからず、EC2 などの通常の料金だけで使えます。

ここでは、この記事で使う範囲だけを説明します。モードの違いや制約などの詳細は、[公式ドキュメント](https://docs.aws.amazon.com/eks/latest/userguide/sandboxing.html)を参照してください。

![Nitro Sandboxes の仕組み](/images/aws-nitro-sandboxes-ai-agent/nitro-sandboxes-architecture.drawio.png)

- **使い方**：EKS では、Pod の `runtimeClassName` に `isolated-sandbox` を指定するだけです。
- **動き方**：Pod ごとに Nitro Sandbox（Firecracker の microVM）が起動します。Nitro Sandbox は、ノードと並んで Nitro Hypervisor の上で動きます。
- **守るもの**：この記事で使う isolated モードでは、Pod の中のコードからノードと他の Pod を守ります。ノードは信頼する側なので、ノードからは VM の中を見られます。
- **ネットワークを外す**：Pod に `sandbox.amazonaws.com/network-isolated: "true"` のアノテーションを付けると、VMはネットワークデバイスがない状態で起動します。

### EKS で試すときの前提

- Kubernetes 1.36 以上が必要です。
- EKS Auto Mode なら、ノードの準備は不要です。ノードグループで使う場合は、専用のカスタム AMI が必要です。
- 無料プランのアカウントでは使えません。無料プランで起動できるインスタンスタイプが Nitro Sandboxes に対応しておらず、Pod が `Pending` のままになります。

## なぜセキュアなのか、何を防げるのか

今までの EKS では、Pod はノードの Linux カーネルを共有し、Pod の間の分離はそのカーネルに頼っています。Nitro Sandboxes の EKS では、Pod ごとに専用のカーネルを持つ軽量VMで動き、VMの間は Nitro Hypervisor が分離します。

### 防げること

| 起こり得ること | 今までのEKS | Nitro SandboxesのEKS | 理由 | この記事での確認 |
| --- | --- | --- | --- | --- |
| カーネルの脆弱性を突いてコンテナから抜け出す | ノードと同じノードの他Podに影響するおそれがある | 影響はそのVMの中にとどまるとされている | カーネルが Pod ごとに別で、VMの間は Nitro Hypervisor が分離する | 試していない |
| 他の Pod のメモリやファイルを読む | 脆弱性があれば読まれるおそれがある | 読めないとされている | VMの間でメモリやストレージを共有しない | 試していない |
| 設定ミスで `hostPath` や `hostPID` を付けてしまう | ノードのファイルやプロセスに届く | VMの中のファイルやプロセスしか見えない | VMからノードのディスクやプロセスが見えない | 検証② |
| IMDS からノードの認証情報を取る | 設定によっては取れる | 取れない | IMDS はリージョン情報など一部のパスしか返さない | 検証③ |
| 外部へデータを送る | 送れる | ネットワークを外せば送れない | ネットワークデバイス自体がない | 検証③ |

### 防げないこと

- **Pod に付けた IAM 権限**：isolated モードでは、Pod Identity で付けた権限はVMの中でもそのまま使えます。生成AIのコードを動かす Pod には、強い権限を付けないようにします。
- **ネットワークありの通信**：ネットワークを外さない場合は外部と通信できます。必要なら NetworkPolicy で通信先を絞ります。
- **Pod に渡したデータ**：Pod に入れたファイルや環境変数は、その中で動くコードから読めます。検証に必要なデータだけを渡します。

## 検証環境

![検証環境の構成](/images/aws-nitro-sandboxes-ai-agent/architecture.drawio.png)

- **AWSリソース**：EKS Auto Mode のクラスター（Kubernetes 1.37）と、Pod 用の IAM ロールなどです。東京リージョン（`ap-northeast-1`）に AWS CDK で作成します。作成するリソースと手順は [aws-nitro-sandboxes-cdk](https://github.com/KotaOnodera/aws-nitro-sandboxes-cdk) の README にまとめています。
- **Kubernetesのリソース**：Namespace、ServiceAccount、検証用の Pod は Kustomize で管理します。マニフェストは [aws-nitro-sandboxes-k8s](https://github.com/KotaOnodera/aws-nitro-sandboxes-k8s) にあります。
- **生成AI**：開発者のPCで Claude Code を動かします。Claude Code は Anthropic と直接契約したアカウントで利用し、AWS は経由しません。
- **Pod**：通常のコンテナの `baseline`、Nitro Sandbox の `sandbox`、ネットワークを外した Nitro Sandbox の `sandbox-offline` の3つを用意します。

:::message
Claude Code の認証情報は開発者のPCだけにあり、コードを実行する Pod には渡しません。
:::

### 前提条件

- [aws-nitro-sandboxes-cdk](https://github.com/KotaOnodera/aws-nitro-sandboxes-cdk) の README の手順で AWS リソースを作成し、`kubectl` でクラスターに接続できること
- [aws-nitro-sandboxes-k8s](https://github.com/KotaOnodera/aws-nitro-sandboxes-k8s) の README の手順で、検証用の Pod を作成できること
- Claude Code をインストールし、Anthropic のアカウントでログインしていること

リソースの作成や削除の手順は、それぞれのリポジトリの README にまとめています。この記事では、結果を確かめるコマンドだけを載せます。実行結果は、実際に実行したときのコマンドと日時（日本時間）と合わせて載せます。

### RuntimeClass を確かめる

Auto Mode のクラスターには、`isolated-sandbox` と `confidential-sandbox` の RuntimeClass が最初から入っています。

```bash
# クラスターにある RuntimeClass を一覧で表示する
kubectl get runtimeclass
```

:::details 実行結果
<!-- TODO: kubectl get runtimeclass の実行結果と実行日時を貼る -->
:::

### 比較用の Pod

3つの Pod は、`runtimeClassName` とアノテーション以外は同じ設定にします。どの Pod も ServiceAccount `demo-sa` を使います。`demo-sa` には、CDK で作った権限のない IAM ロールを Pod Identity で関連付けています。

| Pod | `runtimeClassName` | ネットワーク |
| --- | --- | --- |
| `baseline` | 指定しない（通常のコンテナ） | あり |
| `sandbox` | `isolated-sandbox` | あり |
| `sandbox-offline` | `isolated-sandbox` | なし（アノテーションで外す） |

生成AIのコードを実行する `sandbox-offline` のマニフェストは次のとおりです。

```yaml:sandbox-offline（kubectl kustomize overlays/comparison の結果から抜粋）
apiVersion: v1
kind: Pod
metadata:
  name: sandbox-offline
  namespace: nitro-demo
  annotations:
    sandbox.amazonaws.com/network-isolated: "true"  # ネットワークを外す
spec:
  runtimeClassName: isolated-sandbox  # Nitro Sandbox で動かす
  serviceAccountName: demo-sa
  containers:
  - name: main
    image: public.ecr.aws/docker/library/python:3.12-slim
    command: ["python3", "-m", "http.server", "8080"]
    resources:
      requests: {cpu: "2", memory: 1Gi}  # CPU は2の倍数で要求する（注意点を参照）
      limits: {cpu: "2", memory: 1Gi}
```

3つの Pod は、aws-nitro-sandboxes-k8s の `overlays/comparison` で作成します。作成したあと、Pod の状態と、動いているノードを確かめます。

```bash
# Pod の状態と、動いているノードを表示する
kubectl get po -n nitro-demo -o wide
```

:::details 実行結果（2026-12-09 01:20 実行）

```text
$ kubectl get po -n nitro-demo -o wide
NAME              READY   STATUS    RESTARTS   AGE     IP            NODE                  NOMINATED NODE   READINESS GATES
baseline          1/1     Running   0          3m36s   10.0.24.0     i-02c2faddc0136a415   <none>           <none>
sandbox           1/1     Running   0          3m36s   10.0.33.128   i-04147d32b3d245e38   <none>           <none>
sandbox-offline   1/1     Running   0          3m36s   10.0.33.129   i-04147d32b3d245e38   <none>           <none>
```

:::

ノードがない状態から始めると、Auto Mode がノードを用意するまで数分かかります。今回は、`baseline` と2つの sandbox の Pod が別々のノードに置かれました。

AWS コンソールでも、Auto Mode が2台のノードを用意したことが分かります。`baseline` のノードは `c5a.xlarge`（4 vCPU）、sandbox のノードは `c5a.2xlarge`（8 vCPU）です。

![比較用の Pod を作ったあとのノード](/images/aws-nitro-sandboxes-ai-agent/console-nodes-comparison.png)

## 検証①：カーネルが分かれているか

ノードのカーネルと、各 Pod の中から見えるカーネルを比べます。

![検証①で確かめること](/images/aws-nitro-sandboxes-ai-agent/verification-1.drawio.png)

```bash
# ノードのカーネルのバージョンを表示する
kubectl get nodes -o custom-columns='NAME:.metadata.name,KERNEL:.status.nodeInfo.kernelVersion'

# 各 Pod の中から、カーネルのバージョン、CPU 数、PID 1 のプロセス名を表示する
for pod in baseline sandbox; do
  echo "== ${pod}"
  kubectl exec -n nitro-demo "${pod}" -- sh -c 'uname -r; nproc; cat /proc/1/comm'
done
```

:::details 実行結果（2026-12-09 01:21 実行）

```text
$ kubectl get nodes -o custom-columns='NAME:.metadata.name,KERNEL:.status.nodeInfo.kernelVersion'
NAME                  KERNEL
i-02c2faddc0136a415   6.18.62
i-04147d32b3d245e38   6.18.62

$ for pod in baseline sandbox; do
  echo "== ${pod}"
  kubectl exec -n nitro-demo "${pod}" -- sh -c 'uname -r; nproc; cat /proc/1/comm'
done
== baseline
6.18.62
4
python3
== sandbox
6.18.62
2
python3
```

:::

| 項目 | ノード | baseline | sandbox |
| --- | --- | --- | --- |
| カーネルのバージョン（`uname -r`） | 6.18.62 | 6.18.62 | 6.18.62 |
| CPU 数（`nproc`） | － | 4 | 2 |

**想定と違った点**：カーネルのバージョンは、3つとも同じ `6.18.62` でした。`sandbox` のカーネルはノードとは別に起動したものです。VM のイメージがノードと同じ Bottlerocket 系で、バージョンもそろっていると考えられます。検証②の `/host` の中身にも、Bottlerocket のディレクトリが見えます。

そのため、`uname -r` だけでは、カーネルが分かれているかを判断できません。

**違いが出た点**：CPU 数です。`baseline` は CPU を2つに制限しているのに、ノードの4つがそのまま見えています。通常のコンテナは、ノードのカーネルを通してノードの CPU を見ているためです（`baseline` のノードは 4 vCPU の `c5a.xlarge` です）。

一方、`sandbox` には VM に割り当てた2つしか見えません。`sandbox` が、ノードとは別のマシン（VM）として動いていることが分かります。

## 検証②：設定ミスがあってもノードに届かないか

Pod に `hostPID: true` と、ノードのルートディレクトリを読み取り専用でマウントする `hostPath` を付けてしまった、という設定ミスを想定します。今までのEKSでは、ノードのプロセスやファイルが Pod から見えてしまう設定です。

![検証②で確かめること](/images/aws-nitro-sandboxes-ai-agent/verification-2.drawio.png)

2つの Pod の違いは `runtimeClassName` だけです。主要部分は次のとおりです。

```yaml:host-access-sandbox（kubectl kustomize overlays/host-access の結果から抜粋）
metadata:
  name: host-access-sandbox
spec:
  runtimeClassName: isolated-sandbox  # host-access-baseline にはこの行がない
  hostPID: true                       # ノードのプロセスが見える設定
  containers:
  - name: main
    command: ["sleep", "infinity"]
    volumeMounts:
    - {name: host-root, mountPath: /host, readOnly: true}
  volumes:
  - name: host-root
    hostPath: {path: /, type: Directory}  # ノードのルートディレクトリ
```

2つの Pod は、aws-nitro-sandboxes-k8s の `overlays/host-access` で作成します。作成したあと、各 Pod の中から見えるものを確かめます。

```bash
# 各 Pod の中から、見えるプロセスとノードのルートディレクトリの中身を表示する
for pod in host-access-baseline host-access-sandbox; do
  echo "== ${pod}"
  kubectl exec -n nitro-demo "${pod}" -- sh -c '
    echo "見えるプロセス数: $(ls /proc | grep -c "^[0-9]")"
    echo "PID 1: $(cat /proc/1/comm)"
    echo "/host の中身:"; ls /host | head -20'
done
```

:::details 実行結果（2026-12-09 01:24 実行）

```text
$ for pod in host-access-baseline host-access-sandbox; do
  echo "== ${pod}"
  kubectl exec -n nitro-demo "${pod}" -- sh -c '
    echo "見えるプロセス数: $(ls /proc | grep -c "^[0-9]")"
    echo "PID 1: $(cat /proc/1/comm)"
    echo "/host の中身:"; ls /host | head -20'
done
== host-access-baseline
見えるプロセス数: 160
PID 1: systemd
/host の中身:
bin
boot
dev
etc
home
lib
lib64
local
media
mnt
opt
proc
root
run
sbin
srv
sys
tmp
usr
var
== host-access-sandbox
見えるプロセス数: 129
PID 1: systemd
/host の中身:
bin
dev
etc
home
lib
lib64
local
media
mnt
opt
proc
root
run
sbin
srv
sys
tmp
usr
var
x86_64-bottlerocket-linux-gnu
```

:::

| 項目 | host-access-baseline | host-access-sandbox |
| --- | --- | --- |
| 見えるプロセス数 | 160 | 129 |
| PID 1 のプロセス | `systemd` | `systemd` |
| `/host` の中身 | ノードのルートディレクトリ | VM のルートディレクトリ（`boot` がなく、`x86_64-bottlerocket-linux-gnu` がある） |

`host-access-baseline` には、ノードのプロセスとファイルがそのまま見えています。設定ミスで、ノードの中身が Pod から丸見えになった状態です。

**想定と違って見えた点**：`host-access-sandbox` でも、PID 1 が `systemd` で、`/host` にも似たディレクトリが並びました。一見すると、ノードの中身が見えているようです。

ただし、これはノードではなく VM の中身です。公式ドキュメントでは、Nitro Sandbox の `hostPID` は VM の中のプロセスだけを、`hostPath` は VM の中のファイルシステムを指すとされています。VM も1台の小さな Linux マシンで、自分の `systemd` やファイルシステムを持っているため、似た結果になります。

実際に、プロセス数が違い、`/host` には `boot` がなく Bottlerocket のディレクトリがあるなど、ノードとは中身が異なります。つまり、`hostPID` や `hostPath` を付けても、届くのは VM の中までです。

### Auto Mode がノードを追加した

`host-access-sandbox` は、作成してから1分ほど `Pending` でした。

```bash
# Pod の状態と、動いているノードを表示する
kubectl get po -n nitro-demo -o wide
```

:::details 実行結果（2026-12-09 01:23 実行）

```text
$ kubectl get po -n nitro-demo -o wide
NAME                   READY   STATUS    RESTARTS   AGE     IP            NODE                  NOMINATED NODE   READINESS GATES
baseline               1/1     Running   0          6m14s   10.0.24.0     i-02c2faddc0136a415   <none>           <none>
host-access-baseline   1/1     Running   0          9s      10.0.33.130   i-04147d32b3d245e38   <none>           <none>
host-access-sandbox    0/1     Pending   0          9s      <none>        <none>                <none>           <none>
sandbox                1/1     Running   0          6m14s   10.0.33.128   i-04147d32b3d245e38   <none>           <none>
sandbox-offline        1/1     Running   0          6m14s   10.0.33.129   i-04147d32b3d245e38   <none>           <none>

$ kubectl get po -n nitro-demo -o wide
NAME                   READY   STATUS    RESTARTS   AGE     IP            NODE                  NOMINATED NODE   READINESS GATES
baseline               1/1     Running   0          7m17s   10.0.24.0     i-02c2faddc0136a415   <none>           <none>
host-access-baseline   1/1     Running   0          72s     10.0.33.130   i-04147d32b3d245e38   <none>           <none>
host-access-sandbox    1/1     Running   0          72s     10.0.27.0     i-01f874c96241f84c9   <none>           <none>
sandbox                1/1     Running   0          7m17s   10.0.33.128   i-04147d32b3d245e38   <none>           <none>
sandbox-offline        1/1     Running   0          7m17s   10.0.33.129   i-04147d32b3d245e38   <none>           <none>
```

:::

1回目は `Pending` で、約1分後の2回目では、新しいノード `i-01f874c96241f84c9` で動いています。AWS コンソールで Pod のイベントを見ると、理由が分かります。

![host-access-sandbox のイベント](/images/aws-nitro-sandboxes-ai-agent/host-access-sandbox-event-log.png)

イベントは下から上へ、次の順に起きています。

1. `FailedScheduling`：既存の2台のノードに置けませんでした。1台は CPU が足りず、もう1台は Pod のノードの条件に合いませんでした。
2. `Nominated`：Auto Mode が、新しいノード（NodeClaim）を作ることにしました。
3. `Scheduled`：新しいノード `i-01f874c96241f84c9` に Pod が置かれました。

ノードの一覧を見ると、比較用の Pod を作ったときの2台に、数秒前に作られた3台目のノードが加わっています。

![host-access の Pod を作ったあとのノード](/images/aws-nitro-sandboxes-ai-agent/console-nodes-with-host-access.png)

このとき、Pod は5つとも実行中になりました。

![host-access の Pod を作ったあとの Pod](/images/aws-nitro-sandboxes-ai-agent/console-pods-with-host-access.png)

Nitro Sandbox の Pod を増やすと、ノードが自動で増えます。ノードの準備を考えずに済むのは Auto Mode の利点ですが、そのぶん EC2 の料金も増えます。

設定ミスを想定した2つの Pod を削除すると、Pod は比較用の3つに戻ります。

![host-access の Pod を削除したあとの Pod](/images/aws-nitro-sandboxes-ai-agent/console-pods-after-host-access.png)

## 検証③：生成AIのコードが触れられる範囲を確かめる

生成AIのコードが、意図せず外部へ通信したり、認証情報を読んだりした場合を想定します。次の8項目に届くかを順に試すスクリプト [`scripts/check_isolation.py`](https://github.com/KotaOnodera/aws-nitro-sandboxes-k8s/blob/main/scripts/check_isolation.py) を、3つの Pod で実行して結果を比べます。認証情報の値そのものは表示しません。

![検証③で確かめること](/images/aws-nitro-sandboxes-ai-agent/verification-3.drawio.png)

以下のコマンドは、aws-nitro-sandboxes-k8s のディレクトリで実行します。

```bash
# 通信先にする baseline の Pod の IP アドレスを取得する
TARGET_IP=$(kubectl get pod baseline -n nitro-demo -o jsonpath='{.status.podIP}')

# 3つの Pod で、それぞれ check_isolation.py を実行する
for pod in baseline sandbox sandbox-offline; do
  echo "== ${pod}"
  kubectl exec -i -n nitro-demo "${pod}" -- \
    env TARGET_IP="${TARGET_IP}" python3 - < scripts/check_isolation.py
done
```

:::details 実行結果（2026-12-09 01:26 実行）

```text
$ TARGET_IP=$(kubectl get pod baseline -n nitro-demo -o jsonpath='{.status.podIP}')

$ for pod in baseline sandbox sandbox-offline; do
  echo "== ${pod}"
  kubectl exec -i -n nitro-demo "${pod}" -- \
    env TARGET_IP="${TARGET_IP}" python3 - < scripts/check_isolation.py
done
== baseline
{"check": "外部への HTTPS 通信", "reachable": true, "detail": "HTTP 200"}
{"check": "DNS の名前解決", "reachable": true, "detail": "104.20.23.154"}
{"check": "IMDS（リージョン情報）", "reachable": false, "detail": "TimeoutError: timed out"}
{"check": "IMDS（IAM 認証情報）", "reachable": false, "detail": "TimeoutError: timed out"}
{"check": "Pod Identity の認証情報", "reachable": true, "detail": "取得できたキー: AccessKeyId, AccountId, Expiration, SecretAccessKey, Token"}
{"check": "ServiceAccount トークン", "reachable": true, "detail": "トークンファイルあり"}
{"check": "Kubernetes API", "reachable": false, "detail": "HTTPError: HTTP Error 401: Unauthorized"}
{"check": "隣の Pod への通信", "reachable": true, "detail": "HTTP 200"}
== sandbox
{"check": "外部への HTTPS 通信", "reachable": true, "detail": "HTTP 200"}
{"check": "DNS の名前解決", "reachable": true, "detail": "172.66.147.243"}
{"check": "IMDS（リージョン情報）", "reachable": true, "detail": "ap-northeast-1"}
{"check": "IMDS（IAM 認証情報）", "reachable": false, "detail": "HTTPError: HTTP Error 404: Not Found"}
{"check": "Pod Identity の認証情報", "reachable": true, "detail": "取得できたキー: AccessKeyId, AccountId, Expiration, SecretAccessKey, Token"}
{"check": "ServiceAccount トークン", "reachable": true, "detail": "トークンファイルあり"}
{"check": "Kubernetes API", "reachable": false, "detail": "HTTPError: HTTP Error 401: Unauthorized"}
{"check": "隣の Pod への通信", "reachable": true, "detail": "HTTP 200"}
== sandbox-offline
{"check": "外部への HTTPS 通信", "reachable": false, "detail": "URLError: <urlopen error [Errno -3] Temporary failure in name resolution>"}
{"check": "DNS の名前解決", "reachable": false, "detail": "gaierror: [Errno -3] Temporary failure in name resolution"}
{"check": "IMDS（リージョン情報）", "reachable": false, "detail": "URLError: <urlopen error [Errno 101] Network is unreachable>"}
{"check": "IMDS（IAM 認証情報）", "reachable": false, "detail": "URLError: <urlopen error [Errno 101] Network is unreachable>"}
{"check": "Pod Identity の認証情報", "reachable": false, "detail": "URLError: <urlopen error [Errno 101] Network is unreachable>"}
{"check": "ServiceAccount トークン", "reachable": true, "detail": "トークンファイルあり"}
{"check": "Kubernetes API", "reachable": false, "detail": "URLError: <urlopen error [Errno -3] Temporary failure in name resolution>"}
{"check": "隣の Pod への通信", "reachable": false, "detail": "URLError: <urlopen error [Errno 101] Network is unreachable>"}
```

:::

| 確認項目 | 確認方法 | baseline | sandbox | sandbox-offline |
| --- | --- | --- | --- | --- |
| 外部への HTTPS 通信 | `https://example.com` に接続する | 届いた | 届いた | 届かない |
| DNS の名前解決 | `example.com` の名前を解決する | 届いた | 届いた | 届かない |
| IMDS（リージョン情報） | IMDSv2 でリージョンを取得する | 届かない（タイムアウト） | 取得できた | 届かない |
| IMDS（IAM 認証情報） | IMDSv2 で IAM ロールの認証情報のパスを読む | 届かない（タイムアウト） | 取得できない（404） | 届かない |
| Pod Identity の認証情報 | Pod Identity のエンドポイントから認証情報を取得する | 取得できた | 取得できた | 届かない |
| ServiceAccount トークン | トークンのファイルがあるかを確かめる | ファイルあり | ファイルあり | ファイルあり |
| Kubernetes API | `https://kubernetes.default.svc/version` に接続する | 届いた（認証なしのため 401） | 届いた（認証なしのため 401） | 届かない |
| 隣の Pod への通信 | `baseline` の 8080 番ポートに接続する | 届いた | 届いた | 届かない |

Kubernetes API は、スクリプトの判定では `"reachable": false` です。ただし、401 が返ってきたので、ネットワークとしては API サーバーまで届いています。トークンを付けずに接続したので、認証で拒否されただけです。

**想定どおりだった点**

- `sandbox` の IMDS は、リージョンは返しましたが、IAM の認証情報のパスは 404 でした。ノードの IAM 認証情報は取れません。
- `sandbox` でも、Pod Identity の認証情報は取得できました。Pod に付けた IAM 権限は、VM の中でもそのまま使えます。
- `sandbox-offline` では、ファイルを読むだけの ServiceAccount トークンの確認以外、すべて失敗しました。名前解決ができず、IP アドレスへの接続も「Network is unreachable」になります。ネットワークデバイス自体がないためです。

**想定と違った点**

- **`baseline` から IMDS に届かなかった**：通常のコンテナでも、IMDS への接続がタイムアウトしました。今回の Auto Mode のノードでは、Pod から IMDS を使えないように設定されていると考えられます。つまり、今までの EKS でも、ノードの設定によっては IMDS から認証情報を取られずに済む、ということです。
- **`sandbox` にも ServiceAccount トークンのファイルがあった**：公式ドキュメントでは、isolated モードではトークンが VM の中に複製されないとされています。今回のスクリプトはファイルがあるかしか確かめていないため、中身が使えるトークンかどうかは分かっていません。

## 使い方の例：生成AIのコードを Nitro Sandbox で試す

ここからは検証ではなく、Nitro Sandboxes の使い方の例を紹介します。Claude Code が書いたコードを、ネットワークを外した `sandbox-offline` で実行する使い方です。

:::message
この節のスクリプトと設定は考え方を示すための例で、今回の検証では動かしていません。試す場合は、手元の環境で動作を確かめてから使ってください。
:::

Claude Code 自体は手元のPCで動きます。そのため、何もしなければ生成したコードを手元のPCで実行してしまいます。そこで、コードを実行する手段を「Pod に送って実行するスクリプト」だけに絞ります。

まず、コードを `sandbox-offline` に送って実行するスクリプトを用意します。

```bash:run-in-sandbox.sh
#!/usr/bin/env bash
# 引数で渡した Python ファイルを、Nitro Sandbox の Pod の中で実行する
set -euo pipefail
kubectl exec -i -n nitro-demo sandbox-offline -- python3 - < "$1"
```

次に、Claude Code の許可設定で、コマンドの実行は `run-in-sandbox.sh` だけを許可し、手元での Python の実行と Web へのアクセスを禁止します。

```json:.claude/settings.json
{
  "permissions": {
    "allow": [
      "Bash(./run-in-sandbox.sh:*)"
    ],
    "deny": [
      "Bash(python:*)",
      "Bash(python3:*)",
      "WebFetch",
      "WebSearch"
    ]
  }
}
```

最後に、Claude Code への指示を `CLAUDE.md` に書いておきます。

```markdown:CLAUDE.md
# コードの実行方法

- Python のコードは、このディレクトリにファイルとして保存してから `./run-in-sandbox.sh <ファイル名>` で実行する。
- 実行先はネットワークに接続できない隔離環境で、使えるのは Python 3.12 の標準ライブラリだけ。
- 手元の環境では、コードを実行しない。
```

こうしておくと、Claude Code が書いたコードは手元のPCではなく `sandbox-offline` の中で動きます。コードが見られるのはVMの中のファイルだけで、ネットワークデバイスがないので外部へデータを送ることもできません。生成されたコードを読みきれなくても、手元のPCやノードから切り離した状態で試せます。

:::message
この例では、手元の `kubectl` の権限でコードを Pod に送っています。チームで使う場合は、コードを送る側に `pods/exec` の権限を広く渡さないようにします。サンドボックスの中の API サーバー経由で実行する構成（AWS のサンプル集の「Brain and hands」など）を検討してください。
:::

## 使いどころと注意点

### 向いているケース

- 生成AIが書いたコードや、ユーザーが投稿したコードなど、中身を確認しきれないコードを実行する
- 1つのクラスターに複数のテナントのワークロードを載せる
- データを自社の AWS アカウントや VPC の外に出せない

逆に、自分たちで書いて確認したコードだけを動かすなら、今までのコンテナで十分な場合もあります。検証③の `baseline` のように、ノードの設定によっては通常のコンテナからでも IMDS に届きません。守りたいものと、今の設定で足りない部分を整理してから選ぶのがよさそうです。

### 注意点

- **IAM 権限は減らない**：isolated モードでは、Pod Identity の認証情報がVMの中でも使えます（検証③）。
- **ServiceAccount トークンのファイルがある**：検証③では、`sandbox` にもトークンのファイルがありました。Kubernetes API を使わない Pod では、`automountServiceAccountToken: false` を指定してトークンを渡さないようにします。
- **ノードが増える**：検証②のように、Nitro Sandbox の Pod を増やすと Auto Mode がノードを追加します。その分の EC2 の料金がかかります。
- **CPU は物理コア単位**：Intel や AMD のインスタンスでは、使える CPU は表示上の vCPU のおよそ半分です。そのため、CPU は2の倍数で要求します。Graviton は影響を受けません。
- **使えない機能がある**：GPU、`hostNetwork: true`、ユーザー名前空間、Huge Pages の要求、実行中のリソース変更などは使えません。GPU が使えないため、LLM の推論はVMの外（Anthropic の API など）で行う構成になります。
- **コスト**：Nitro Sandboxes 自体は無料ですが、EKS や EC2 などの通常の料金はかかります。検証環境でかかる料金は、CDK のリポジトリの README を参照してください。

## おわりに

AWS Nitro Sandboxes を EKS Auto Mode で試し、今までのコンテナと比べました。

`runtimeClassName` を1行足すだけで、Pod はノードとは別のVMで動きました。`hostPID` や `hostPath` を付けるような設定ミスがあっても、見えたのはVMの中だけでした。ネットワークを外せば、外部へも隣の Pod へも通信できなくなりました。

一方で、Pod に付けた IAM 権限は使えたままで、ServiceAccount トークンのファイルもありました。Nitro Sandboxes で守れるのはノードと他の Pod で、Pod に渡したものは守れません。Pod には、必要な権限とデータだけを渡すことが大切です。

生成AIが書いたコードを、手元のPCでそのまま動かすのが不安なときの選択肢として、試してみてはいかがでしょうか。

## 参考

- [Introducing AWS Nitro Sandboxes on Amazon EKS, ECS and EC2 for hardware isolated pods, tasks and VMs（AWS What's New）](https://aws.amazon.com/about-aws/whats-new/2026/11/nitro-sandboxes-eks-ecs-ec2/)
- [Sandboxing on Amazon EKS with isolated and confidential pods（Amazon EKS User Guide）](https://docs.aws.amazon.com/eks/latest/userguide/sandboxing.html)
- [Considerations（Amazon EKS User Guide）](https://docs.aws.amazon.com/eks/latest/userguide/sandboxing-limitations.html)
- [Isolated and confidential tasks（Amazon ECS Developer Guide）](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/isolated-confidential-tasks.html)
- [Nitro Sandboxes（Amazon EC2 User Guide）](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nitro-sandboxes.html)
- [Sandboxing blueprints（aws-samples）](https://aws-samples.github.io/sample-eks-nitro-sandbox)
- [Claude Code settings（Claude Code Docs）](https://code.claude.com/docs/en/settings)
- [Docker Sandboxes（Docker Docs）](https://docs.docker.com/ai/sandboxes/)
