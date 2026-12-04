# GPT-Live

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## 1. Meet GPT-Live

GPT-Live is our new generation of voice models that make talking with AI feel more like a natural conversation. We first introduced it in [ChatGPT](https://openai.com/index/introducing-gpt-live/). With [GPT-Live-1.1](https://developers.openai.com/api/docs/models/gpt-live-1.1) in the API, you can bring that same voice experience to your own applications.

Let’s look at the two key ideas behind GPT-Live.

### First, it can listen and speak at the same time

This is called **full duplex**. GPT-Live decides multiple times a second whether to speak, pause, or keep listening. That helps it distinguish an acknowledgment from an interruption and act accordingly, as you can see in the example below. This also makes it better at handling background noise.



[0:00](https://developers.openai.com/audio/training/gpt-live/full-duplex.mp3#t=0.66) **User** Hey, GPT-Live, can you talk to us about what makes you so different?

[0:05](https://developers.openai.com/audio/training/gpt-live/full-duplex.mp3#t=5.35) **GPT-Live** Hi. So what makes me different is I can listen and talk at the same time.

[0:07](https://developers.openai.com/audio/training/gpt-live/full-duplex.mp3#t=7.89) **User** Mm-hmm.

[0:10](https://developers.openai.com/audio/training/gpt-live/full-duplex.mp3#t=10.73) **GPT-Live** If you give a quick “mm” or “yeah,” I know you’re following along, so I can keep going.

[0:14](https://developers.openai.com/audio/training/gpt-live/full-duplex.mp3#t=14.89) **User** Is that what they call full duplex?

[0:18](https://developers.openai.com/audio/training/gpt-live/full-duplex.mp3#t=18.55) **GPT-Live** Yes. Full duplex means I can hear you while I’m talking, not one at a time.



### Second, it can delegate more complex work to a backend system

GPT-Live can hand off work to another model or agent while you keep talking, then bring the result back into the conversation when it’s ready.

GPT-Live has built-in integrations with Responses and Decisions, or you can connect an agent you’ve already built.

In the example below, GPT-Live delegates the caller’s question to `gpt-6-luna`, which uses a tool to look up the answer in the training notes.



[0:00](https://developers.openai.com/audio/training/gpt-live/course-notes.mp3#t=0.32) **User** Hey, GPT-Live, can you tell us what people are building with you?

[0:04](https://developers.openai.com/audio/training/gpt-live/course-notes.mp3#t=4.56) **GPT-Live** Yeah, I’ll check some examples from the course notes.

[0:07](https://developers.openai.com/audio/training/gpt-live/course-notes.mp3#t=7.69) **GPT-Live** Okay. The course notes say Yelp uses GPT-Live for restaurant reservations and food orders, Speak for live language lessons, Fin for customer support, and Cognition is adding voice to their AI software engineer, Devin.

[0:21](https://developers.openai.com/audio/training/gpt-live/course-notes.mp3#t=21.12) **User** Great.

[0:23](https://developers.openai.com/audio/training/gpt-live/course-notes.mp3#t=23.47) **GPT-Live** Yeah.



<h3 id="try-the-playground">Try it yourself</h3>

Try a conversation with GPT-Live using this embedded version of the [API Playground](https://platform.openai.com/audio/live?refer=developers-training-gpt-live).



[Open the GPT-Live playground in Lesson 1](https://developers.openai.com/api/training/gpt-live#try-the-playground).

[Open Playground](https://platform.openai.com/audio/live?refer=developers-training-gpt-live)





Sign in to the OpenAI Playground to start a new session billed to your API account. Your ChatGPT plan may include API credits; [check eligibility](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions) or [add credits](https://platform.openai.com/settings/organization/billing/overview?refer=developers-training-gpt-live).



#### Build your own voice app with Codex

To build a voice app of your own, [install the ChatGPT desktop app](https://chatgpt.com/download/) and [add the OpenAI Developers plugin](codex://plugins/install/openai-developers?marketplace=openai-curated). The plugin can help you set up your [API key](https://platform.openai.com/api-keys?refer=developers-training-gpt-live) and get the app running.



**Build a voice app:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a simple voice app using gpt-live-1.1 over WebRTC, without delegation. Let me choose a voice, edit the instructions, and start a conversation.
```
