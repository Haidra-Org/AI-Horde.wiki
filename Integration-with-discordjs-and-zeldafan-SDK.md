# API endpoints and usage information

You can use the zeldafan npm package (located at the bottom of the aihorde.net website) to post image and text generations and get the responses from the [aihorde.net/api/](https://aihorde.net/api/) endpoints.
The main one i'll be going over here is the POST /v2/generate/async endoint for image generation. If you go to the [aihorde.net api docs](/v2/generate/async) you can see the parameters you can POST for image generation or GET various status checks for image/text results. 

# How to install and use the [zeldafan nodejs package](https://www.npmjs.com/package/@zeldafan0225/ai_horde)

* First off, install the package by running: npm i @zeldafan0225/ai_horde
* Require the AIHorde class, this is the main class we will use for all our options for sending and receiving data from the endpoints: `const { AIHorde } = require("@zeldafan0225/ai_horde");`
* The main class that post your request to the endpoint is `ai_horde.postAsyncImageGenerate()`
* You can check many parameters of your request in your browser at aihorde.net/api/v2/generate/status/generationID and we will be using `ai_horde.getImageGenerationCheck()` to check the processing status of a request and `ai_horde.getImageGenerationStatus()` to get data of the final results.

## Example code and explanation

This will be at the top of your generation code, it is the main class to communicate with the rest api, more info on this part is on the npm page for the zeldafan package
`default_key:` is only needed if you want to use your api key to spend kudos for queue priority or if you have a service account (which lets you set proxy_user and other special parameters) if you don't set one then the default anonymous token will be used instead.
```js
const { AIHorde } = require("@zeldafan0225/ai_horde");

const ai_horde = new AIHorde({
  cache_interval: 1000 * 10,
  cache: {
    generations_check: 1000 * 30,
  },
  client_agent: "My-Project:v0.0.1:My-Contact",
  default_token: "yourAiHordeApiKey"
```


This part I like to have the payload in its own variable for readability of parameters, you'll notice on the npm page this is all inside the `postAsyncImageGenerate()`
these parameters can be found in the aihorde api docs, including the proper sample names and more.
* You can use any of the models found on https://tinybots.net/artbot/info/models just copy and paste the name of the model like: "AlbedoBase XL (SDXL)"
* You can set the width and height to whatever but make sure the numbers you choose are divisible by 64
* n: is the number if images to generate, discord can generate up to 4
```js
postAsyncImageGenerate()
const generationDataPayload = {
      prompt: "text input to generate an image from",
      nsfw: false,
      models: [ "modelChoice" ],  // you can use any of the models found on https://tinybots.net/artbot/info/models just copy and paste the name of the model like: "AlbedoBase XL (SDXL)"
      params: {
        height: 1024, // you can set any of these parameters however you like, make sure the numbers you choose are divisible by 64
        width: 1024,
        n: 1,  // for discord you can generate up to 4 images at a time
        steps: 30,
        cfg_scale: 6,
        sampler: "k_dpmpp_2m",
        Karras: true,
      }
    };
```


This is the main part that post your data to the end point to begin generation. you dont need your api key here if you're using the anonymous key
```js
const response = await ai_horde.postAsyncImageGenerate(generationDataPayload, yourAiHordeApiKey); 
```


Your post will generate an id which we can use to get data back from the api, i set it to this variable:
```js
const generationId = response.id;
```


Here we use `.getImageGenerationCheck` to get information about your generation as its processing. you can use the url `https://aihorde.net/api/v2/generate/status/idNumber` to check the progress and see what parameters you can check with your code.
```js
let status = await ai_horde.getImageGenerationCheck(generationId);
```


For my personal bot, I generate 4 images at a time so I check if the finished parameter says 4 before trying to get the image results and display them in discord. You can use whatever method you can come up with for this check, if you're only generating a single image you can check for status.done
```js
while (status.finished !== 4) {
      status = await ai_horde.getImageGenerationCheck(generationId);
      const waitTime = 20;
      console.log(`Job ${generationId} not done yet. Checking again in ${waitTime} seconds...`);
      await new Promise(resolve => setTimeout(resolve, waitTime * 1000));
    }
```


The main difference between `check` and `status` is that check wont have the finished image results, but status will. 
If you are checking for kobold AI text result, they will both be in just check.
Qith the `.getImageGenerationStatus` you can access the finished generation and the meta values (which i use to detect if an image returned as nsfw or not)
```js
const finishedData = await ai_horde.getImageGenerationStatus(generationId);
```


In this next section, will be an example of how to receive certain data from your status
You can get nested parameters from the status page, I set each one as a variable, i'll just show an example of how that looks but you might use them for how you handle data in your project.
```js
const genImageData = finishedData.generations[0]; // every image will be nested under the generations: and then indexed [0], [1], [2] etc for each image and their respective metadata
const metadataItem = genImageData.gen_metadata[0]; // meta data also has nested parameters, I recommend checking the status in your browser to how they are set and which ones you can use

if (metadataItem === 'censored') { some code to handle that } // just an example this probably wouldn't work right in your code as is, because sfw images will just have an undefined metadata
```


Now you can display your image to discord in an embed or reply, I use slash commands and use `deferReply` then `editReply` with the images
```js
await interaction.reply({ content: `text like model name or input`, files: [{ attachment: finishedData.generations[0].img }];
```



Now all together, it'll look something like this. Obviously if you just copy and paste this, it most likely won't work but it should get you in the direction of implementing it into your own code.
```js
const { AIHorde } = require("@zeldafan0225/ai_horde");

const ai_horde = new AIHorde({
  cache_interval: 1000 * 10,
  cache: {
    generations_check: 1000 * 30,
  },
  client_agent: "My-Project:v0.0.1:My-Contact",
  default_token: "yourAiHordeApiKey"  
});

const generationDataPayload = {
      prompt: "text input to generate an image from",
      nsfw: false,
      models: [ "modelChoice" ],
      params: {
        height: 1024, 
        width: 1024,
        n: 1,  // for discord you can generate up to 4 images at a time
        steps: 30,
        cfg_scale: 6,
        sampler: "k_dpmpp_2m",
        Karras: true,
      }
    };

const response = await ai_horde.postAsyncImageGenerate(generationDataPayload, yourAiHordeApiKey); 

const generationId = response.id;

let status = await ai_horde.getImageGenerationCheck(generationId);

while (status.finished !== 4) {
      status = await ai_horde.getImageGenerationCheck(generationId);
      const waitTime = 20;
      console.log(`Job ${generationId} not done yet. Checking again in ${waitTime} seconds...`);
      await new Promise(resolve => setTimeout(resolve, waitTime * 1000));
    }

const finishedData = await ai_horde.getImageGenerationStatus(generationId);

// you will have to write some logic to check if the metadata is defined or not, other wise you'll get undefined errors
// if you exclude this next few lines of code just for testing for your first time, it should more or less work without much issues.
const genImageData = finishedData.generations[0]; 
const metadataItem = genImageData.gen_metadata[0]; 

if (metadataItem === 'censored') { some code to handle that } 


await interaction.reply({ content: `text like model name or input`, files: [{ attachment: finishedData.generations[0].img }];
    
```