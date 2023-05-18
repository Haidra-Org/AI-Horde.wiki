# AI Horde

An `AI Horde` is the underlying middleware doing the smart queuing and clustering. The [official AI Horde](https://aihorde.net) is the only publicly running instance of an AI Horde at the moment, but people can set up other private or public AI Hordes. 

Different AI Hordes do not share workers, users or kudos with each other.


# Bridge

A `Bridge` is a python software doing the REST API communication between the inference worker and performing queue management on the local side.


# Worker

A `Worker` is the software using things like PyTorch to do inference for text or images. For example KoboldAI Client is the worker for a Scribe, while hordelib is the worker for a Dreamer.


# Frontend

`Frontend` is the software with which the `user` interacts directly to talk to the [AI Horde](#AI-Horde). It translates user requirements to an `API` `payload`. It can be written in any programming language and can run either on as a local executable or on the browser or on top of another service (see [Bot](#Bot)).


# Client

See [Frontend](#Frontend)


# UI

Stands for "User Interface". Sometimes called "UX" for "User eXperience"

See [Frontend](#Frontend)


# Bot

A `Bot` is typically an `AI Horde` `integration` that runs on someone else's server, and integrates between a different service an AI Horde. For example a discord bot provides the integration between Discord and AI Horde. A Reddit bot provides the integration between Reddit and AI Horde. Bots typically run as `proxies`.


# Proxy

A `Proxy` is a service which sits between the [Frontend](#Frontend) and a [AI Horde](#AI-Horde). This means that a AI Horde request logic is handled the proxy servers instead of the [user](#User)'s computer. For example in a Discord [Bot](#Bot), the Discord itself (and the `/slash` command therein) is the [Frontend](#Frontend) and the bot servers are the proxy.
Proxies can read your request details, and even store your [API key](#API key) for re-use later. As such, it's important to not use proxy services you do not trust!


# Plugin

A piece of code that is called from within another application to extend its functionalities so that it can talk to the AI Horde. For example the Krita plugin allows Krita to perform inpainting on images being worked on.


# Integration

Any Software which uses the [AI Horde](#AI-Horde) [API](#API) to provide functionality


# API

The [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) interface to an [AI Horde](#AI-Horde). The official one can be found at https://aihorde.net/api.


# API key

A random assortment of characters identifying a [user](#user) of an [AI Horde](#AI Horde) and allowing to use all operations of the [API](#API). It should be treated like a password and not shared with anyone. To share keys, see [Shared Key](#Shared Key)


# Shared Key

A UUID identifying a user of an [AI Horde](#AI Horde) which can only be used for generating images or text. It cannot be used for any other purpose and is meant to be shared.


# Dreamer

An [AI Horde](#AI-Horde) [Bridge](#Bridge) providing [text2img](#text2img), [img2img](#img2img) and [inpainting](#Inpainting) capabilities.

Dreamers generate [kudos](#kudos) per image generation with the baseline being 10 kudos for an image of 512x512 pixels at 50 steps. 

Dreamers also receive uptime kudos every, with the number increasing with the amount of [models](#model) they serve at the same time

# Scribe

An [AI Horde](#AI-Horde) [Bridge](#Bridge) providing [LLM](#LLM) Generation capabilities

Scribes generate [kudos](#kudos) per text generation with the baseline being 10 kudos for 80 tokens in a 2.7b model. The kudos generated scales with the amount of parameters in the model size.

Scribes also receive uptime kudos every 10 minutes, with the number increasing with the parameters in by their model.


# Alchemist

An [AI Horde](#AI-Horde) [Bridge](#Bridge) providing Image [Interrogation](#Interrogation) and Image post-processing capabilities

Alchemists generate [kudos](#kudos) per image alchemy with the baseline being 1-3 kudos based on the difficulty of the task

Alchemists also receive 40 uptime kudos every 10 minutes.


# Interrogation

Processing an Image via AI Models and figuring out information about it, such as a caption, or whether it's NSFW


# img2text

See [Interrogation](#Interrogation)


# Post-Processing

Processing an image and altering it in some way. For example upscaling it, fixing a badly drawn face, or removing its background.

Not to be confused with img2img or inpainting


# text2img

See [Wikipedia](https://en.wikipedia.org/wiki/Text-to-image_model)

The [AI Horde](#AI-Horde) uses [Stable Diffusion](#Stable Diffusion)



# img2img

Using an image as the noise source for a Stable Diffusion generation. 

An img2img can optionally be provided with a [mask](#mask) which points only a small area of it. It is a worse version of [inpainting](#Inpainting) but it's advantage is that it can be run on any model


# Inpainting

A specialized AI model for changing only parts of the image, while keeping the rest intact. Better trained to take context into account compared to [img2img](#img2img) + [mask](#Mask) 


# Mask

An image matching the resolution of an source image sent to [img2img](#img2img) or [inpainting](#inpainting), but in black and white. Black areas represents the areas to leave intact, while white represent the areas to run inference against.


# Stable Diffusion

The most popular open source Generative AI model for text to image operations. 

[Wikipedia](https://en.wikipedia.org/wiki/Stable_Diffusion)


#  KoboldAI Client

An open source software capable of providing local [LLM](#LLM) Inference. It provides its own REST API, which allows it to be used by the AI Horde as a (worker)[#Worker]. Newer versions come with a built-in [scribe](#Scribe).


# hordelib

The wrapper around [comfyUI](comfyUI), turning it into a library which can then be embedded into the official AI Horde [dreamer](#Dreamer)

Hordelib is provided as a [a pypi library](https://pypi.org/project/hordelib/) that can be imported into any other [FOSS](#FOSS) python project requiring Stable Diffusion capabilities.


# ComfyUI

A [FOSS](#FOSS) local [UI](#UI) for Stable Diffusion inference written in python. It is used by [hordelib](#hordelib) to turn it into a python library.

[Repository](https://github.com/comfyanonymous/ComfyUI)


# LLM

Stands for [Large Language Model](https://en.wikipedia.org/wiki/Large_language_model)


# User

An account existing in an AI Horde and allowed to perform operations in the API. There's three types of users

* [oauth2](#oauth2) user. 
* [pseudonymous] user.
* [anonymous] user. It has the lowest priority by default

# oauth2

A protocol allowing an [AI Horde](#AI Horde) to identify a [user](#user) using another identity provides. Used because it offloads user management elsewhere.

An account registered after logging in with one of the oauth2 services supported by the AI Horde has the highest priority when generating by default. 

The use of oauth2 for authentication allows the user to change their username or reset their API key

# Pseudonymous

An account registered without logging in with the [oauth2](#oauth2) services. It has the second highest priority by default but it cannot be recovered if the user misplaces its [API key](#API key)

# Anonymous

Any user using the `0000000000` [API key](#API key) is identified as anonymous. They can use the generation capabilities of the AI horde, but they have the lowest priority

# Kudos

The priority mechanism which specifies which [user](#user)'s request is generated first.


# Roles

A classification for [user](#user)s which specify extra capabilities.


# Flag

A classification for a worker or user which specify extra restrictions


# Admin

A [user](#user) who has ability to set new [#moderators](moderator) or modify user kudos.


# Moderator

A [user](#user) who has ability to set [flags](#flags) or [roles](#roles). They cannot modify kudos or assign moderator roles.

They are responsible to ensure any [malicious actors](#malicious actor) are quickly dealt with to avoid disrupting the [AI Horde](#AI Horde) operations.

Moderators also get a monthly [kudos](#kudos) stipend.

# Trusted

A [user](#user) who has run a [worker](#worker) for at least one week and generated an significant amount of [kudos](#kudos) through inference. 

Trusted user gets smoe
