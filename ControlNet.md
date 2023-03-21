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

## Depth

the depth model keeps less details, but it'll keep the composition and overall shape the same, it however doesn't keep much details of the background.

## Normal

## Openpose

can copy pose of an image, but it'll only copy the pose not the details nor the background.

## Seg

## Scribble

generates an image from a scribble, note however it doesn't recognize colours, so your image has to be black on white.

## Fake Scribbles

## Hough


