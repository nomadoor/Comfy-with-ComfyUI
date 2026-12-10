---
layout: page.njk
lang: zh
section: basic-workflows
slug: ideogram-4-6
navId: ideogram-4-6
title: "Ideogram 4.6"
created: 2026-12-10
summary: "用 Ideogram 4.6 生成和编辑图像"
seoTitle: "在 ComfyUI 中使用 Ideogram 4.6：反复编辑也不走样的图像编辑"
seoDescription: "Ideogram 发布的图像编辑模型 Ideogram 4.6 在 ComfyUI 中的用法。介绍把未编辑部分还原为原图像素的 Snapback、所需模型、text2image、图像编辑、去模糊时的注意事项，以及使用参考图的编辑工作流。"
permalink: "/{{ lang }}/{{ section }}/{{ slug }}/"
hero:
  image: "/media/basic-workflows/ideogram-4-6/ideogram_4_6_hero.png"
tags: []
---

## Ideogram 4.6 是什么？

[Ideogram 4.6](https://ideogram.ai/models/4.6-dev/) 是 Ideogram 发布的图像编辑模型。

它也能生成图像，但基本上是专门为图像编辑打造的模型。

借助后处理，没有变化的部分完全不会劣化，所以可以一遍又一遍地反复编辑，这是它最大的特点。

---

## 推荐设置

- 分辨率
  - 最大 16 MP
    - 1:1 时为 4096 × 4096 px
  - 宽和高设为 32 的倍数

---

## 下载模型

> [!WARNING]
> Ideogram 4.6 的模型需要认证才能下载。请用 Hugging Face 账号登录，并在 [Ideogram-4.6-dev-Comfy 页面](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) 同意使用条款。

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

## 提示词

上一代模型 [Ideogram 4.0](/zh/basic-workflows/ideogram-4/) 如果不用 JSON 格式的结构化提示词，就很难生成质量像样的图像。

Ideogram 4.6 在这方面改进了很多，用普通的自然语言也能顺利地生成和编辑。不必太在意 JSON 格式。

不过，使用参考图编辑时，需要把提示词写得细致一些。

### 不要使用 magic prompt

官方模板默认开启的 **magic prompt** 是一个提示词增强器，会把你写的提示词改写成推荐的 JSON 形式。

问题是，它在改写时有时会改掉指令的内容，甚至改成完全相反的意思。明明是性能出色的模型，却因为提示词增强器而发现不了它的真正实力，那就本末倒置了…

提示词请另外交给 GPT、Claude 等足够强的 AI 来写。

> [!NOTE]
> 我在页面底部给 AI 留了一些让效果更好的备忘。把这个页面原样交给 AI，让它来写提示词吧。

---

## text2image

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_text2image.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_text2image.json)

{% outputs %}
![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_text2image_output.png){media=image}
{% endoutputs %}

---

## 图像编辑

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit.json)

- `Resize Image/Mask`
  - 用 `stretch to multiple` 把各边 **拉伸** 到 32 的倍数。
- `Ideogram 4.6 Snapback`
  - 把生成图像中没有变化的部分还原为原图的像素。
  - `reference` 请连接缩放之前的原图。输出也会恢复到原来的尺寸。

{% outputs %}
![input](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_input.png){media=image} ![output](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output1.png){media=image}
{% endoutputs %}

### 反复编辑

Ideogram 4.6 的特点在于它的保持能力：编辑之外的部分既不会变化，也不会劣化。

编辑完再编辑，然后接着编辑…

与其一次大改，不如小步反复修改，能稳稳当当、毫无压力地编辑，最重要的是失败也更少，挺好的。

{% outputs %}
![巧克力香蕉](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output1.png){media=image} ![浴衣](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output2.png){media=image} ![傍晚](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output3.png){media=image}
{% endoutputs %}

### Snapback 的原理和弱点

