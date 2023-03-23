`TODO: write about controlnet here, explain all the different kinds of controlnets available in SH.`

# ControlNet

ControlNet is a method of extracting edges and pose from an image and then using that to generate an image in Stable Diffusion, ControlNet is hardcoded to use DDIM sampler, so you don't need as many steps as other samplers; about 15 steps is enough to get good images.

there are 9 types of ControlNet in AI Horde.

since each of them are different and for different purposes, I'll use a different image for each of them to illustrate their use.

init strength is also supported for ControlNet.

## Canny

this one detects edges but may sometimes pick up unwanted noise.

below is an example:
|Original image|ControlNet|Generated image|
|:---------:|:--------:|:------:|
|![sven-d-a4S6KUuLeoM-unsplash](https://user-images.githubusercontent.com/119492615/226408236-bfe432b9-1f57-4f49-b9fc-84d5eb239a58.jpg)|![tmp8xhv3nxk](https://user-images.githubusercontent.com/119492615/226408281-f845aea8-515e-48ec-8693-03b6f98d4979.png)|![00085-504109236](https://user-images.githubusercontent.com/119492615/226408319-9730b071-2375-49df-b5c4-6b9ea919af6f.png)|

as you can see it changed the image but kept the original composition.

## HED

this one retains somewhat less details than canny, mainly useful for recoloring images.

|Original image|ControlNet|Generated image|
|:-----------:|:----------:|:-------:|
|![c-d-x-PDX_a_82obo-unsplash](https://user-images.githubusercontent.com/119492615/227123250-a462006b-8b3f-4a78-8fe4-02e71e721a7e.jpg)|![pink_headphones_on_black_background](https://user-images.githubusercontent.com/119492615/227123318-ebf6c549-f735-402c-9ddf-7f1d78e02f8a.png)|![pink_headphones_on_black_background(1)](https://user-images.githubusercontent.com/119492615/227123360-abc07ba9-bd75-4dad-b42f-b16712a2d870.png)|



## Depth

the depth model keeps less details, but it'll keep the composition and overall shape the same, it however doesn't keep much details of the background.

this is useful if you don't want to keep the small details of an object and just want the overall shape, example:

|Original image|ControlNet|Generated image|
|:------:|:------:|:-------:|
|![sandy-millar-LhUyLEte7Mg-unsplash](https://user-images.githubusercontent.com/119492615/226583030-c832d542-358b-4a88-8b29-fec4d5fef969.jpg)|![3902_a_matryoshka_doll__masterpiece__best_quality__highly_detailed__intricate_details__analog_photo_1](https://user-images.githubusercontent.com/119492615/226583467-99b25557-cef3-4be9-a0a9-5b4810eeaeec.png)|![3901_a_matryoshka_doll__masterpiece__best_quality__highly_detailed__intricate_details__analog_photo_0](https://user-images.githubusercontent.com/119492615/226583534-4585cf7d-3beb-44e1-b56f-0726d31f0f11.png)|


## Normal

## Openpose

can copy pose of an image, but it'll only copy the pose not the details nor the background.

## Seg

## Scribble

generates an image from a scribble, note however it doesn't recognize colours, so your image has to be black on white.

## Fake Scribbles

## Hough


