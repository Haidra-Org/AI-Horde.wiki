## Image Generation (Stable Diffusion)

### Local Executable

#### PC

* [Lucid Creations](https://dbzer0.itch.io/lucid-creations/)
* [CLI](https://github.com/db0/AI-Horde-CLI)

#### Mobile

* Stable Horde Flutter ([Android](https://play.google.com/store/apps/details?id=com.nicd.stable_horde_flutter), [iOS](https://apps.apple.com/us/app/stable-horde/id1661019639)) (currently not working)
* Ai Painter ([Android](https://play.google.com/store/apps/details?id=wkygame.ai.all.in.one), [iOS](https://apps.apple.com/hk/app/%E6%A9%9F%E7%95%AB%E5%B8%AB-%E5%B0%88%E6%A5%AD%E7%9A%84ai%E7%B9%AA%E7%95%ABapp/id1644645946))

### Web Browser

* [Stable UI](https://aqualxx.github.io/stable-ui/)
* [Art Bot](https://tinybots.net/artbot/)
* [AAAI UI](https://artificial-art.eu/)
* [Patience.ai](https://www.patience.ai/)

### Bots

* [Discord bot](https://discord.com/api/oauth2/authorize?client_id=1019572037360025650&permissions=8192&scope=bot) (link for adding to your own server.)
* [Reddit bot](https://www.reddit.com/user/stablehorde)
* [Craiyon Telegram bot](https://t.me/CraiyonArtBot)

### Plugins
* [Godot addon](https://github.com/db0/Stable-Horde-Client-Addon)
* [Krita plugin](https://github.com/blueturtleai/krita-stable-diffusion)
* [GIMP plugin](https://github.com/blueturtleai/gimp-stable-diffusion/tree/main/stablehorde)
* [Photoshop plugin](https://github.com/grizbil/Auto-Photoshop-StableDiffusion-Plugin)

### Other
* [ROLL-E AI (roblox interface)](https://www.roblox.com/games/11753349926/v1-2-ROLL-E-AI)


### Feature Comparison

#### Device Accessibility and Setup

| Feature                  | Lucid Creations | Stable UI  | Art Bot  | AAAI UI  | Stable Horde Flutter  | A1111 Client |
|--------------------------|:---------------:|:----------:|:--------:|:--------:|:---------------------:|:---------------:|
| Local Executable         |       ✔️        |     ❌     |    ❌    |    ❌    |           ❌          |        ✔️    |
| Available in browser     |       ✔️📼     |     ✔️     |    ✔️    |    ✔️    |           ❌          |        ❌🔻  |
| Works on mobile          |       ❌        |     ✔️     |    ✔️    |    ✔️    |           ✔️          |        ❌️    |
| Free                     |       ✔️        |     ✔️     |    ✔️    |    ✔️    |           ✔️          |        ✔️    |
| Ads (Non-Intrusive)      |       ❌        |     ❌     |    ✔️    |    ❌    |           ❌          |        ❌    |
| Ads (Intrusive)          |       ❌        |     ❌     |    ❌    |    ❌    |           ❌          |        ❌    |
| Open Sourced             |       ✔️        |     ✔️     |    ✔️    |    ✔️    |           ✔️          |        ✔️    |

📼Demo version: Cannot save to disk when run in browser

🔻Technically runs in browser, but practically you run it on your own PC, thus requiring installation

#### Main features                                                                                          
                                                                                                         
| Feature                  | Lucid Creations | Stable UI  | Art Bot  | AAAI UI  | Stable Horde Flutter  | A1111 Client  |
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

### Web Browser

* [KoboldAI Lite](https://lite.koboldai.net)
* [Agnaistic](https://agnai.chat/)

Be careful to only input your access token into clients that you trust!
