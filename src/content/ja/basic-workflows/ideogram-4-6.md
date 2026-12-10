---
layout: page.njk
lang: ja
section: basic-workflows
slug: ideogram-4-6
navId: ideogram-4-6
title: "Ideogram 4.6"
created: 2026-12-10
summary: "Ideogram 4.6での画像生成と画像編集"
seoTitle: "ComfyUIでIdeogram 4.6を使う：重ねても崩れない画像編集"
seoDescription: "Ideogramが公開した画像編集モデルIdeogram 4.6の、ComfyUIでの使い方。編集していないところを元の画素に戻すSnapback、必要なモデル、text2image、画像編集、ボケ取りでの注意点、参照画像を使う編集のworkflowを解説します。"
permalink: "/{{ lang }}/{{ section }}/{{ slug }}/"
hero:
  image: "/media/basic-workflows/ideogram-4-6/ideogram_4_6_hero.png"
tags: []
---

## Ideogram 4.6とは？

[Ideogram 4.6](https://ideogram.ai/models/4.6-dev/) は、Ideogram が公開した画像編集モデルです。

画像生成もできますが、基本的には画像編集に特化させたモデルです。

後処理を入れることで、変化していない部分は全く劣化しないため、編集を何度も何度も何度もかけられるのが特徴です。

---

## 推奨設定値

- 解像度
  - 最大 16 MP
    - 1:1 なら 4096 × 4096 px です
  - 幅と高さは 32 の倍数にします

---

## モデルのダウンロード

> [!WARNING]
> Ideogram 4.6 のモデルは、認証しないとダウンロードできません。Hugging Face のアカウントでログインし、[Ideogram-4.6-dev-Comfy のページ](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) で利用条件に同意してください。

- diffusion_models
  - 🔒 [ideogram_4.6_int8_convrot.safetensors](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/blob/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) (9.59 GB)
- text_encoders
  - [qwen3vl_8b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Qwen3-VL/blob/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) (9.35 GB)
- vae
  - [flux2-vae.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/blob/main/split_files/vae/flux2-vae.safetensors) (336 MB)

```text
📂ComfyUI/
└── 📂models/
    ├── 📂diffusion_models/
    │   └── ideogram_4.6_int8_convrot.safetensors
    ├── 📂text_encoders/
    │   └── qwen3vl_8b_int8_convrot.safetensors
    └── 📂vae/
        └── flux2-vae.safetensors
```

---

## プロンプト

前モデルの [Ideogram 4.0](/ja/basic-workflows/ideogram-4/) は、JSON 形式の構造化プロンプトでないと、まともなクオリティの画像を作れませんでした。

Ideogram 4.6 ではかなり改善され、普通の自然文でも問題なく生成・編集ができます。JSON 形式はあまり気にしなくて大丈夫です。

ただし、参照画像を使った編集では、プロンプトを丁寧に書いてあげる必要があります。

### magic prompt は使わない

公式のテンプレートで最初から有効になっている **magic prompt** は、書いたプロンプトを推奨の JSON の形に書き直すプロンプトエンハンサーです。

ところが、書き直す途中で指示の中身を変えたり、真逆の意味にしたりすることがあります。素晴らしい性能のモデルなのに、プロンプトエンハンサーのせいでその真価に気づかないとなっては本末転倒…

プロンプトは別途、GPT や Claude など、十分な性能の AI に作ってもらってください。

> [!NOTE]
> AI 向けに、うまくいくためのメモをページの下にまとめています。このページをそのまま AI に渡して、プロンプトを作ってもらってください。

---

## text2image

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_text2image.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_text2image.json)

{% outputs %}
![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_text2image_output.png){media=image}
{% endoutputs %}

---

## 画像編集

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit.json)

- `Resize Image/Mask`
  - `stretch to multiple` で、各辺を 32 の倍数に合わせて **引き伸ばし** ます。
- `Ideogram 4.6 Snapback`
  - 生成した画像のうち、変わっていないところを元画像の画素に戻します。
  - `reference` には、リサイズする前の元画像をつないでください。出力も元の大きさに戻ります。

{% outputs %}
![input](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_input.png){media=image} ![output](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output1.png){media=image}
{% endoutputs %}

### 編集を重ねる

Ideogram 4.6 の特徴は、編集したところ以外は変化も劣化もしない、その保持力です。

編集したものをまた編集して、さらに編集して…