编辑之外的部分保持不变，这就是 **Snapback**，而它的原理出乎意料地简单。

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_snapback_diagram.png){media=image}

把编辑前后的两张图像叠在一起，只有变化的部分会显现出来。把它作为遮罩，只把编辑过的部分合成到编辑前的图像上。

> [!NOTE]
> 这并不是新方法，以前就有 [flux-kontext-diff-merge](https://github.com/safzanpirani/flux-kontext-diff-merge) 这样的 ComfyUI 自定义节点。当然，正是因为模型的性能提升、变得如此稳定，这个方法才用得起来。

🚨 不过，正因为是这样的原理，有时也会出问题。

{% outputs %}
![input](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback_input.png){media=image} ![使用 Snapback](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_w_snapback_output.png){media=image} ![不使用 Snapback](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback_output.png){media=image}
{% endoutputs %}

这是让模型把一张模糊的图像变清晰的结果。仔细看能看清一根根头发，差别很明显；但从远处看，区别就不太容易看出来了吧。

这类编辑如果使用 Snapback，可能会被判断为变化太小，编辑被抹掉。

实际上，使用 Snapback 的结果（中间）脸部变清晰了，头发却还是模糊的。

如果编辑后的图像看起来没有变化，可能是 Snapback 的原因。试着把它旁路（bypass）掉吧。

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback.json)

> [!NOTE]
> 旁路之后，恢复原尺寸的处理也会一起消失，输出会保持在调整为 32 倍数的尺寸。\
> 想恢复原尺寸时，请使用 `Resize Image/Mask` 的 `match size`。

---

## 使用参考图的编辑

这里做的是把第 1 张图中的人物换成第 2 张图中的人物。

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref.json)

只写“把 image 1 的人物换成 image 2 的人物”，**几乎不会有变化。**

但这并不是模型做不到。需要细致地说明，想把什么换成什么。

```text
把 image 1 的少女换成 image 2 的青年，并按 image 1 少女的姿势重新画。

image 2 的青年：短而竖起的黑发、深灰色眼睛、晒黑的皮肤。白色与浅蓝色的运动外套，里面是白色 T 恤，脖子上挂着红色挂绳的银色哨子，浅蓝色运动裤和白色运动鞋。

姿势与 image 1 的少女相同：在球网正后方高高跃起，右臂笔直伸向右上方的球，左手在脸旁张开，屈膝、双脚向后踢起，神情专注地抬头看球。

球、球网、体育馆、窗外照进来的光、地板上的影子，以及 image 1 的画风都保持不变。
```

{% outputs %}
![image 1](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_input1.png){media=image} ![image 2](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_input2.png){media=image} ![output](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_output.png){media=image}
{% endoutputs %}

大概是因为专门针对图像编辑，所谓的 reference2image，也就是“用这张参考图里的人物生成一张新图像”这类用法，它非常不擅长。

不过，细节上的编辑它非常拿手。好好用起来吧。

---

## 给 AI 的备忘

这是给读到本页、要为 Ideogram 4.6 写提示词的 AI 准备的备忘，汇总了我实际试用后发现的事情。

- 自然语言和 JSON 都可以
- 编辑时，写出完成后的状态，而不是操作
  - 去模糊时不要写“让它变清晰”，而是写成像对好焦重新拍摄一样，眼睛、睫毛、头发、衣服的花纹都清清楚楚
- 每次编辑只改一处，并把输出接到下一次编辑的输入
- 从参考图带进来的东西，要用文字写出它的外观，比如头发、眼睛、衣服。第 1 张图的姿势也要写，细到手的位置
  - 提示词里写错的地方，即使有参考图，也会照着写的样子画出来
- 只让整个画面稍微变化的编辑（比如去模糊）会被 Snapback 还原。做这类编辑时，请关掉 Snapback
- 改变镜头角度、做成等距圆柱投影的全景图这类大幅重画空间的编辑，几乎不起作用
