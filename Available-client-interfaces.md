
![1000085207](https://github.com/user-attachments/assets/ae5daaf2-305e-4e01-b498-302b6f3caa6f)

## Preface 

This page outlines the available client interfaces for using stablehorde, and consists of Image Generation (with Stable Diffusion), and Text Generation

**Note:** Be careful to only input your access token into clients that you trust!


## Image Generation (Stable Diffusion)

### Local Executable

#### PC (Windows, Linux, Mac)

* [Lucid Creations](https://dbzer0.itch.io/lucid-creations/)
* [CLI](https://github.com/db0/AI-Horde-CLI)
* [AEIONic Diffusion Deluxe](https://aeionic.com/)
* [HordeQT](https://github.com/Unit1208/HordeQT)

#### Mobile (Android)

* [Ai Painter](https://play.google.com/store/apps/details?id=wkygame.ai.all.in.one)
* [OpenStableDiffusion](https://play.google.com/store/apps/details?id=com.openstablediffusion)
* [AI Wallpaper Changer](https://play.google.com/store/apps/details?id=cz.chrastecky.aiwallpaperchanger)

You may also wish to consider the following options:
* (Not installable) [Stable UI](https://efreak.github.io/stable-ui)
* (Not installable) [AAAI UI](https://artificial-art.eu/)
* (PWA) [ArtBot v1](https://tinybots.net/artbot/)
* (PWA) [ArtBot v2](https://artbot.site/)
* (PWA) [horde-ng](https://horde-ng.org)


<details>
<summary>Compare</summary>

Device Accessibility and Setup

| Feature                  | Stable UI  | ArtBot  | AAAI UI  | ~~Stable Horde Flutter~~  | AI Painter | Skaya |
|--------------------------|:----------:|:--------:|:--------:|:---------------------:|:----------:|:-----:|
| Local Executable         |     ❌     |    ❌    |    ❌    |           ❌        |      ✔️    |    ✔️|   
| Available in browser     |     ✔️     |    ✔️    |    ✔️    |           ❌        |      ❌    |    ❌|     
| Free                     |     ✔️     |    ✔️    |    ✔️    |           ✔️        |      ✔️    |    ✔️|      
| Ads (Non-Intrusive)      |     ❌     |    ❌    |    ❌    |           ❌        |      ✔️    |    ✔️|      
| Ads (Intrusive)          |     ❌     |    ❌    |    ❌    |           ❌        |      ❌    |    ❌|        
| Open Sourced             |     ✔️     |    ✔️    |    ✔️    |           ✔️        |      ❌    |    ❌|        


Main features                                                                                          
                                                                                                         
| Feature                  | Stable UI  | ArtBot  | AAAI UI  | ~~Stable Horde Flutter~~  | AI Painter | Skaya |
|--------------------------|:----------:|:--------:|:--------:|:---------------------:|:----------:|:-----:|
| Txt2Img                  |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ✔️|
| Img2Img                  |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ⚠|
| ControlNet               |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ⚠|
| LoRa                     |     ❌     |    ✔️    |    ✔️    |          ❌         |      ❌    |    ✔️|
| Inpainting               |     ✔️     |    ✔️    |    ✔️    |          ❌         |      ✔️    |    ✔️|
| Outpainting              |     ❌     |    ✔️    |    ❌    |          ❌         |      ✔️    |    ✔️|
| Model Selection          |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ⚠|
| Sampler Selection        |     ✔️     |    ✔️    |    ✔️    |          ❌         |      ✔️    |    ✔️|
| Seed Specification       |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ⚠|
| NSFW                     |     ✔️     |    ✔️    |    ✔️    |          ✔️🔹       |      ❓    |    ✔️|
| Size Customization       |     ✔️     |    ✔️    |    ✔️    |          ❌         |      ✔️    |    ✔️|
| Post-Processor Selection |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ✔️|
| Storing Images to disk   |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ✔️|
| Ratings                  |     ✔️     |    ✔️    |    ✔️    |          ❌         |      ❌    |    ❌|
| Image Interrogation (Img2Txt)| ✔️     |    ✔️    |    ❌    |          ❌         |      ❌    |    ❌|
| Sharing links            |     ✔️     |    ✔️    |    ✔️    |          ❌         |      ❌    |    ❌|
| Storing metadata to disk |     ❓      |    ❓    | ✔️        |          ❓         |      ❌    |    ❌|
| Filetype                 |     ❓      |    ❓    |    ❓     |          ❓          |      ❓     |    ❓|
| Multi-Post-Processors    |     ✔️     |    ✔️    |    ✔️    |          ❓          |      ❓    |    ❓|
| Sorting Images           |     ❓      |    ❓    |    ❓     |          ❓          |      ❓    |    ❓|
| Image History            |     ✔️     |    ✔️    |    ✔️    |          ✔️         |      ✔️    |    ✔️|

🔹Can't be disabled

⚠ Account Required 

</details>


#### Mobile (Ios)

* [Ai Painter](https://apps.apple.com/hk/app/%E6%A9%9F%E7%95%AB%E5%B8%AB-%E5%B0%88%E6%A5%AD%E7%9A%84ai%E7%B9%AA%E7%95%ABapp/id1644645946)
* [aislingeach](https://github.com/amiantos/aislingeach)

<details>
<summary>Compare</summary>

Device Accessibility and Setup

| Feature                  | Stable UI  | ArtBot  | AAAI UI  | Ai Painter | ~~Stable Horde Flutter~~ | aislingeach |
|--------------------------|:----------:|:--------:|:--------:|:----------:|:--------------------:|:-----------:|       
| Free                     |     ✔️     |    ✔️    |    ✔️   |    ❓     |            ❓         |      ❓     |  
| Available in browser     |     ✔️     |    ✔️    |    ✔️   |    ❌    |            ❌        |      ❌     |             
| Ads (Non-Intrusive)      |     ❌     |    ✔️    |    ❌   |    ❓     |            ❓         |      ❓     |           
| Ads (Intrusive)          |     ❌     |    ❌    |    ❌   |    ❓     |            ❓         |      ❓     | 
| Open Sourced             |     ✔️     |    ✔️    |    ✔️   |    ❓     |            ❓         |      ❓     | 


Main features                                                                                          
                                                                                                         
| Feature                  | Stable UI  | ArtBot  | AAAI UI  | Ai Painter | ~~Stable Horde Flutter~~ | aislingeach |
|--------------------------|:----------:|:--------:|:--------:|:----------:|:--------------------:|:-----------:|  
| Txt2Img                  |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     |       
| Img2Img                  |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     | 
| ControlNet               |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     | 
| LoRa                     |     ❌     |    ❌    |    ✔️   |    ❌     |            ❓         |      ❓     | 
| Inpainting               |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ❓         |      ❓     | 
| Outpainting              |     ❌     |    ✔️    |    ❌   |    ✔️     |            ❓         |      ❓     | 
| Model Selection          |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     | 
| Sampler Selection        |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ❓         |      ❓     | 
| Seed Specification       |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     | 
| NSFW                     |     ✔️     |    ✔️    |    ✔️   |    ❓      |            ✔️        |      ❓     | 
| Size Customization       |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ❓         |      ❓     | 
| Post-Processor Selection |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     | 
| Storing Images to disk   |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     | 
| Ratings                  |     ✔️     |    ✔️    |    ✔️   |    ❌     |            ❓         |      ❓     | 
| Image Interrogation (Img2Txt)| ✔️     |    ✔️    |    ❌   |    ❌     |            ❓         |      ❓     | 
| Sharing links            |     ✔️     |    ✔️    |    ✔️   |    ❌     |            ❓         |      ❓     | 
| Storing metadata to disk |     ❓      |    ❓    |    ✔️   |    ❌     |            ❓         |      ❓     | 
| Filetype                 |     ❓      |    ❓    |    ❓    |    ❓     |            ❓         |      ❓     | 
| Multi-Post-Processors    |     ✔️     |    ✔️    |    ✔️   |    ❓     |            ❓         |      ❓     |     
| Sorting Images           |     ❓      |    ❓    |    ❓    |    ❓     |            ❓         |      ❓     |   
| Image History            |     ✔️     |    ✔️    |    ✔️   |    ✔️     |            ✔️        |      ❓     |      


</details>

### Web Browser

* [Stable UI](https://efreak.github.io/stable-ui)
* [ArtBot v1](https://tinybots.net/artbot/)
* [ArtBot v2](https://artbot.site/)
* [AAAI UI](https://artificial-art.eu/)
* [BreadImagine](https://imagine.breadtm.xyz/)
* [horde-ng](https://horde-ng.org)
* [AI Scribbles](https://www.aiscribbles.com/generate/)
* [Just Another AI App](https://justaaa.fyrean.com/)

<details>
<summary>Compare</summary>

Device Accessibility and Setup

| Feature                  | Stable UI  | ArtBot (v1 & v2) | AAAI UI  | BreadImagine | horde-ng | AI Scribbles |
|--------------------------|:----------:|:--------:|:--------:|:------------:|:--------:|:--------:|      
| Free                     |     ✔️     |    ✔️    |    ✔️   |     ✔️     |    ✔️   |    ✔️   |
| Ads (Non-Intrusive)      |     ❌     |    ❌    |    ❌   |     ❌     |    ❌   |    ✔️   |    
| Ads (Intrusive)          |     ❌     |    ❌    |    ❌   |     ❌     |    ❌   |    ❌   |
| Open Sourced             |     ✔️     |    ✔️    |    ✔️   |     ❓     |    ✔️    |    ❓   |


Main features                                                                                          
                                                                                                         
| Feature                  | Stable UI  | ArtBot v1 | AAAI UI  | BreadImagine | horde-ng | ~~Aibrush~~ |
|--------------------------|:----------:|:--------:|:--------:|:-------------:|:--------:|:--------:|    
| Txt2Img                  |     ✔️     |    ✔️    |    ✔️   |       ✔️      |    ✔️   |    ✔️   |        
| Img2Img                  |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ❌   |    ✔️   | 
| ControlNet               |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ❌   |    ✔️   | 
| LoRa                     |     ❌     |    ✔️    |    ✔️   |       ❌      |    ✔️   |    ✔️   | 
| Inpainting               |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ❌   |    ❌   |  
| Outpainting              |     ❌     |    ✔️    |    ❌   |       ❌      |    ❌   |    ❌   | 
| Model Selection          |     ✔️     |    ✔️    |    ✔️   |       ✔️      |    ✔️   |    ✔️   | 
| Sampler Selection        |     ✔️     |    ✔️    |    ✔️   |       Some      |    ✔️   |    ❌   | 
| Seed Specification       |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ✔️   |    ✔️   | 
| NSFW                     |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ✔️   |    ❌   | 
| Size Customization       |     ✔️     |    ✔️    |    ✔️   |       Some      |    ✔️   |    Some   | 
| Post-Processor Selection |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ✔️   |    Hi Res Fix Only   | 
| Storing Images to disk   |     ✔️     |    ✔️    |    ✔️   |       ❓      |    ✔️   |    ❓   |  
| Sharing links            |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ❌   |    ❌   | 
| Storing metadata to disk |     ❓     |    ❓    |    ✔️   |       ❌      |    ❓   |    ❌   | 
| Filetype                 |     ❓     |    ❓    |    ❓   |       ❓      |    png, webp   |    png, webp, jpeg   | 
| Multi-Post-Processors    |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ❓   |    ❌   |  
| Sorting Images           |     ❓     |    ❓    |    ❓   |       ❌      |    ❌   |    ❓   |     
| Image History            |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ❓   |    ✔️   | 
| Ratings                  |     ✔️     |    ✔️    |    ✔️   |       ❌      |    ❌   |    ❌   | 
| Image Interrogation (Img2Txt)| ✔️     |    ✔️    |    ❌   |       ❌      |    ❌   |    ❌   |     




</details>

### Bots 

#### Bots (Discord)
* [Discord bot](https://discord.com/api/oauth2/authorize?client_id=1019572037360025650&permissions=8192&scope=bot) (link for adding to your own server.)


#### Bots (Telegram)
* [Craiyon](https://t.me/CraiyonArtBot)
* [ImageSynth](https://t.me/hdimgbot)
* [Imaginarium](https://t.me/ImaginariumAIbot)

#### Bots (Other)

* [Reddit bot](https://www.reddit.com/user/stablehorde)


### Plugins

* [Photoshop](https://github.com/AbdullahAlfaraj/Auto-Photoshop-StableDiffusion-Plugin)
* [Genalt chrome](https://chrome.google.com/webstore/detail/genalt-generated-ai-alter/ekbmkapnmnhhgfmjdnchgmcfggibebnn)
* [Godot addon](https://github.com/db0/Stable-Horde-Client-Addon)
* [Krita plugin](https://github.com/blueturtleai/krita-stable-diffusion)
* [GIMP plugin](https://github.com/blueturtleai/gimp-stable-diffusion/tree/main/stablehorde)
* [Photoshop plugin](https://github.com/grizbil/Auto-Photoshop-StableDiffusion-Plugin)

### Other
* [ROLL-E AI (roblox interface)](https://www.roblox.com/games/11753349926/v1-2-ROLL-E-AI)


### Feature Comparison

Note this does not compare all clients but provides an overview of: Lucid Creations, Stable UI , Art Bot, AAAI UI, Stable Horde Flutter, and A1111 Client. For individual platform comparisons, see the appropriate sections such as [Mobile (Android)](#Mobile-Android)


#### Device Accessibility and Setup

| Feature                  | Lucid Creations | Stable UI  | ArtBot  | AAAI UI  | ~~Stable Horde Flutter~~  | ~~A1111 Client~~ |
|--------------------------|:---------------:|:----------:|:--------:|:--------:|:---------------------:|:---------------:|
| Local Executable         |       ✔️        |     ❌     |    ❌    |    ❌    |           ❌          |        ✔️    |
| Available in browser     |       ✔️📼     |     ✔️     |    ✔️    |    ✔️    |           ❌          |        ❌🔻  |
| Works on mobile          |       ❌        |     ✔️     |    ✔️    |    ✔️    |           ✔️          |        ❌️    |
| Free                     |       ✔️        |     ✔️     |    ✔️    |    ✔️    |           ✔️          |        ✔️    |
| Ads (Non-Intrusive)      |       ❌        |     ❌     |    ❌    |    ❌    |           ❌          |        ❌    |
| Ads (Intrusive)          |       ❌        |     ❌     |    ❌    |    ❌    |           ❌          |        ❌    |
| Open Sourced             |       ✔️        |     ✔️     |    ✔️    |    ✔️    |           ✔️          |        ✔️    |

📼Demo version: Cannot save to disk when run in browser

🔻Technically runs in browser, but practically you run it on your own PC, thus requiring installation

#### Main features                                                                                          
                                                                                                         
| Feature                  | Lucid Creations | Stable UI  | ArtBot  | AAAI UI  | ~~Stable Horde Flutter~~  | ~~A1111 Client~~  |
|--------------------------|:---------------:|:----------:|:--------:|:--------:|:---------------------:|:---------------------:|
| Img2Img                  |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ✔️           |          ✔️           |
| ControlNet               |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ✔️           |          ✔️           |
| LoRa                     |       ✔️        |     ❌     |    ❌    |    ✔️    |          ❌           |          ❌           |
| Inpainting               |       ❌        |     ✔️     |    ✔️    |    ✔️    |          ❌           |          ✔️           |
| Outpainting              |       ❌        |     ❌     |    ✔️    |    ❌    |          ❌           |          ❌           |
| Model Selection          |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ✔️           |          ✔️           |
| Sampler Selection        |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ❌           |          ✔️           |
| Seed Specification       |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ✔️            |          ✔️           |
| NSFW                     |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ✔️🔹         |          ❓            | 
| Size Customization       |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ❌           |          ✔️           |
| Post-Processor Selection |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ✔️           |          ✔️           |
| Storing Images to disk   |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ✔️           |          ✔️           |
| Ratings                  |       ✔️🔸      |     ✔️     |    ✔️    |    ✔️    |          ❌           |           ❓           | 
| Image Interrogation      |       ❌        |     ✔️     |    ✔️    |    ❌    |          ❌           |          ❓            |
| Sharing links            |       ❌        |     ✔️     |    ✔️    |    ✔️    |          ❌           |          ❓            |
| Storing metadata to disk |       ✔️        |     ❓      |    ❓    | ✔️        |          ❓            |           ❓           |
| Filetype                 |      webp       |     ❓      |    ❓    |    ❓     |          ❓            |           ❓           |
| Multi-Post-Processors    |       ✔️        |     ✔️     |    ✔️    |    ✔️    |          ❓            |          ❓            |
| Sorting Images           |       ❌        |     ❓      |    ❓    |    ❓     |          ❓            |          ❓            |
| Multiple ControlNet      |       ⭕️         |     ⭕️      |    ⭕️    |    ⭕️     |          ⭕️            |          ⭕️            |
| Image History            |       ❌        |     ✔️     |    ✔️    |    ✔️    |          ✔️           |          ❓            |
   
⭕️Unsupported by the AI Horde

🔹Can't be disabled

🔸Only post-generation ratings

## Text Generation

### Local Executable

* [KoboldAI Client](https://koboldai.org)
* [SillyTavern](https://docs.sillytavern.app/) 

### Web Browser

* [KoboldAI Lite](https://lite.koboldai.net)
* [Agnaistic](https://agnai.chat/)


