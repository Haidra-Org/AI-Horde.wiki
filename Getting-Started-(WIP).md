## Stable Diffusion

stable diffusion is a text-to-image AI created by stability AI, like Dall-E and Midjourney it can be used to generate images from text!  

it works by starting with an image filled with random noise and then denoises that to create an image.  

### Stable Diffusion 1.5  

this is probably the most used model of Stable Diffusion, most fine-tuned models use this as the base model.  

`TODO: expand this section`

some of the main parameters of Stable Diffusion are explained below:  
**Prompt**: this is the main prompt you use to tell the AI what to generate.  
**Negative Prompt**: what you *DON'T* want in the image.  
**Steps**: how many times you want to denoise the image.  
**CFG**: how much closer should the image be to the prompt, lower values give more creativity to Stable Diffusion and higher values make the image closer to the prompt but may lead to noisy images.  
**Seed**: A number that Stable Diffusion uses to generate the noise, if you want to make an small change without affecting the image too much you should use the same seed (note: some samplers such as those with _a (ancestral) at the end generate different images even with the same seed)  
  
`TODO: expand this section and write about karras, tiling etc. also write about img2img and controlnet`


## Stable Horde  

Stable Horde is a platform on which people can share their GPU and earn kudos in return (which give higher priority) more info in [faq](https://github.com/db0/AI-Horde/blob/main/FAQ.md), it is completely free!  

to get started, just pick a client from [client interfaces page](https://github.com/db0/AI-Horde/wiki/Available-client-interfaces), visit/download it and you can just start generating images.

### Registration

To get more priority, you need to [register](https://stablehorde.net/register) (it does *not* require an email) and get an API key (don't forget to login with the key in tue client you're using), this will also enable you to make images of higher resolution.

### Running your own Worker

You can also run your own worker and earn kudos! 
`TODO: explain how to run your own worker`
