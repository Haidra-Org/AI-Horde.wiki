`TODO: write a FAQ here, this will be different from the main horde one, the goal is to make it more detailed`


### Why do my images turn out distorted and noisy or abstract/broken ?

you're probably using too many weights in your prompt/negative prompt, e.g. (words or sentences within parenthesis) or (weighted like this:1.1); they make the AI pay more attention to those parts of your prompt, however, using too many of them can confuse the AI and it will most likely result in a strange, abstract or broken image (similar to too high CFG scale).


Note: they don't work the same way as the do in AUTOMATIC1111, hence why the results are different

### I'm running a Worker but I'm only getting half of the kudos, why is that ?

You will get the rest of them when you become trusted. you can become trusted by running the worker for a few days (e.g. by doing a specific number of jobs, the exact number is not known but you should get it after around 1 day).  

### how do I claim kudos that someone gifted me on the Discord server ?

type /login in any channel and click "Save Token", then enter your API key. 

don't worry about the warning saying not to enter passwords; it's perfectly safe as long as you're on the official AI Horde server (which can be found in the Getting Started page).

if there is no "Save Token" button, it's most likely because you're using an old version of Discord; update it.

### When I'm rating images, Why do I get images that tell me to rate the image an specific number ? is someone hijacking the ratings ?

No, what you're seeing is the CAPTCHA AI Horde uses to protect from botting and abuse, just rate it as the image says.

### Can this model be added to AI Horde ? Where can I request it ?

AI Horde moderators decide which models get added to the AI Horde.

To request a model, you have two options, either join the discord (if you haven't already) and send the link of the model in the [Request Model thread](https://discord.com/channels/781145214752129095/1034314422912565288) or open a pull request and add it yourself to [AI Image Model Reference](https://github.com/db0/AI-Horde-image-model-reference).


### I want to use the Colab notebook to run a worker but I can't access it, what gives ?

That notebook is not available anymore, instead there is a newer colab notebook for the worker [available here](https://colab.research.google.com/github/db0/Simple-AI-Horde-Colab/blob/main/The_Simple_Stable_Horde_Colab.ipynb) (Note - Google has banned colab notebook so it doesn't work anymore)

### I lost my API Key, what do I do ??

If you used oauth to signup, you can use oauth again and it'll change your API key but you will get to keep the kudos. however, if you did not use oauth and are logged in in the discord bot then you can use /login command to recover the key; use /login then click "Save Token" but and it'll show your API key prepopulated in the input field. there is no other way to retrieve the API key.