一度に大きく直すより、小さく繰り返して直していったほうが、確実にストレスなく編集できますし、なにより失敗が少なくなって良いですね。

{% outputs %}
![チョコバナナ](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output1.png){media=image} ![浴衣](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output2.png){media=image} ![夕方](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output3.png){media=image}
{% endoutputs %}

### Snapback の仕組みと弱点

編集したところ以外は変えない。それが **Snapback** ですが、仕組みはことのほか単純です。

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_snapback_diagram.png){media=image}

編集前と編集後の画像を重ねると、変化した部分だけが浮かび上がります。これをマスクにして、編集した部分だけを編集前の画像に合成するわけですね。

> [!NOTE]
> 新しい仕組みではなく、[flux-kontext-diff-merge](https://github.com/safzanpirani/flux-kontext-diff-merge) といった ComfyUI のカスタムノードが以前からありました。もちろん、モデルの性能が上がり、ここまで安定しているからこそ使える方法です。

🚨 しかし、この仕組みゆえのトラブルが起こることもあります。

{% outputs %}
![input](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback_input.png){media=image} ![Snapback あり](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_w_snapback_output.png){media=image} ![Snapback なし](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback_output.png){media=image}
{% endoutputs %}

これは、ぼけた画像をシャープにしてもらったものです。よく見れば髪の毛の一本一本まで見えるようになっていて、差は明らかですが、遠くから見ると違いは少し分かりにくいですよね。

このような編集に Snapback を使うと、変化が少ないと見なされて、編集がかき消されてしまうことがあります。

実際、Snapback あり（中央）は、顔はクリアになっていますが、髪の毛はぼけたままです。

編集したはずの画像が変わっていないときは、Snapback のせいかもしれません。バイパスしてみてください。

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback.json)

> [!NOTE]
> バイパスすると、元の大きさに戻す処理も一緒になくなり、32 の倍数に合わせたサイズのまま出力されます。\
> 元の大きさに戻したいときは、`Resize Image/Mask` の `match size` を使ってください。

---

## 参照画像を使う編集

1 枚目の画像の人物を、2 枚目の人物と入れ替える編集をしています。

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref.json)

「image 1 の人物を image 2 の人物に入れ替えて」と書くだけでは、**ほとんど変わりません。**

ただし、モデルの性能的にできないわけではありません。何と何を入れ替えてほしいのか、丁寧に説明してあげる必要があります。

```text
image 1 の少女を、image 2 の青年に入れ替える。ポーズは image 1 の少女のまま描き直す。

image 2 の青年は、短く逆立った黒髪、濃い灰色の目、日焼けした肌。白と水色のジャージに白い T シャツ、首に赤いストラップの銀の笛、水色のジャージのズボンと白いスニーカー。

ポーズは image 1 の少女と同じ。ネットのすぐ後ろで高く跳び、右腕は右上のボールへまっすぐ伸ばし、左手は顔の横で開く。膝を曲げて両足を後ろに蹴り上げ、集中した顔でボールを見上げる。

ボール、ネット、体育館、窓からの光、床の影、image 1 の画風はそのまま。
```

{% outputs %}
![image 1](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_input1.png){media=image} ![image 2](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_input2.png){media=image} ![output](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_output.png){media=image}
{% endoutputs %}

これは画像編集に特化したせいだと思いますが、いわゆる reference2image、「この参照画像の人物を使って新しい画像を作って」といった用途はとても苦手です。

その代わり、細かい編集は非常に上手です。うまく使いこなしていきましょう。

---

## AI 向けのメモ

このページを読んだ AI が、Ideogram 4.6 のプロンプトを書くときのためのメモです。私が試して分かったことをまとめています。

- 自然文でも JSON でもどちらでもいい
- 編集では、操作ではなく出来上がりの状態を書く
  - ボケ取りなら「シャープにして」ではなく、ピントを合わせて撮り直したように、目、まつ毛、髪、服の柄までくっきり、と書く
- 1 回の編集で変えるところは 1 つにして、出力を次の入力に回す
- 参照画像から持ち込むものは、髪、目、服などの見た目を言葉で書く。1 枚目のポーズも、手の位置まで書く
  - プロンプトに書いた誤りは、参照画像があってもそのまま描かれる
- 画面全体を少しだけ変える編集（ボケ取りなど）は、Snapback で元に戻される。その編集では Snapback を外す
- カメラアングルを変える、正距円筒図法のパノラマにする、といった空間を大きく描き直す編集はほぼ効かない
