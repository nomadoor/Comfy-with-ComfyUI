---
layout: page.njk
lang: en
section: basic-workflows
slug: ideogram-4-6
navId: ideogram-4-6
title: "Ideogram 4.6"
created: 2026-12-10
summary: "Image generation and image editing with Ideogram 4.6"
seoTitle: "Ideogram 4.6 in ComfyUI: Repeated Edits Without Degradation"
seoDescription: "Ideogram 4.6 image editing in ComfyUI: how Snapback restores unedited areas, the models, text2image, editing, a deblur caveat, and reference-image edits."
permalink: "/{{ lang }}/{{ section }}/{{ slug }}/"
hero:
  image: "/media/basic-workflows/ideogram-4-6/ideogram_4_6_hero.png"
tags: []
---

## What is Ideogram 4.6?

[Ideogram 4.6](https://ideogram.ai/models/4.6-dev/) is an image editing model released by Ideogram.

It can generate images too, but it is built mainly for image editing.

Thanks to a post-process, the parts that don't change don't degrade at all, so you can edit the same image again, and again, and again.

---

## Recommended Settings

- Resolution
  - Up to 16 MP
    - 4096 × 4096 px at 1:1
  - Make the width and height multiples of 32

---

## Model Download

> [!WARNING]
> You can't download the Ideogram 4.6 model without authenticating. Log in with your Hugging Face account and accept the terms on the [Ideogram-4.6-dev-Comfy page](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy).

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

## Prompts

The previous model, [Ideogram 4.0](/en/basic-workflows/ideogram-4/), couldn't produce images of decent quality unless you gave it a structured prompt in JSON.

Ideogram 4.6 is much better here: plain natural language works fine for both generation and editing. You don't need to worry much about JSON.

When you edit with a reference image, though, you do need to write the prompt carefully.

### Don't use magic prompt

**magic prompt**, which is on by default in the official templates, is a prompt enhancer that rewrites your prompt into the recommended JSON form.

The catch is that while rewriting, it sometimes changes what you asked for, or even flips it into the opposite. It's a great model, and missing what it can really do because of a prompt enhancer would defeat the whole point…

Have a capable AI such as GPT or Claude write your prompts instead.

> [!NOTE]
> I've left some notes for AI at the bottom of this page on what works well. Hand this page to an AI as it is and have it write the prompt.

---

## text2image

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_text2image.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_text2image.json)

{% outputs %}
![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_text2image_output.png){media=image}
{% endoutputs %}

---

## Image Editing

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit.json)

- `Resize Image/Mask`
  - `stretch to multiple` **stretches** each side to a multiple of 32.
- `Ideogram 4.6 Snapback`
  - Puts the parts of the generated image that didn't change back to the original image's pixels.
  - Connect the original image, before resizing, to `reference`. The output also goes back to the original size.

{% outputs %}
![input](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_input.png){media=image} ![output](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output1.png){media=image}
{% endoutputs %}

### Editing Again and Again

What sets Ideogram 4.6 apart is how well it holds on to everything outside the edit: nothing else changes, and nothing else degrades.

Edit the result, edit that, and edit it again…

Fixing things in small, repeated steps instead of one big change lets you edit reliably and stress-free, and above all you fail less often, which is great.

{% outputs %}
![Chocolate bananas](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output1.png){media=image} ![Yukata](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output2.png){media=image} ![Dusk](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_output3.png){media=image}
{% endoutputs %}

### How Snapback Works, and Where It Falls Short

Changing nothing outside the edit: that's what **Snapback** does, and it works in a surprisingly simple way.

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_snapback_diagram.png){media=image}

Overlay the images before and after the edit, and only the parts that changed stand out. Snapback uses that as a mask and composites just the edited parts onto the image before the edit.

> [!NOTE]
> The idea isn't new. ComfyUI custom nodes such as [flux-kontext-diff-merge](https://github.com/safzanpirani/flux-kontext-diff-merge) have done this for a while. Of course, it only works this well because the model has become good and stable enough.

🚨 But this very mechanism can also cause trouble.

{% outputs %}
![input](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback_input.png){media=image} ![With Snapback](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_w_snapback_output.png){media=image} ![Without Snapback](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback_output.png){media=image}
{% endoutputs %}

Here I asked the model to sharpen a blurry image. Look closely and you can now see individual strands of hair, so the difference is clear, but from a distance it's a little hard to tell, isn't it?

For an edit like this, Snapback may decide that too little has changed and wipe the edit out.

In fact, with Snapback (center), the face is clear but the hair is still blurry.

If your edited image looks unchanged, Snapback may be the reason. Try bypassing it.

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_wo_snapback.json)

> [!NOTE]
> When you bypass it, the step that restores the original size goes away too, and the output stays at the size rounded to multiples of 32.\
> To get the original size back, use `match size` in `Resize Image/Mask`.

---

## Editing with a Reference Image

This edit swaps the person in the first image for the person in the second.

![](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref.png){media=image}

[](/workflows/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref.json)

If you only write "replace the person in image 1 with the person in image 2", **almost nothing changes.**

That doesn't mean the model can't do it. You just need to explain carefully what should be swapped for what.

```text
Replace the girl in image 1 with the young man from image 2, redrawn in the girl's pose from image 1.

The young man from image 2 has short, spiky black hair, dark grey eyes and tanned skin. He wears a white and light-blue track jacket over a white T-shirt, a silver whistle on a red lanyard, light-blue track pants and white sneakers.

Same pose as the girl in image 1: leaping high just behind the net, right arm reaching straight up toward the ball at the upper right, left hand open beside his face, knees bent with both feet kicked up behind him, looking up at the ball with a focused expression.

Keep the ball, the net, the gym, the light through the windows, the shadows on the floor and the art style of image 1.
```

{% outputs %}
![image 1](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_input1.png){media=image} ![image 2](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_input2.png){media=image} ![output](/media/basic-workflows/ideogram-4-6/ideogram_4_6_image_edit_ref_output.png){media=image}
{% endoutputs %}

Probably because it's specialized for editing, it's very bad at so-called reference2image, uses like "make a new image with the person in this reference image."

On the other hand, it's excellent at fine-grained edits. Let's learn to use it well.

---

## Notes for AI

These notes are for an AI that reads this page and writes prompts for Ideogram 4.6. They sum up what I found by trying it.

- Natural language or JSON, either is fine
- For edits, describe the finished state, not the operation
  - For deblurring, don't write "make it sharp"; write that it looks reshot with the focus set, with the eyes, eyelashes, hair and the pattern on the clothes all crisp
- Change one thing per edit, and feed the output into the next edit
- For anything brought in from a reference image, describe its look in words: hair, eyes, clothes, and so on. Describe the pose from the first image too, down to where the hands are
  - Mistakes in the prompt get drawn as written, even with a reference image
- Edits that change the whole frame only slightly (such as deblurring) get put back by Snapback. Turn Snapback off for those edits
- Edits that redraw the space in a big way, like changing the camera angle or turning the image into an equirectangular panorama, barely work
