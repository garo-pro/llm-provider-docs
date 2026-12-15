# GPT-Live

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Learn how to build real-time voice interactions, connect backend tools, and handle interruptions and delegated work.

## What you'll need

- For the playground in Lesson 1, a browser with microphone access. No sign-in or API key is required.
- For your own voice app, an OpenAI Platform account with API credits or billing, a server that can securely store your API key, and a browser page served over HTTPS or localhost.
- For the delegation lessons, access to your chosen backend model or agent.

## What you'll learn

- Connect a browser microphone to GPT-Live with WebRTC.
- Set the agent’s voice and instructions, and handle interruptions.
- Delegate tasks to a backend model while the conversation continues.
- Evaluate how quickly the agent responds and whether it completes the caller’s task.
















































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

## 2. Evolution of voice agents

Let's take a look at how voice systems have evolved, so we can better understand what makes GPT-Live different.

### Cascaded voice systems

Our earliest voice systems used what's called a **cascaded approach**, which chains three models together.

1. A **speech-to-text** model converts what you say into text.
2. A **language model** uses that text to generate a response.
3. A **text-to-speech** model turns the response back into speech.

Let's look at an example below.



[0:00](https://developers.openai.com/audio/training/gpt-live/cascaded-lunch.mp3#t=0.24) **User** Hey, can you give me some options for lunch?

[0:05](https://developers.openai.com/audio/training/gpt-live/cascaded-lunch.mp3#t=5.12) **Assistant** Sure. How about a grilled chicken salad with lots of fresh veggies—

[0:09](https://developers.openai.com/audio/training/gpt-live/cascaded-lunch.mp3#t=9.36) **User** Mm-hmm.

[0:13](https://developers.openai.com/audio/training/gpt-live/cascaded-lunch.mp3#t=13.23) **Assistant** Got it. Want me to keep the ideas simple, or maybe something quick to make?



While this approach let us talk to models for the first time, as you can see from the example above, it has a few limitations.

First, **each handoff adds delay**, so the responses can sound slow and stilted.

Second, the conversation is **turn-based**. The system needs to decide when you've finished speaking so it can respond. It can use **voice activity detection**, or VAD, to detect silence. More advanced approaches also consider whether what you've said sounds complete.

Finally, the language model only sees a transcript, so it misses some of the **tone and emphasis** in your voice. Think of how the same words can sound sincere or sarcastic depending on how you say them.

### Realtime voice models

The next generation, the GPT Realtime family, brought those steps into a **single model** that can process and generate audio, reason about a request, and choose tools. That removes the handoffs between separate models and preserves more of the nuance in the audio.

Let's look at the same exchange with a Realtime model.



[0:00](https://developers.openai.com/audio/training/gpt-live/realtime-lunch.mp3#t=0.28) **User** Hey, can you give me a few ideas for lunch?

[0:03](https://developers.openai.com/audio/training/gpt-live/realtime-lunch.mp3#t=3.53) **Realtime** Try a hummus and veggie wrap with avocado and—

[0:05](https://developers.openai.com/audio/training/gpt-live/realtime-lunch.mp3#t=5.96) **User** Mm-hmm.

[0:08](https://developers.openai.com/audio/training/gpt-live/realtime-lunch.mp3#t=8.21) **Realtime** If you want, I can tailor it to what you’ve got in the fridge or your mood.



As you can see, the responses felt faster since it’s a single model that is processing and generating audio.

The limitation is that it still operates through discrete turns, using [voice activity detection](https://developers.openai.com/api/docs/guides/realtime-vad.md) to decide when you've finished speaking so the model can respond.

Getting that timing right can be difficult: a pause while you're thinking might trigger a response too early, or an acknowledgment might stop the agent when you were just following along.

### GPT-Live

The GPT-Live series addresses these limitations through two key architectural changes.

1. GPT-Live can listen and speak at the same time, which we call **full duplex**. It keeps processing what it hears while it's talking, so it can decide whether to continue, pause, or respond to what you've just said. It can also choose to interrupt you.

2. GPT-Live can use **delegation** to hand off more complex work to a backend system or agent, and it can keep talking with you while that work happens in the background.

   This separation lets you use newer backend models as they become available without replacing the voice model. And if you've already built a text-based agent, you can connect GPT-Live to it so people can use your existing tools and workflows by voice.

Let's look at the same exchange with a GPT-Live model.



[0:00](https://developers.openai.com/audio/training/gpt-live/live-lunch.mp3#t=0.28) **User** Hey, can you give me a few options for lunch?

[0:03](https://developers.openai.com/audio/training/gpt-live/live-lunch.mp3#t=3.6) **GPT-Live** Sure. You could do something simple like

[0:05](https://developers.openai.com/audio/training/gpt-live/live-lunch.mp3#t=5.4) **User** Mm-hmm.

[0:05](https://developers.openai.com/audio/training/gpt-live/live-lunch.mp3#t=5.81) **GPT-Live** a grilled chicken salad with crunchy veggies, a warm quinoa bowl with—

[0:08](https://developers.openai.com/audio/training/gpt-live/live-lunch.mp3#t=8.72) **User** Wait, does that involve me cooking? Like, I don’t want to have to grill or whatever.


[0:13](https://developers.openai.com/audio/training/gpt-live/live-lunch.mp3#t=13.76) **GPT-Live** There are other options. You could do something simple like a quick wrap…



### Try it out

Use the prompt below to build an app that lets you switch between the three approaches and try the same conversation with each one.



**Compare three voice approaches:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a local voice app that compares a cascaded speech-to-text, language model, and text-to-speech pipeline; Realtime; and GPT-Live (gpt-live-1.1). Let me switch between them using the same assistant instructions. Include ideas for scenarios that demonstrate the difference in the approaches.
```

In the next lesson, we'll connect to GPT-Live and build our first voice application.

## 3. Build your first voice application with GPT-Live

In this lesson, we’re going to connect to GPT-Live and build our first voice application.

### Streaming audio

Let’s start with how our application exchanges audio with the model.



In a text-based application, we can wait until someone finishes typing their message before we send it. With live voice, we need to **send audio as the person speaks**, without waiting for a complete recording.





When GPT-Live replies, we also need to **play the audio as the model generates it**, rather than wait for the whole answer.



That means we need a connection that stays open for the whole conversation and lets audio flow in both directions at once.

Let’s look at two ways of doing that: WebSocket and WebRTC.

#### WebSocket

A WebSocket connection lets our application and GPT-Live send messages back and forth at any time. It can carry audio, but it wasn’t built specifically for audio streaming, so our application needs to handle more of the work.

For example, GPT-Live sends audio as it generates a reply, but network delays can make the pieces arrive at uneven intervals. Our application needs to buffer a little audio so a short delay doesn’t leave a gap in what the user hears.

#### WebRTC

WebRTC, on the other hand, was built for live audio and video. It handles much of that work for us, including compressing the audio and keeping playback smooth when pieces arrive unevenly.

That’s why we recommend WebRTC for GPT-Live audio connections in browser, mobile, and server applications. It’s what we’ll use throughout this training.

If you’re building an agent that people call over the phone, you can also connect through a phone provider using **SIP**, a standard used to set up internet phone calls. Although we won’t cover SIP in this training, you can find more details in the [SIP guide](https://developers.openai.com/api/docs/guides/voice-sip.md?api=live).

### WebRTC walkthrough

Let’s follow a browser app from the first microphone request to the end of a GPT-Live session. Select **Show code** to follow along in the browser and server files.



#### Browser and server

Let’s say we’re building a voice app that people use in their browser, with a server running behind it. We’ll use both to set up a WebRTC connection between the browser and OpenAI, where GPT-Live runs.







#### Request microphone access

First, the browser asks for permission to use the microphone so it can capture the user’s voice.







#### Prepare the microphone and speaker

Once we have that permission, we can add the microphone’s outgoing **audio track** to the WebRTC connection. We also set up the browser to play the track coming back from GPT-Live through the speaker.







#### Create a data channel for messages

Next, we add a **data channel** to the same connection. The browser can use it to receive transcripts and session updates from OpenAI. It can also send commands back over that channel, like a request to end the conversation.







#### Generate the browser’s SDP offer

WebRTC compresses audio, so the browser and OpenAI need a format they both support. They also need to know how to reach each other. The browser generates an **SDP offer** with its audio formats, support for the data channel, and the network addresses and ports OpenAI can try.







#### Send the offer to our application server

The browser asks our server to create a GPT-Live session and includes its SDP offer. The request to OpenAI needs our app’s API key, so the server makes that call on the user’s behalf.







#### Add the session settings

On the server, we put the offer into a request to OpenAI. We include the model name and the instructions we want GPT-Live to follow during the conversation.







#### Create a session with OpenAI

Our server sends the request with its API key. OpenAI creates a **session** for the conversation using those settings and prepares the connection details the browser needs to join it.







#### Pass OpenAI’s answer back to the browser

OpenAI returns those details in an **SDP answer**. It tells the browser which audio formats OpenAI accepts and where to reach it. Our server passes the answer back to the browser.







#### Use the answer to finish connecting

The browser uses the addresses in the answer to reach OpenAI and finish setting up the WebRTC connection. From here, audio and messages can travel directly between the browser and GPT-Live.







#### Wait for the session to start

Once the data channel opens, OpenAI uses it to confirm that the session is ready. The browser waits for that `session.started` message before sending any commands.







#### Send microphone audio and hear the reply

During the conversation, the user’s voice goes to GPT-Live on one audio track, and the model’s voice comes back on the other. Both tracks can be active at once, so GPT-Live can keep listening while it speaks.







#### Display the transcript as it arrives

As GPT-Live speaks, OpenAI sends transcript updates over the data channel. Your app can display the text in the browser as each update arrives.







#### Context compaction

GPT-Live automatically [**compacts the conversation history**](https://developers.openai.com/api/docs/guides/live-conversations.md#manage-longer-conversations) when the context window is over 90% full. The session continues with your instructions, recent messages, and any available summary. Store any key details you’ll need later in your application because the summary could omit them.







#### Disconnect from GPT-Live

The browser can ask OpenAI to close the session. For example, it might do this when the user ends the conversation or when your app ends it after a period of inactivity. Once OpenAI confirms the session is closed, the browser disconnects and releases the microphone.



### Connecting your server to the session

As you saw in the walkthrough, our server helps set up the WebRTC connection. But once it’s open, the browser and GPT-Live exchange audio and messages directly.

To let our server follow the conversation too, we can connect it to the same session over a WebSocket. That’s called a **sideband connection**. The server can receive transcripts and delegation requests while the browser handles the call audio. It can also send instructions back to GPT-Live.

### Try the application yourself



**Build a WebRTC voice app:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a browser voice app that connects to GPT-Live-1.1 over WebRTC. Show each step as it happens, from microphone access to the browser’s offer, the server’s session request, and the answer that comes back to the browser. Once I’m connected, let me talk to GPT-Live and watch the transcript arrive over the data channel.

Lesson 3: https://developers.openai.com/api/training/gpt-live/3-build-your-first-voice-application-with-gpt-live.md
```



You'll need Node.js 22.6 or later and an OpenAI project with GPT-Live access. In a new directory, install the server dependencies with `npm install openai@7.52.0 express@5.2.1` and set `OPENAI_API_KEY` in the server's environment.

<details>
<summary>Server code (server.ts)</summary>

This server serves `index.html` and handles the `/api/session` request. Its origin check is for local development. Before making the app available to other people, add your application's authentication, authorization, and request limits.

```typescript
import express from "express";
import OpenAI from "openai";
import { readFile } from "node:fs/promises";
import { resolve } from "node:path";

const app = express();
const client = new OpenAI({ maxRetries: 0 });
const port = 3000;
const origin = `http://localhost:${port}`;
const indexPath = resolve("index.html");

app.use(express.json({ limit: "64kb" }));
app.get("/", async (_request, response) => {
  response.type("html").send(await readFile(indexPath, "utf8"));
});

// Local-only demo. Add your application's authentication and authorization
// before exposing session creation to other users.
app.post("/api/session", async (request, response) => {
  if (request.headers.origin !== origin) {
    response.status(403).json({ error: "Unexpected request origin" });
    return;
  }
  if (typeof request.body?.sdp !== "string" || !request.body.sdp.trim()) {
    response.status(400).json({ error: "An SDP offer is required" });
    return;
  }
  if (!process.env.OPENAI_API_KEY) {
    response.status(503).json({ error: "Set OPENAI_API_KEY on the server" });
    return;
  }

  try {
    const result = await client.live.create({
      session: {
        model: "gpt-live-1.1",
        instructions:
          "Be friendly and concise. Help the user practice a voice conversation.",
      },
      transport: {
        type: "webrtc",
        sdp: request.body.sdp,
      },
    });
    // Preserve the SDK's typed session ID and SDP answer.
    response.status(201).json(result);
  } catch (error) {
    if (!(error instanceof OpenAI.APIError)) throw error;
    console.error("Live session creation failed", error.status);
    response
      .status(error.status ?? 502)
      .json({ error: "Live session creation failed" });
  }
});

app.listen(port, "127.0.0.1", () => console.log(`Open ${origin}`));
```


</details>

<details>
<summary>Browser code (index.html)</summary>

Create `index.html` alongside `server.ts` with this structure, then paste the browser code into its module script.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>My first GPT-Live conversation</title>
  </head>
  <body>
    <script type="module">
      // Paste the browser code here.
    </script>
  </body>
</html>
```

```typescript
"use strict";
const start = document.createElement("button");
start.textContent = "Start conversation";
const stop = document.createElement("button");
stop.textContent = "End conversation";
stop.disabled = true;
const status = document.createElement("p");
const audio = new Audio();
audio.autoplay = true;
audio.controls = true;
const userHeading = document.createElement("h2");
userHeading.textContent = "You";
const userTranscript = document.createElement("p");
const assistantHeading = document.createElement("h2");
assistantHeading.textContent = "GPT-Live";
const assistantTranscript = document.createElement("p");
const transcriptFragments = [];
document.body.append(start, stop, status, audio, userHeading, userTranscript, assistantHeading, assistantTranscript);
let peer;
let events;
let microphone;
let closeTimeout;
let ready = false;
let finalized = false;
function cleanup() {
    clearTimeout(closeTimeout);
    microphone?.getTracks().forEach((track) => track.stop());
    events?.close();
    peer?.close();
    audio.srcObject = null;
    ready = false;
    start.disabled = false;
    stop.disabled = true;
}
start.addEventListener("click", async () => {
    start.disabled = true;
    finalized = false;
    userTranscript.textContent = "";
    assistantTranscript.textContent = "";
    transcriptFragments.length = 0;
    status.textContent = "Connecting…";
    try {
        const connection = new RTCPeerConnection();
        peer = connection;
        connection.addEventListener("track", (event) => {
            audio.srcObject = new MediaStream([event.track]);
            audio.play().catch(() => {
                status.textContent =
                    "Select play on the audio controls to hear the assistant.";
            });
        });
        microphone = await navigator.mediaDevices.getUserMedia({ audio: true });
        for (const track of microphone.getAudioTracks()) {
            connection.addTrack(track, microphone);
        }
        // Create the event channel before creating the SDP offer.
        events = connection.createDataChannel("oai-events");
        events.addEventListener("message", ({ data }) => {
            const event = JSON.parse(data);
            if (event.type === "session.started") {
                ready = true;
                stop.disabled = false;
                status.textContent = "Connected: " + event.session.id;
            }
            else if (event.type === "session.closed") {
                finalized = true;
                console.log("Final session usage", event.usage);
                console.log("Transcript fragments", transcriptFragments);
                status.textContent = "Conversation ended.";
                cleanup();
            }
            else if (event.type === "session.input_transcript.delta") {
                userTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
            else if (event.type === "session.output_transcript.delta") {
                assistantTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
        });
        events.addEventListener("close", (event) => {
            if (event.target !== events)
                return;
            if (!finalized) {
                status.textContent = "Disconnected without final session usage.";
                cleanup();
            }
        });
        const offer = await connection.createOffer();
        await connection.setLocalDescription(offer);
        if (connection.iceGatheringState !== "complete") {
            await new Promise((resolve, reject) => {
                const timeout = setTimeout(() => {
                    connection.removeEventListener("icegatheringstatechange", onState);
                    reject(new Error("Timed out while gathering ICE candidates"));
                }, 10_000);
                function onState() {
                    if (connection.iceGatheringState !== "complete")
                        return;
                    clearTimeout(timeout);
                    connection.removeEventListener("icegatheringstatechange", onState);
                    resolve(undefined);
                }
                connection.addEventListener("icegatheringstatechange", onState);
                onState();
            });
        }
        const sdp = connection.localDescription?.sdp;
        if (!sdp)
            throw new Error("Missing local SDP offer");
        const response = await fetch("/api/session", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ sdp }),
        });
        if (!response.ok)
            throw new Error(await response.text());
        const result = await response.json();
        console.log("Created session", result.session.id);
        await connection.setRemoteDescription({
            type: "answer",
            sdp: result.transport.sdp,
        });
        // The HTTP request started this session. Do not send session.start here.
    }
    catch (error) {
        status.textContent =
            error instanceof Error ? error.message : String(error);
        cleanup();
    }
});
stop.addEventListener("click", () => {
    if (!ready || !events || events.readyState !== "open")
        return;
    stop.disabled = true;
    status.textContent = "Finishing the conversation…";
    // The session.closed handler is already registered. Keep media and events
    // alive while pending work drains; only clean up after the final event.
    events.send(JSON.stringify({ type: "session.close" }));
    closeTimeout = window.setTimeout(() => {
        status.textContent = "Incomplete finalization: no session.closed event.";
        cleanup();
    }, 15_000);
});
```


</details>

Run `node --experimental-strip-types server.ts`, open `http://localhost:3000`, and select **Start conversation**. Allow microphone access and wait for Connected. Try asking for a lunch idea. You should hear the reply and see separate text for you and GPT-Live. If your browser blocks audio playback, use the audio controls on the page. Select **End conversation** when you're done. Running your own session uses your project's [GPT-Live credits or paid balance](https://developers.openai.com/api/docs/models/gpt-live-1.1).



## 4. Customizing GPT-Live

In this lesson, we’ll customize our voice agent. We’ll choose its voice, set it up to start the conversation, and learn how to prompt it effectively.





### Choosing a voice

GPT-Live offers a range of voices across languages and accents. You can explore the [full list of built-in voices](https://developers.openai.com/api/docs/guides/live-conversations.md#voice-options) to find one that fits your application.

To use a voice, include its name in the request your server sends to start the session. Listen to a few examples below and see how each voice is set in the request.






<MarkdownExportOnly>

**English (Australian) sample · Ripple**

</MarkdownExportOnly>

<ConversationAudio
  voiceSample
  client:load
  ariaLabel="English (Australian) voice preview"
  assistantLabel="Ripple"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/ripple-preview.mp3"
  duration={customizationExamples.ripple.duration}
  waveform={customizationExamples.ripple.waveform}
  captionsSrc="/audio/training/gpt-live/customization/ripple-preview.vtt"
  captionsLanguage={{ code: "en-AU", label: "English (Australian)" }}
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/ripple-preview.mp3#t=0) **Ripple** Hello from GPT-Live.

[0:01](https://developers.openai.com/audio/training/gpt-live/customization/ripple-preview.mp3#t=1.75) **Ripple** Welcome to full-duplex voice that feels natural and smooth without interruptions.

</ConversationAudio>







<MarkdownExportOnly>

**English (British) sample · Vesper**

</MarkdownExportOnly>

<ConversationAudio
  voiceSample
  client:load
  ariaLabel="English (British) voice preview"
  assistantLabel="Vesper"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/vesper-preview.mp3"
  duration={customizationExamples.vesper.duration}
  waveform={customizationExamples.vesper.waveform}
  captionsSrc="/audio/training/gpt-live/customization/vesper-preview.vtt"
  captionsLanguage={{ code: "en-GB", label: "English (British)" }}
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/vesper-preview.mp3#t=0) **Vesper** Hello from GPT-Live.

[0:01](https://developers.openai.com/audio/training/gpt-live/customization/vesper-preview.mp3#t=1.79) **Vesper** Welcome to full-duplex voice that feels natural and smooth without interruptions.

</ConversationAudio>







<MarkdownExportOnly>

**English (Irish) sample · Willow**

</MarkdownExportOnly>

<ConversationAudio
  voiceSample
  client:load
  ariaLabel="English (Irish) voice preview"
  assistantLabel="Willow"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/willow-preview.mp3"
  duration={customizationExamples.willow.duration}
  waveform={customizationExamples.willow.waveform}
  captionsSrc="/audio/training/gpt-live/customization/willow-preview.vtt"
  captionsLanguage={{ code: "en-IE", label: "English (Irish)" }}
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/willow-preview.mp3#t=0) **Willow** Hello from GPT-Live.

[0:01](https://developers.openai.com/audio/training/gpt-live/customization/willow-preview.mp3#t=1.86) **Willow** Welcome to full-duplex voice that feels natural and smooth without interruptions.

</ConversationAudio>







<MarkdownExportOnly>

**French sample · Brise**

</MarkdownExportOnly>

<ConversationAudio
  voiceSample
  client:load
  ariaLabel="French voice preview"
  assistantLabel="Brise"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/brise-preview.mp3"
  duration={customizationExamples.fr.duration}
  waveform={customizationExamples.fr.waveform}
  captionsSrc="/audio/training/gpt-live/customization/brise-preview.vtt"
  captionsLanguage={{ code: "fr", label: "French" }}
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/brise-preview.mp3#t=0) **Brise** 
Bonjour de la part de GPT-Live.


[0:02](https://developers.openai.com/audio/training/gpt-live/customization/brise-preview.mp3#t=2.04) **Brise** 
Bienvenue dans une conversation vocale en duplex intégral, naturelle et fluide, sans interruption.

</ConversationAudio>







<MarkdownExportOnly>

**Hindi sample · Nira**

</MarkdownExportOnly>

<ConversationAudio
  voiceSample
  client:load
  ariaLabel="Hindi voice preview"
  assistantLabel="Nira"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/nira-preview.mp3"
  duration={customizationExamples.hi.duration}
  waveform={customizationExamples.hi.waveform}
  captionsSrc="/audio/training/gpt-live/customization/nira-preview.vtt"
  captionsLanguage={{ code: "hi", label: "Hindi" }}
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/nira-preview.mp3#t=0) **Nira** 
जीपीटी लाइव की ओर से नमस्ते।


[0:02](https://developers.openai.com/audio/training/gpt-live/customization/nira-preview.mp3#t=2.38) **Nira** 
बिना रुकावट के स्वाभाविक और सहज लगने वाली फुल डुप्लेक्स वॉइस बातचीत में आपका स्वागत है।

</ConversationAudio>







<MarkdownExportOnly>

**Japanese sample · Harema**

</MarkdownExportOnly>

<ConversationAudio
  voiceSample
  client:load
  ariaLabel="Japanese voice preview"
  assistantLabel="Harema"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/harema-preview.mp3"
  duration={customizationExamples.ja.duration}
  waveform={customizationExamples.ja.waveform}
  captionsSrc="/audio/training/gpt-live/customization/harema-preview.vtt"
  captionsLanguage={{ code: "ja", label: "Japanese" }}
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/harema-preview.mp3#t=0) **Harema** 
GPT-Liveへようこそ。


[0:03](https://developers.openai.com/audio/training/gpt-live/customization/harema-preview.mp3#t=3.01) **Harema** 
AIが話している途中でも、気軽に話しかけられます。


[0:07](https://developers.openai.com/audio/training/gpt-live/customization/harema-preview.mp3#t=7.46) **Harema** 
自然でスムーズな音声会話をお楽しみください。

</ConversationAudio>






You can also create your own voice from a description or a recording.

#### Create a voice from a description






With **prompt-to-voice**, we describe how we want the voice to sound, including details like age, accent, pitch, and pace. We can also include a short sample script to guide voice generation.







Our server sends the request to the Audio API, which creates the voice and returns a voice ID.







To use the voice in a GPT-Live session, our server includes the voice ID in the session request. We also recommend repeating the original voice description in the session instructions to reinforce the accent and delivery.







<ConversationAudio
  client:load
  voiceSample
  assistantLabel="Cockney"
  ariaLabel="Cockney voice sample"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/cockney-reply.mp3"
  duration={customizationExamples.cockney.duration}
  waveform={customizationExamples.cockney.waveform}
  captionsSrc="/audio/training/gpt-live/customization/cockney-reply.vtt"
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/cockney-reply.mp3#t=0) **GPT-Live** Oh yeah, not bad at all, ta.

[0:02](https://developers.openai.com/audio/training/gpt-live/customization/cockney-reply.mp3#t=2.4) **GPT-Live** Just buzzing along.

[0:03](https://developers.openai.com/audio/training/gpt-live/customization/cockney-reply.mp3#t=3.6) **GPT-Live** What are you up to?

</ConversationAudio>








**Session request**

```json
{
  "session": {
    "model": "gpt-live-1.1",
    "audio": {
      "output": {
        "voice": {
          "id": "voice_123"
        }
      }
    },
    "instructions": "An adult man with a Cockney accent from East London. Quick, chatty, lively delivery.",
    "input": []
  },
  "transport": {
    "type": "webrtc",
    "sdp": "<SDP offer from the browser>"
  }
}
```


**Create the voice · create-voice.sh**

```bash
#!/usr/bin/env bash
set -euo pipefail

voice=$(curl --fail-with-body --silent --show-error \
  https://api.openai.com/v1/audio/voices \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  --data-binary @- <<'JSON'
{
  "type": "prompt",
  "model": "auto",
  "name": "Cockney accent",
  "prompt": "An adult man with a Cockney accent from East London. Quick, chatty, lively delivery."
}
JSON
)
printf '%s\n' "$voice" > cockney-voice.json

```


**Use the voice · server.ts**

```typescript
import express from "express";
import type { InitialItem } from "openai/resources/live/live";
import OpenAI from "openai";
import { readFile } from "node:fs/promises";
import { resolve } from "node:path";

const app = express();
const client = new OpenAI({ maxRetries: 0 });
const port = 3000;
const origin = `http://localhost:${port}`;
const indexPath = resolve("index.html");

const agent = {
  "voice": "willow",
  "voiceFile": "cockney-voice.json",
  "instructions": "",
  "opening": ""
};

// Both creation methods return a voice ID. Text-based voices also include the prompt.
const savedVoice = agent.voiceFile
  ? JSON.parse(await readFile(agent.voiceFile, "utf8"))
  : null;
if (
  savedVoice &&
  (typeof savedVoice.id !== "string" ||
    !savedVoice.id ||
    (savedVoice.prompt != null && typeof savedVoice.prompt !== "string"))
) {
  throw new Error(
    "Expected a saved voice with an id and an optional text prompt"
  );
}

function developerMessage(text: string): InitialItem {
  return {
    type: "message",
    role: "developer",
    content: [{ type: "input_text", text }],
  };
}

app.use(express.json({ limit: "64kb" }));
app.get("/", async (_request, response) => {
  response.type("html").send(await readFile(indexPath, "utf8"));
});

// Local-only demo. Add your application's authentication and authorization
// before exposing session creation to other users.
app.post("/api/session", async (request, response) => {
  if (request.headers.origin !== origin) {
    response.status(403).json({ error: "Unexpected request origin" });
    return;
  }
  if (typeof request.body?.sdp !== "string" || !request.body.sdp.trim()) {
    response.status(400).json({ error: "An SDP offer is required" });
    return;
  }
  if (!process.env.OPENAI_API_KEY) {
    response.status(503).json({ error: "Set OPENAI_API_KEY on the server" });
    return;
  }

  try {
    const result = await client.live.create({
      session: {
        model: "gpt-live-1.1",
        audio: {
          output: { voice: savedVoice ? { id: savedVoice.id } : agent.voice },
        },
        instructions: [savedVoice?.prompt, agent.instructions]
          .filter(Boolean)
          .join("\n\n"),
        input: agent.opening ? [developerMessage(agent.opening)] : [],
      },
      transport: {
        type: "webrtc",
        sdp: request.body.sdp,
      },
    });
    response.status(201).json(result);
  } catch (error) {
    if (!(error instanceof OpenAI.APIError)) throw error;
    console.error("Live session creation failed", error.status);
    response
      .status(error.status ?? 502)
      .json({ error: "Live session creation failed" });
  }
});

app.listen(port, "127.0.0.1", () => console.log(`Open ${origin}`));
```


**Connect the browser · index.html**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My GPT-Live conversation</title>
</head>
<body>
<script type="module">
"use strict";
const start = document.createElement("button");
start.textContent = "Start conversation";
const stop = document.createElement("button");
stop.textContent = "End conversation";
stop.disabled = true;
const status = document.createElement("p");
const audio = new Audio();
audio.autoplay = true;
audio.controls = true;
const userHeading = document.createElement("h2");
userHeading.textContent = "You";
const userTranscript = document.createElement("p");
const assistantHeading = document.createElement("h2");
assistantHeading.textContent = "GPT-Live";
const assistantTranscript = document.createElement("p");
const transcriptFragments = [];
document.body.append(start, stop, status, audio, userHeading, userTranscript, assistantHeading, assistantTranscript);
let peer;
let events;
let microphone;
let closeTimeout;
let ready = false;
let finalized = false;
function cleanup() {
    clearTimeout(closeTimeout);
    microphone?.getTracks().forEach((track) => track.stop());
    events?.close();
    peer?.close();
    audio.srcObject = null;
    ready = false;
    start.disabled = false;
    stop.disabled = true;
}
start.addEventListener("click", async () => {
    start.disabled = true;
    finalized = false;
    userTranscript.textContent = "";
    assistantTranscript.textContent = "";
    transcriptFragments.length = 0;
    status.textContent = "Connecting…";
    try {
        const connection = new RTCPeerConnection();
        peer = connection;
        connection.addEventListener("track", (event) => {
            audio.srcObject = new MediaStream([event.track]);
            audio.play().catch(() => {
                status.textContent =
                    "Select play on the audio controls to hear the assistant.";
            });
        });
        microphone = await navigator.mediaDevices.getUserMedia({ audio: true });
        // Keep the input track active, including silence before the caller speaks.
        for (const track of microphone.getAudioTracks()) {
            connection.addTrack(track, microphone);
        }
        // Create the event channel before creating the SDP offer.
        events = connection.createDataChannel("oai-events");
        events.addEventListener("message", ({ data }) => {
            const event = JSON.parse(data);
            if (event.type === "session.started") {
                ready = true;
                stop.disabled = false;
                status.textContent = "Connected: " + event.session.id;
            }
            else if (event.type === "session.closed") {
                finalized = true;
                console.log("Final session usage", event.usage);
                console.log("Transcript fragments", transcriptFragments);
                status.textContent = "Conversation ended.";
                cleanup();
            }
            else if (event.type === "session.input_transcript.delta") {
                userTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
            else if (event.type === "session.output_transcript.delta") {
                assistantTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
        });
        events.addEventListener("close", (event) => {
            if (event.target !== events)
                return;
            if (!finalized) {
                status.textContent = "Disconnected without final session usage.";
                cleanup();
            }
        });
        const offer = await connection.createOffer();
        await connection.setLocalDescription(offer);
        if (connection.iceGatheringState !== "complete") {
            await new Promise((resolve, reject) => {
                const timeout = setTimeout(() => {
                    connection.removeEventListener("icegatheringstatechange", onState);
                    reject(new Error("Timed out while gathering ICE candidates"));
                }, 10_000);
                function onState() {
                    if (connection.iceGatheringState !== "complete")
                        return;
                    clearTimeout(timeout);
                    connection.removeEventListener("icegatheringstatechange", onState);
                    resolve(undefined);
                }
                connection.addEventListener("icegatheringstatechange", onState);
                onState();
            });
        }
        const sdp = connection.localDescription?.sdp;
        if (!sdp)
            throw new Error("Missing local SDP offer");
        const response = await fetch("/api/session", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ sdp }),
        });
        if (!response.ok)
            throw new Error(await response.text());
        const result = await response.json();
        console.log("Created session", result.session.id);
        await connection.setRemoteDescription({
            type: "answer",
            sdp: result.transport.sdp,
        });
        // The HTTP request started this session. Do not send session.start here.
    }
    catch (error) {
        status.textContent =
            error instanceof Error ? error.message : String(error);
        cleanup();
    }
});
stop.addEventListener("click", () => {
    if (!ready || !events || events.readyState !== "open")
        return;
    stop.disabled = true;
    status.textContent = "Finishing the conversation…";
    // The session.closed handler is already registered. Keep media and events
    // alive while pending work drains; only clean up after the final event.
    events.send(JSON.stringify({ type: "session.close" }));
    closeTimeout = window.setTimeout(() => {
        status.textContent = "Incomplete finalization: no session.closed event.";
        cleanup();
    }, 15_000);
});
</script>
</body>
</html>
```



#### Create a voice from a recording



To create a voice from a recording, we’ll need two recordings from the same speaker. In one, they read a [consent phrase](https://developers.openai.com/api/docs/guides/custom-voices.md#prepare-and-upload-the-recordings) giving us permission to recreate their voice. The other is a short sample of them speaking.







First, our server sends the consent recording to the Audio API. It returns a consent ID we can use with other samples from the same speaker.







Next, our server sends that consent ID along with the voice sample. The Audio API creates the voice and returns a voice ID.







We can now use that voice in any GPT-Live session by including its ID when we start the session.





<details>
<summary>View the recording example code</summary>

**Upload the consent recording**

```bash
curl https://api.openai.com/v1/audio/voice_consents \
  -X POST \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F "name=test_consent" \
  -F "language=en" \
  -F "recording=@$HOME/tmp/voice_consent/consent_recording.wav;type=audio/x-wav"
```


**Create the voice**

```bash
curl https://api.openai.com/v1/audio/voices \
  -X POST \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F "name=test_voice" \
  -F "audio_sample=@$HOME/tmp/voice_consent/audio_sample_recording.wav;type=audio/x-wav" \
  -F "consent=cons_123abc"
```


**Use the voice in a session**

```json
{
  "session": {
    "model": "gpt-live-1.1",
    "audio": {
      "output": {
        "voice": {
          "id": "voice_456"
        }
      }
    },
    "instructions": "Be a helpful voice assistant. Keep replies brief.",
    "input": []
  },
  "transport": {
    "type": "webrtc",
    "sdp": "<SDP offer from the browser>"
  }
}
```


**server.ts**

```typescript
import express from "express";
import type { InitialItem } from "openai/resources/live/live";
import OpenAI from "openai";
import { readFile } from "node:fs/promises";
import { resolve } from "node:path";

const app = express();
const client = new OpenAI({ maxRetries: 0 });
const port = 3000;
const origin = `http://localhost:${port}`;
const indexPath = resolve("index.html");

const agent = {
  "voice": "willow",
  "voiceFile": "recorded-voice.json",
  "instructions": "Be a helpful voice assistant. Keep replies brief.",
  "opening": ""
};

// Both creation methods return a voice ID. Text-based voices also include the prompt.
const savedVoice = agent.voiceFile
  ? JSON.parse(await readFile(agent.voiceFile, "utf8"))
  : null;
if (
  savedVoice &&
  (typeof savedVoice.id !== "string" ||
    !savedVoice.id ||
    (savedVoice.prompt != null && typeof savedVoice.prompt !== "string"))
) {
  throw new Error(
    "Expected a saved voice with an id and an optional text prompt"
  );
}

function developerMessage(text: string): InitialItem {
  return {
    type: "message",
    role: "developer",
    content: [{ type: "input_text", text }],
  };
}

app.use(express.json({ limit: "64kb" }));
app.get("/", async (_request, response) => {
  response.type("html").send(await readFile(indexPath, "utf8"));
});

// Local-only demo. Add your application's authentication and authorization
// before exposing session creation to other users.
app.post("/api/session", async (request, response) => {
  if (request.headers.origin !== origin) {
    response.status(403).json({ error: "Unexpected request origin" });
    return;
  }
  if (typeof request.body?.sdp !== "string" || !request.body.sdp.trim()) {
    response.status(400).json({ error: "An SDP offer is required" });
    return;
  }
  if (!process.env.OPENAI_API_KEY) {
    response.status(503).json({ error: "Set OPENAI_API_KEY on the server" });
    return;
  }

  try {
    const result = await client.live.create({
      session: {
        model: "gpt-live-1.1",
        audio: {
          output: { voice: savedVoice ? { id: savedVoice.id } : agent.voice },
        },
        instructions: [savedVoice?.prompt, agent.instructions]
          .filter(Boolean)
          .join("\n\n"),
        input: agent.opening ? [developerMessage(agent.opening)] : [],
      },
      transport: {
        type: "webrtc",
        sdp: request.body.sdp,
      },
    });
    response.status(201).json(result);
  } catch (error) {
    if (!(error instanceof OpenAI.APIError)) throw error;
    console.error("Live session creation failed", error.status);
    response
      .status(error.status ?? 502)
      .json({ error: "Live session creation failed" });
  }
});

app.listen(port, "127.0.0.1", () => console.log(`Open ${origin}`));
```


**index.html**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My GPT-Live conversation</title>
</head>
<body>
<script type="module">
"use strict";
const start = document.createElement("button");
start.textContent = "Start conversation";
const stop = document.createElement("button");
stop.textContent = "End conversation";
stop.disabled = true;
const status = document.createElement("p");
const audio = new Audio();
audio.autoplay = true;
audio.controls = true;
const userHeading = document.createElement("h2");
userHeading.textContent = "You";
const userTranscript = document.createElement("p");
const assistantHeading = document.createElement("h2");
assistantHeading.textContent = "GPT-Live";
const assistantTranscript = document.createElement("p");
const transcriptFragments = [];
document.body.append(start, stop, status, audio, userHeading, userTranscript, assistantHeading, assistantTranscript);
let peer;
let events;
let microphone;
let closeTimeout;
let ready = false;
let finalized = false;
function cleanup() {
    clearTimeout(closeTimeout);
    microphone?.getTracks().forEach((track) => track.stop());
    events?.close();
    peer?.close();
    audio.srcObject = null;
    ready = false;
    start.disabled = false;
    stop.disabled = true;
}
start.addEventListener("click", async () => {
    start.disabled = true;
    finalized = false;
    userTranscript.textContent = "";
    assistantTranscript.textContent = "";
    transcriptFragments.length = 0;
    status.textContent = "Connecting…";
    try {
        const connection = new RTCPeerConnection();
        peer = connection;
        connection.addEventListener("track", (event) => {
            audio.srcObject = new MediaStream([event.track]);
            audio.play().catch(() => {
                status.textContent =
                    "Select play on the audio controls to hear the assistant.";
            });
        });
        microphone = await navigator.mediaDevices.getUserMedia({ audio: true });
        // Keep the input track active, including silence before the caller speaks.
        for (const track of microphone.getAudioTracks()) {
            connection.addTrack(track, microphone);
        }
        // Create the event channel before creating the SDP offer.
        events = connection.createDataChannel("oai-events");
        events.addEventListener("message", ({ data }) => {
            const event = JSON.parse(data);
            if (event.type === "session.started") {
                ready = true;
                stop.disabled = false;
                status.textContent = "Connected: " + event.session.id;
            }
            else if (event.type === "session.closed") {
                finalized = true;
                console.log("Final session usage", event.usage);
                console.log("Transcript fragments", transcriptFragments);
                status.textContent = "Conversation ended.";
                cleanup();
            }
            else if (event.type === "session.input_transcript.delta") {
                userTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
            else if (event.type === "session.output_transcript.delta") {
                assistantTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
        });
        events.addEventListener("close", (event) => {
            if (event.target !== events)
                return;
            if (!finalized) {
                status.textContent = "Disconnected without final session usage.";
                cleanup();
            }
        });
        const offer = await connection.createOffer();
        await connection.setLocalDescription(offer);
        if (connection.iceGatheringState !== "complete") {
            await new Promise((resolve, reject) => {
                const timeout = setTimeout(() => {
                    connection.removeEventListener("icegatheringstatechange", onState);
                    reject(new Error("Timed out while gathering ICE candidates"));
                }, 10_000);
                function onState() {
                    if (connection.iceGatheringState !== "complete")
                        return;
                    clearTimeout(timeout);
                    connection.removeEventListener("icegatheringstatechange", onState);
                    resolve(undefined);
                }
                connection.addEventListener("icegatheringstatechange", onState);
                onState();
            });
        }
        const sdp = connection.localDescription?.sdp;
        if (!sdp)
            throw new Error("Missing local SDP offer");
        const response = await fetch("/api/session", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ sdp }),
        });
        if (!response.ok)
            throw new Error(await response.text());
        const result = await response.json();
        console.log("Created session", result.session.id);
        await connection.setRemoteDescription({
            type: "answer",
            sdp: result.transport.sdp,
        });
        // The HTTP request started this session. Do not send session.start here.
    }
    catch (error) {
        status.textContent =
            error instanceof Error ? error.message : String(error);
        cleanup();
    }
});
stop.addEventListener("click", () => {
    if (!ready || !events || events.readyState !== "open")
        return;
    stop.disabled = true;
    status.textContent = "Finishing the conversation…";
    // The session.closed handler is already registered. Keep media and events
    // alive while pending work drains; only clean up after the final event.
    events.send(JSON.stringify({ type: "session.close" }));
    closeTimeout = window.setTimeout(() => {
        status.textContent = "Incomplete finalization: no session.closed event.";
        cleanup();
    }, 15_000);
});
</script>
</body>
</html>
```


</details>










### Customize the opening of the call

We can ask GPT-Live to open the call with a greeting.






When our server creates the session, we include a developer message telling GPT-Live what to say and which language to use. We ask it to speak first, then pause and listen.







Once the session starts, the browser keeps the microphone track open, even if the caller is quiet. GPT-Live can speak first and may paraphrase the greeting.







<ConversationAudio
  client:load
  voiceSample
  assistantLabel="greeting"
  ariaLabel="GPT-Live greeting the caller"
  recordingLabel={null}
  src="/audio/training/gpt-live/customization/cockney-introduction.mp3"
  duration={customizationExamples.openingGreeting.duration}
  waveform={customizationExamples.openingGreeting.waveform}
  captionsSrc="/audio/training/gpt-live/customization/cockney-introduction.vtt"
>

[0:00](https://developers.openai.com/audio/training/gpt-live/customization/cockney-introduction.mp3#t=0) **GPT-Live** Alright, hiya, I’m GPT-Live.

[0:02](https://developers.openai.com/audio/training/gpt-live/customization/cockney-introduction.mp3#t=2.78) **GPT-Live** How’re you doing today, mate?

</ConversationAudio>









If we want to open with a disclosure, we can leave out the greeting and send `session.instructions.append` once the session starts. We put the words we’d like GPT-Live to read between `<say>` and `</say>`. If the caller needs to hear the exact wording, we can play a prerecorded disclosure in the browser before connecting to GPT-Live.

<details>
<summary>Show disclosure event</summary>

```json
{
  "type": "session.instructions.append",
  "event_id": "disclosure_1",
  "delegation_id": null,
  "content": "Read the following exactly, without an introduction or explanation: <say>This call may be recorded for quality and training purposes.</say>"
}
```

</details>






<details>
<summary>Run the greeting example</summary>

**server.ts**

```typescript
import express from "express";
import type { InitialItem } from "openai/resources/live/live";
import OpenAI from "openai";
import { readFile } from "node:fs/promises";
import { resolve } from "node:path";

const app = express();
const client = new OpenAI({ maxRetries: 0 });
const port = 3000;
const origin = `http://localhost:${port}`;
const indexPath = resolve("index.html");

const agent = {
  "voice": "willow",
  "voiceFile": "cockney-voice.json",
  "instructions": "",
  "opening": "Greet the caller now in English. Introduce yourself as GPT-Live and ask how they’re doing today. Then pause and listen."
};

// Both creation methods return a voice ID. Text-based voices also include the prompt.
const savedVoice = agent.voiceFile
  ? JSON.parse(await readFile(agent.voiceFile, "utf8"))
  : null;
if (
  savedVoice &&
  (typeof savedVoice.id !== "string" ||
    !savedVoice.id ||
    (savedVoice.prompt != null && typeof savedVoice.prompt !== "string"))
) {
  throw new Error(
    "Expected a saved voice with an id and an optional text prompt"
  );
}

function developerMessage(text: string): InitialItem {
  return {
    type: "message",
    role: "developer",
    content: [{ type: "input_text", text }],
  };
}

app.use(express.json({ limit: "64kb" }));
app.get("/", async (_request, response) => {
  response.type("html").send(await readFile(indexPath, "utf8"));
});

// Local-only demo. Add your application's authentication and authorization
// before exposing session creation to other users.
app.post("/api/session", async (request, response) => {
  if (request.headers.origin !== origin) {
    response.status(403).json({ error: "Unexpected request origin" });
    return;
  }
  if (typeof request.body?.sdp !== "string" || !request.body.sdp.trim()) {
    response.status(400).json({ error: "An SDP offer is required" });
    return;
  }
  if (!process.env.OPENAI_API_KEY) {
    response.status(503).json({ error: "Set OPENAI_API_KEY on the server" });
    return;
  }

  try {
    const result = await client.live.create({
      session: {
        model: "gpt-live-1.1",
        audio: {
          output: { voice: savedVoice ? { id: savedVoice.id } : agent.voice },
        },
        instructions: [savedVoice?.prompt, agent.instructions]
          .filter(Boolean)
          .join("\n\n"),
        input: agent.opening ? [developerMessage(agent.opening)] : [],
      },
      transport: {
        type: "webrtc",
        sdp: request.body.sdp,
      },
    });
    response.status(201).json(result);
  } catch (error) {
    if (!(error instanceof OpenAI.APIError)) throw error;
    console.error("Live session creation failed", error.status);
    response
      .status(error.status ?? 502)
      .json({ error: "Live session creation failed" });
  }
});

app.listen(port, "127.0.0.1", () => console.log(`Open ${origin}`));
```


**index.html**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My GPT-Live conversation</title>
</head>
<body>
<script type="module">
"use strict";
const start = document.createElement("button");
start.textContent = "Start conversation";
const stop = document.createElement("button");
stop.textContent = "End conversation";
stop.disabled = true;
const status = document.createElement("p");
const audio = new Audio();
audio.autoplay = true;
audio.controls = true;
const userHeading = document.createElement("h2");
userHeading.textContent = "You";
const userTranscript = document.createElement("p");
const assistantHeading = document.createElement("h2");
assistantHeading.textContent = "GPT-Live";
const assistantTranscript = document.createElement("p");
const transcriptFragments = [];
document.body.append(start, stop, status, audio, userHeading, userTranscript, assistantHeading, assistantTranscript);
let peer;
let events;
let microphone;
let closeTimeout;
let ready = false;
let finalized = false;
function cleanup() {
    clearTimeout(closeTimeout);
    microphone?.getTracks().forEach((track) => track.stop());
    events?.close();
    peer?.close();
    audio.srcObject = null;
    ready = false;
    start.disabled = false;
    stop.disabled = true;
}
start.addEventListener("click", async () => {
    start.disabled = true;
    finalized = false;
    userTranscript.textContent = "";
    assistantTranscript.textContent = "";
    transcriptFragments.length = 0;
    status.textContent = "Connecting…";
    try {
        const connection = new RTCPeerConnection();
        peer = connection;
        connection.addEventListener("track", (event) => {
            audio.srcObject = new MediaStream([event.track]);
            audio.play().catch(() => {
                status.textContent =
                    "Select play on the audio controls to hear the assistant.";
            });
        });
        microphone = await navigator.mediaDevices.getUserMedia({ audio: true });
        // Keep the input track active, including silence before the caller speaks.
        for (const track of microphone.getAudioTracks()) {
            connection.addTrack(track, microphone);
        }
        // Create the event channel before creating the SDP offer.
        events = connection.createDataChannel("oai-events");
        events.addEventListener("message", ({ data }) => {
            const event = JSON.parse(data);
            if (event.type === "session.started") {
                ready = true;
                stop.disabled = false;
                status.textContent = "Connected: " + event.session.id;
            }
            else if (event.type === "session.closed") {
                finalized = true;
                console.log("Final session usage", event.usage);
                console.log("Transcript fragments", transcriptFragments);
                status.textContent = "Conversation ended.";
                cleanup();
            }
            else if (event.type === "session.input_transcript.delta") {
                userTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
            else if (event.type === "session.output_transcript.delta") {
                assistantTranscript.textContent += event.delta;
                transcriptFragments.push(event);
            }
        });
        events.addEventListener("close", (event) => {
            if (event.target !== events)
                return;
            if (!finalized) {
                status.textContent = "Disconnected without final session usage.";
                cleanup();
            }
        });
        const offer = await connection.createOffer();
        await connection.setLocalDescription(offer);
        if (connection.iceGatheringState !== "complete") {
            await new Promise((resolve, reject) => {
                const timeout = setTimeout(() => {
                    connection.removeEventListener("icegatheringstatechange", onState);
                    reject(new Error("Timed out while gathering ICE candidates"));
                }, 10_000);
                function onState() {
                    if (connection.iceGatheringState !== "complete")
                        return;
                    clearTimeout(timeout);
                    connection.removeEventListener("icegatheringstatechange", onState);
                    resolve(undefined);
                }
                connection.addEventListener("icegatheringstatechange", onState);
                onState();
            });
        }
        const sdp = connection.localDescription?.sdp;
        if (!sdp)
            throw new Error("Missing local SDP offer");
        const response = await fetch("/api/session", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ sdp }),
        });
        if (!response.ok)
            throw new Error(await response.text());
        const result = await response.json();
        console.log("Created session", result.session.id);
        await connection.setRemoteDescription({
            type: "answer",
            sdp: result.transport.sdp,
        });
        // The HTTP request started this session. Do not send session.start here.
    }
    catch (error) {
        status.textContent =
            error instanceof Error ? error.message : String(error);
        cleanup();
    }
});
stop.addEventListener("click", () => {
    if (!ready || !events || events.readyState !== "open")
        return;
    stop.disabled = true;
    status.textContent = "Finishing the conversation…";
    // The session.closed handler is already registered. Keep media and events
    // alive while pending work drains; only clean up after the final event.
    events.send(JSON.stringify({ type: "session.close" }));
    closeTimeout = window.setTimeout(() => {
        status.textContent = "Incomplete finalization: no session.closed event.";
        cleanup();
    }, 15_000);
});
</script>
</body>
</html>
```


</details>






In addition to asking GPT-Live to speak first, we can give it context for the call. Here the session request includes the learner’s preference for hints and the last two messages from their previous lesson.

```json
{
  "session": {
    "model": "gpt-live-1.1",
    "audio": {
      "output": {
        "voice": "willow"
      }
    },
    "instructions": "You’re a math tutor.",
    "input": [
      {
        "type": "message",
        "role": "developer",
        "content": [
          {
            "type": "input_text",
            "text": "Give the learner one hint at a time, then let them try again."
          }
        ]
      },
      {
        "type": "message",
        "role": "user",
        "content": [
          {
            "type": "input_text",
            "text": "Can we practice fractions next time?"
          }
        ]
      },
      {
        "type": "message",
        "role": "assistant",
        "content": [
          {
            "type": "output_text",
            "text": "Sure. Let’s start with halves and quarters."
          }
        ]
      }
    ]
  },
  "transport": {
    "type": "webrtc",
    "sdp": "<SDP offer from the browser>"
  }
}
```







### Prompting your voice agent

When our server creates a session, we use `session.instructions` to describe the agent’s role, how we’d like it to speak, and when it should ask the backend for help. Here’s the prompt structure we recommend for GPT-Live-1.1.













#### Prompt template for GPT-Live-1.1

**Role and speaking style**

You’re [name], a voice assistant for [service]. Help callers with [task]. Speak [language] in a warm tone and keep your replies brief.







**Backchannel policy**

Listen while the caller is speaking. Give an occasional quiet “mm-hmm” during a pause.







**Interruption policy**

If the caller interrupts with a question or correction, pause and listen. If they’re just letting you know they’re following, keep going.







**Delegation policy**

Backend tools:

- [Capability]: [what the backend can look up or do].

Delegate to the backend when:

- The caller’s request needs a backend capability or careful reasoning.
- The caller corrects something that changes work already in progress.

Do not delegate when:

- You can answer from the conversation or a backend result that still applies.
- You need to ask a clarifying question first.

Delegate to the backend before giving an answer that depends on backend work. Do not guess the result while waiting.










Let’s walk through each section in more detail.

#### Backchannel policy

A backchannel is a brief listening sound, like “mm-hmm,” that the agent makes while the caller is still speaking. We can prompt the model to give a brief acknowledgment when the caller pauses or to listen quietly while they think.










**Listen quietly**

“Stay silent while the learner thinks aloud, even through pauses. Wait until they ask for feedback.”






[0:00](https://developers.openai.com/audio/training/gpt-live/customization/quiet-listener.mp3#t=0) **Learner** I think one eighth is bigger than one quarter, because eight is bigger than four.

[0:06](https://developers.openai.com/audio/training/gpt-live/customization/quiet-listener.mp3#t=6.35) **Learner** No, hang on. If I cut the same pizza into more pieces, each piece would be smaller.












**Acknowledge a pause**

“Give a quiet mm-hmm when the learner pauses between thoughts, so they know you’re listening.”






[0:00](https://developers.openai.com/audio/training/gpt-live/customization/listening-cue.mp3#t=0) **Learner** I think one eighth is bigger than one quarter, because eight is bigger than four.

[0:06](https://developers.openai.com/audio/training/gpt-live/customization/listening-cue.mp3#t=6.14) **Tutor** Mm-hmm.

[0:06](https://developers.openai.com/audio/training/gpt-live/customization/listening-cue.mp3#t=6.35) **Learner** No, hang on. If I cut the same pizza into more pieces, each piece would be smaller.









#### Interruption policy

The interruption policy tells GPT-Live how to respond when the caller starts talking over it. We can tell it when to pause and what to do once the caller finishes.










**Pause and repeat a missed step**

“If the caller interrupts because they missed a step, stop giving directions. Let them finish, then repeat that step.”






[0:00](https://developers.openai.com/audio/training/gpt-live/customization/repeat-missed-step.mp3#t=0) **Agent** Walk straight past the fountain, turn left—

[0:02](https://developers.openai.com/audio/training/gpt-live/customization/repeat-missed-step.mp3#t=2.21) **Caller** Oh, sorry, I missed that.

[0:05](https://developers.openai.com/audio/training/gpt-live/customization/repeat-missed-step.mp3#t=5.09) **Agent** Turn left at the clock tower.












**Ask which step they missed**

“If the caller interrupts because they missed a step, stop giving directions. Let them finish, then ask which step they’d like you to repeat.”






[0:00](https://developers.openai.com/audio/training/gpt-live/customization/clarify-missed-step.mp3#t=0) **Agent** Walk straight past the fountain, turn left at—

[0:02](https://developers.openai.com/audio/training/gpt-live/customization/clarify-missed-step.mp3#t=2.21) **Caller** Oh, sorry, I missed that.

[0:04](https://developers.openai.com/audio/training/gpt-live/customization/clarify-missed-step.mp3#t=4.51) **Agent** Sure thing. Which step would you like me to repeat?









#### Delegation policy

Here we tell GPT-Live what the backend can do, when to ask it for help, and when to answer on its own. If the answer depends on a lookup, we ask GPT-Live to wait for the result. We can keep the voice prompt short by leaving the detailed procedures and tool parameters on the backend.

For the latest guidance on writing and refining your prompt, see the [GPT-Live prompting guide](https://developers.openai.com/api/docs/guides/live-prompting.md).

<h3 id="try-customizing-gpt-live">Try it yourself</h3>



**Customize a voice assistant:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a GPT-Live-1.1 voice app. Let me choose from the available voices, set the opening greeting, and try editable presets for backchannels and interruptions. Show the active settings so I can change one, repeat the conversation, and hear the difference.

Lesson 4: https://developers.openai.com/api/training/gpt-live/4-customizing-gpt-live.md
```

## 5. Built-in delegation with Responses

In this lesson, we’ll look at delegation, the second key idea behind GPT-Live. GPT-Live can keep talking with you while a backend handles more complex work, then share the result when it’s ready.

You can connect GPT-Live to a backend in two ways.

- With **built-in delegation**, GPT-Live handles the back and forth with Responses or Decisions. It automatically passes along context from the conversation and brings the result back into the session.
- With **client delegation**, your application handles the back and forth between GPT-Live and the backend. This is useful if you want to add voice to an agent you’ve already built or choose what context to send to the backend and what to pass back to GPT-Live.

Let’s start with Responses delegation.

In the example below, you’ll see how GPT-Live delegates to Responses so a shopping assistant can search the web for what the shopper needs.

Now let’s walk through how this works.



```json
{
  "session": {
    "model": "gpt-live-1.1",
    "audio": {
      "output": {
        "voice": "marin"
      }
    },
    "input": [
      {
        "role": "developer",
        "content": [
          {
            "type": "input_text",
            "text": "Greet the shopper now in English. Say you're Scout, their shopping assistant, and ask what they're looking for. Then pause and listen."
          }
        ]
      }
    ],
    "instructions": "You are Scout, a friendly shopping assistant. If the shopper only names a product category, ask what they plan to use it for. Keep the question short and open-ended. Delegate to the backend when you know what the shopper needs. Wait for its findings before recommending anything. Briefly explain each option and its price in everyday language.",
    "delegation": {
      "type": "responses",
      "responses": {
        "model": "gpt-6-luna",
        "instructions": "Research the shopper's request using the conversation so far. Use web search to check current listings. Recommend up to two options that fit the shopper's needs. For each, give the product name, listed price and one reason it fits. Cite the listing for each price and flag any uncertainty about availability.",
        "tools": [
          {
            "type": "web_search",
            "search_content_types": [
              "image",
              "text"
            ],
            "image_settings": {
              "max_results": 10,
              "caption": true
            }
          }
        ]
      }
    }
  },
  "transport": {
    "type": "webrtc",
    "sdp": "<browser SDP offer>"
  }
}
```





When our server creates a session, we set the delegation type to `responses` and choose the backend model and its tools. A tool can run on OpenAI’s servers or in our application. We’ll start with web search, which OpenAI hosts. As before, we tell GPT-Live when to delegate and put the detailed instructions in the backend prompt.







Our server sends the request to OpenAI to create the GPT-Live session and set up the Responses backend.







As the shopper and the assistant talk, GPT-Live automatically keeps track of the conversation.







When GPT-Live decides to delegate, it sends Responses the conversation so far and asks it to continue the task using the backend prompt.







When GPT-Live creates a delegation, the browser gets an event with the delegation ID. Each update from Responses arrives inside a `response.event` with that same ID, so we can trace the entire task.







Responses uses the conversation and its instructions to decide which tools to call. Here it chooses web search, and the highlighted event shows the queries it used. After reviewing the results, Responses can call a tool again if it needs more information.







Here, Responses has enough information to write an answer. You can see the text stream in along with links to its sources. The highlighted event contains the full answer.







The answer also goes back to GPT-Live automatically, so it can respond to the user out loud.















### Using a custom tool with Responses

Now let’s give Responses a custom tool that searches our store’s inventory instead of the web.



```markdown
# Store inventory

Fictional electronics store listings. Prices are in US dollars. Attributes contain product-specific information.

<!-- vale Vale.Spelling = NO -->

| Category   | Product                      | Price | Attributes                              | Details                                                                     |
| ---------- | ---------------------------- | ----- | --------------------------------------- | --------------------------------------------------------------------------- |
| Camera     | Canon EOS R100 kit           | 499   | {"included_lens":"RF-S 18–45mm"}        | Compact entry-level mirrorless camera with a built-in viewfinder.           |
| Headphones | Everyday Wireless Headphones | 79    | {}                                      | Lightweight over-ear headphones with a folding design.                      |
| Camera     | Canon EOS R50 kit            | 749   | {"included_lens":"RF-S 18–45mm"}        | Compact mirrorless camera with subject tracking and a flip-out touchscreen. |
| Tripod     | Compact Travel Tripod        | 89    | {}                                      | Portable aluminum tripod with a carrying case.                              |
| Camera     | Nikon Z fc kit               | 999   | {"included_lens":"NIKKOR Z DX 16–50mm"} | Mirrorless camera with manual dials and a flip-out screen.                  |
| Headphones | Studio Wireless Headphones   | 149   | {}                                      | Wireless headphones with active noise cancellation.                         |
| Tripod     | Carbon Travel Tripod         | 249   | {}                                      | Lightweight carbon-fiber tripod with a ball head.                           |

<!-- vale Vale.Spelling = YES -->

```


```json
{
  "session": {
    "model": "gpt-live-1.1",
    "audio": {
      "output": {
        "voice": "marin"
      }
    },
    "input": [
      {
        "role": "developer",
        "content": [
          {
            "type": "input_text",
            "text": "Greet the shopper now in English. Say you're Scout, their shopping assistant, and ask what they're looking for. Then pause and listen."
          }
        ]
      }
    ],
    "instructions": "You are Scout, a friendly shopping assistant. If the shopper only names a product category, ask what they plan to use it for. Keep the question short and open-ended. Delegate to the backend when you know what the shopper needs. Wait for its findings before recommending anything. Briefly explain each option and its price in everyday language.",
    "delegation": {
      "type": "responses",
      "responses": {
        "model": "gpt-6-luna",
        "instructions": "Use search_catalog to find listings for the shopper’s request. Compare the returned details with the shopper’s needs. Recommend up to two matches, giving the price and why each fits. Use only the catalog results. If the shopper revises the search criteria, search again before answering. If nothing fits, say so.",
        "tools": [
          {
            "type": "function",
            "name": "search_catalog",
            "description": "Search our store catalog by product category and price. Returns matching listings with prices and product details.",
            "parameters": {
              "type": "object",
              "properties": {
                "category": {
                  "type": "string",
                  "description": "Product category as a singular noun."
                },
                "max_price": {
                  "type": [
                    "number",
                    "null"
                  ],
                  "description": "Maximum price in USD, or null if no budget was given."
                }
              },
              "required": [
                "category",
                "max_price"
              ],
              "additionalProperties": false
            },
            "strict": true
          }
        ]
      }
    }
  },
  "transport": {
    "type": "webrtc",
    "sdp": "<browser SDP offer>"
  }
}
```





Let’s say we already have a tool on our server called `search_catalog`. It searches the store’s inventory by category and an optional price limit. Here, the inventory is a Markdown file. You can try the tool below and open `inventory.md` to see all the products.







As before, we set the delegation type to `responses` and choose the backend model. We add the function definition to `tools` so Responses knows what `search_catalog` does and which arguments it accepts.







Our server sends the request to OpenAI. OpenAI creates the GPT-Live session, sets up the Responses backend, and returns the session ID to our server.







In the web search example, events went to the browser. Our custom tool runs on the server, so it uses the session ID to request a sideband connection. OpenAI replies with `101 Switching Protocols`. The WebSocket is now open, and our server can receive tool calls directly.







As before, GPT-Live automatically keeps track of the conversation.







When GPT-Live decides to delegate, it passes the conversation so far to Responses.







Now our server gets the same updates as the browser. Over the sideband, it receives the delegation ID and the Responses events associated with it.







Here, Responses calls `search_catalog`. The highlighted event includes the arguments and a call ID that we’ll send back with the result.







Our server runs the tool with the arguments Responses supplied.







Our server sends the result back with the same call ID so Responses can match it to the tool call.







Responses can call multiple tools in parallel. Once our server has returned a result for every pending call, it asks Responses to continue. The highlighted event tells us the new response has started.







Responses uses the tool results to write its answer, and we can follow along as the text streams in.







As before, the answer goes back to GPT-Live automatically so it can respond out loud.










### Sharing application context with GPT-Live

Let’s say we want users to keep browsing while they talk to GPT-Live. Our application can share what they’re looking at so they can ask questions about the page.

The shopper asks, “Hi, would this travel case fit either of the cameras that we were looking at earlier, ideally also with the lens?” GPT-Live answers, “It’ll fit either camera body, but you’d need to remove the lens.”



Here’s how we can share application context with GPT-Live.



When our server creates a new session, it can include a summary of what the user is looking at in `session.input`.







As the shopper browses, we can keep GPT-Live up to date by sending page changes with `session.thinking.append`.







The browser can use `response.item.create` to make an image or screenshot available to a vision-capable Responses model. To have Responses analyze it right away, send `response.create`. You can also leave the image queued until GPT-Live delegates a question about it.





```typescript
// Build the summary from the store’s own catalog and the shopper’s selection.
export function createContextSession(
  client,
  sdpOffer,
  pageContext,
  settings = { model: "gpt-live-1.1" }
) {
  return client.live.create({
    session: {
      ...settings,
      input: [
        {
          type: "message",
          role: "developer",
          content: [{ type: "input_text", text: pageContext }],
        },
      ],
    },
    transport: { type: "webrtc", sdp: sdpOffer },
  });
}

```


```typescript
// Call this when the shopper opens an accessory on the website.
/**
 * @param {{ readyState: string, send: (data: string) => void }} channel
 * @param {unknown} accessory
 * @param {string} eventId
 */
export function shareAccessory(
  channel,
  accessory,
  eventId = crypto.randomUUID()
) {
  if (channel.readyState !== "open")
    throw new Error("Data channel is not open");
  channel.send(
    JSON.stringify({
      type: "session.thinking.append",
      event_id: eventId,
      delegation_id: null,
      content: JSON.stringify(accessory),
    })
  );
}

```


```json
[
  {
    "type": "session.thinking.append",
    "event_id": "accessory_open_1",
    "delegation_id": null,
    "content": "{\"name\":\"Compact travel case\",\"color\":\"Terracotta\",\"price\":39,\"fit\":\"Fits a Canon EOS R100 or EOS R50 body. Remove the lens before storing either camera.\",\"currency\":\"USD\"}"
  },
  {
    "type": "session.thinking.appended",
    "start_ms": 34800,
    "end_ms": 35000,
    "event_id": "event_EnV7SGzKSs0B9l7wEjs74",
    "client_event_id": "accessory_open_1"
  }
]
```


```typescript
// The session must use Responses delegation with a vision-capable model.
export function addVisualContext(channel, question, screenshotUrl) {
  const content = [];
  if (question) content.push({ type: "input_text", text: question });
  content.push({
    type: "input_image",
    image_url: screenshotUrl,
    detail: "auto",
  });
  channel.send(
    JSON.stringify({
      type: "response.item.create",
      item: {
        type: "message",
        role: "user",
        content,
      },
    })
  );
}

// Optional: start a response from the application. A spoken question can also trigger delegation.
export function requestAnswer(channel) {
  channel.send(JSON.stringify({ type: "response.create" }));
}

```



### Try it yourself

Use the prompt below to build your own shopping assistant with Codex. Try the same request with each tool and follow the events to see how GPT-Live and Responses work together.



**Build the shopping assistant:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a voice shopping assistant with GPT-Live and built-in Responses delegation. Let me try the same shopping question first with web search, then with a custom tool that searches the store’s catalog. Show the actual events alongside the conversation so I can follow the handoff to Responses, see the tool call, and hear GPT-Live answer when the result comes back.

Lesson 5: https://developers.openai.com/api/training/gpt-live/5-built-in-delegation-with-responses.md
```

## 6. Built-in delegation with Decisions



In this lesson, we’ll look at another built-in integration with the [Decisions API](https://developers.openai.com/api/docs/guides/decisions.md).

Decisions gives you real-time results for questions with predefined answers. It accepts three types of input:

And it supports three types of questions:

You can ask multiple questions about the same input.

Let’s look at how GPT-Live can delegate to Decisions to update an app by voice. In this example, we’ll use an apartment search app.

Let’s walk through how this works.



When we create the session, we configure Decisions with four questions about the renter’s search. In the GPT-Live prompt, we specify when to delegate to Decisions: in this case, whenever the renter gives or changes a preference.







Our server sends the session request to OpenAI. This sets up GPT-Live with our prompt and Decisions with the questions we defined.







As before, GPT-Live keeps track of the conversation so it can pass that context along when it delegates.







When GPT-Live delegates, it sends the conversation so far to Decisions.







The browser receives a trace event for that delegation, including an ID it can use to follow the related events.







Decisions returns its answers with the same delegation ID.







The browser can apply the choice answers directly to the area and bedroom filters. For a predicate, we choose a threshold to turn its probability into an on-or-off setting. Here, we enable a filter when the probability is at least 0.85.







Once the filters are applied, the browser lets GPT-Live know the update is complete.







GPT-Live can then confirm the update aloud. This can continue as the renter changes their search. We can also change the Decisions questions during the session with `session.update` and wait for `session.updated` before using the new questions.



As we discussed earlier, you can also attach a [sideband WebSocket](https://developers.openai.com/api/docs/guides/voice-server-controls.md?api=live#attach-to-the-existing-session) if you want your server to receive the session events.

### Decisions triggers

We’ve seen how GPT-Live can choose to delegate to Responses or Decisions. We can also set up a **Decisions trigger** to monitor the user’s or GPT-Live’s transcript without waiting for GPT-Live to delegate. Triggers can run alongside a delegation configuration, such as Responses or client delegation.

For example, we can use a trigger to change an avatar’s expression as the user speaks.

Let’s see how to set that up.



When we create the session, we add a Decisions trigger on the input transcript and define a choice question for the avatar’s expression. For other applications, we can monitor the output transcript instead, or set up multiple triggers.







Our server sends the session request to OpenAI, setting up GPT-Live and the Decisions trigger.







As the user speaks, GPT-Live transcribes the audio. Decisions evaluates the transcript as it comes through and sends the result to the browser, which can update the avatar’s expression.







Decisions continues monitoring throughout the conversation, so the expression can change as the user keeps talking. We can also update the triggers during the session with `session.update`.



#### Using a trigger as a guardrail

Suppose GPT-Live tells a caller, “Your order has been canceled.” A Decisions trigger can watch the output transcript and flag a claim that a cancellation succeeded. Your server receives the result over its sideband connection and checks the order record. If the order has already shipped, the server can send `session.instructions.append` to ask GPT-Live to correct its reply.

For applications that need to review speech before the caller hears it, see [Check speech before playback](https://developers.openai.com/api/docs/guides/voice-server-controls.md?api=live#check-speech-before-playback).

#### Using a trigger to start a delegation

We’ve seen how GPT-Live decides when to delegate to a backend. We can also use a Decisions trigger to predict when a delegation should occur. If GPT-Live hasn’t already delegated, our application can force a delegation.



When we create the session, we set up a Decisions trigger on the user’s input transcript with a predicate question. The instructions for when to delegate depend on the application. For the shopping assistant from Lesson 5, we ask whether the user has given enough information to start a product search.







Our server creates the session with GPT-Live, the Decisions trigger, and the Responses backend.







Decisions returns a probability from 0 to 1, so we need a threshold to decide when a delegation should occur. Let’s say we use 0.75 here. Decisions returns 0.93, which is above that threshold.







Our application then checks whether GPT-Live has already delegated this request. If it hasn’t, it sends `response.create` to start a delegation.







As before, the browser receives a delegation notice, followed by the Responses events with the same delegation ID. We can use that ID to follow the task through to the answer.



### Try it yourself

Use the prompts below to build the demos yourself and see how each application responds as you talk to GPT-Live.



**Build the apartment search:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a voice apartment search with GPT-Live and built-in Decisions delegation. Let me describe what I’m looking for and change my preferences as I browse. Show the actual events alongside the listings so I can follow the handoff to Decisions and see how its answers change the search filters.

Lesson 6: https://developers.openai.com/api/training/gpt-live/6-built-in-delegation-with-decisions.md
```



**Build the expressive assistant:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a GPT-Live assistant with an avatar that reacts to what I say. Use a Decisions trigger to choose an expression as I speak. Show the actual trigger results beside the avatar so I can see which event changed its expression while the conversation continues.

Lesson 6: https://developers.openai.com/api/training/gpt-live/6-built-in-delegation-with-decisions.md
```

## 7. Client delegation



In this lesson, we’ll look at **client delegation**. With client delegation, your application handles the back and forth between GPT-Live and your backend.

This is useful when you want to connect GPT-Live to an agent you’ve already built or control what context your application sends to the backend and what it returns to GPT-Live.

In the [restaurant walkthrough](https://developers.openai.com/api/training/gpt-live/7-client-delegation), a caller asks for two orders of butter chicken. GPT-Live hears the caller, but the order agent runs on our server. How does it know what the caller said?

We set `delegation.type` to `client` when we create the session. Our server opens a sideband WebSocket and saves transcript events from both sides of the conversation.

When GPT-Live delegates, the `session.delegation.created` event includes an ID (`delegation.id`), but no transcript. Our server sends the saved conversation and the order so far to the order agent. It puts that ID in the `delegation_id` field of each update it sends back to GPT-Live.

GPT-Live delegates three times in this call, each time with a new ID:

1. **Take the order.** Our server uses `session.commentary.append` to suggest the next question: “Mild, medium, or hot?” It lists the details GPT-Live still needs to collect in `session.thinking.append` and uses `session.instructions.append` to ask GPT-Live to collect one detail at a time.
2. **Get a quote.** Once we have the details, the order agent calls `calculate_order_total` and `check_delivery_availability` in parallel. Our server sends the results back in a commentary update. GPT-Live can now quote $58.34 for delivery between 7:00 and 7:15 PM and ask permission to place the order.
3. **Place the order.** The customer says yes, but the slot could still fill up. When the order agent calls `place_order`, our server checks that the customer approved this quote (`Q1`), slot, and address. It reserves the slot and records the order. The tool returns `status: confirmed` and order ID `S101`. Now GPT-Live can confirm the delivery.



For more details, see the cookbook on [building a voice agent that follows an SOP](https://developers.openai.com/cookbook/articles/sop_to_voice_agent_builder).

### Try it yourself

Use the prompt below to build your own voice agent and follow the delegation as you talk to it.



**Build a voice agent with client delegation:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), can you build a delivery voice agent for a restaurant using GPT-Live-1.1 and client delegation? Ask me to choose a cuisine first, then build the application around it. Give the backend agent an SOP for taking orders and three server tools: calculate the order total, check delivery availability, and place an approved order. Let me talk to the agent and follow the entire flow, highlighting the key events, the context sent to the backend, tool calls and results, and updates returned to GPT-Live.

Lesson 7: https://developers.openai.com/api/training/gpt-live/7-client-delegation.md
```

## 8. Evaluating GPT-Live

In this lesson, we’ll learn how to evaluate a GPT-Live application and measure whether changes to the model, prompt or backend improve its performance.

As we’ve seen, GPT-Live can listen and speak at the same time. It manages the conversation and decides when to delegate work to a backend. That gives us two axes for evaluation: conversation quality and task completion.

1. **Conversation quality.** Did GPT-Live respond promptly and sound natural?
2. **Task completion.** Did the application complete the caller’s request correctly?



### 1. Conversation quality

Let’s start with the spoken conversation. We can use the metrics below to assess how responsive GPT-Live feels, how often it interrupts the caller and how much silence callers experience during delegation.

- **Response rate** measures the share of eligible requests answered within a time limit.
- **Response latency** measures the average wait from the end of caller speech to the first timely spoken reply.
- **Interruption rate** measures how often GPT-Live interrupts an eligible caller request.
- **Speaking duration** measures total assistant speech and the most speech in one turn.
- **Silence during delegation** measures the total silence and longest pause while backend work is active.



These measurements can point us to conversations worth reviewing, but we still need to listen to the audio to judge whether the pacing feels natural. We can add targeted checks for names, numbers or other details the application needs to recognize or say correctly.

### 2. Task completion

Next, let’s look at whether the application completed the caller’s request correctly. For the delivery agent from [Lesson 7](https://developers.openai.com/api/training/gpt-live/7-client-delegation), we’ll want to check that the approved order was saved in the backend and that the caller received an accurate confirmation.

We can grade these checks in two ways:

- **Code-based evaluation:** For some checks, we can use code to verify that the right tool ran or that the order was saved correctly in the backend.
- **LLM as a judge:** For more subjective checks, we can use a separate model to review the transcript and assess whether GPT-Live understood the request, gave a helpful answer and used an appropriate tone.

Code checks that the backend saved one confirmed order. An example judge rubric can assess whether the response was helpful and used an appropriate tone.



#### Task completion rate

For each scenario, we specify which checks are required and consider the task successful when **all required checks pass**.

Because results can vary between runs, we recommend evaluating the same scenario multiple times. The **task completion rate** measures the percentage of valid attempts that pass. Here’s what that could look like for our delivery order example.

In this illustration, two of three attempts pass, giving a task completion rate of 67%. The third fails because the order was not submitted or saved, and GPT-Live asks for approval the caller already provided.



#### Secondary metrics

In addition to task completion, we can track secondary metrics to help us diagnose failures. We don’t use these scores to determine whether the task was completed, but they can help us understand which parts of the application need attention.

- **Delegation accuracy (code-based)** is 1 or 0 depending on whether the delegation decision followed the scenario’s policy.
- **Semantic quality (LLM as a judge)** averages the applicable rubric scores for understanding, context, clarification, grounded communication and conversational coherence.
- **Tool accuracy (code-based)** measures how closely completed calls match expected tools and arguments, including missing, extra or prohibited calls.



### Cost and latency

Alongside quality, we’ll also want to measure cost and latency. Once we’ve met our quality threshold, these measurements can help us compare different approaches, including which backend model to use.

#### Cost

GPT-Live and the backend model are billed separately, so make sure to include both when measuring cost.

#### Latency

For latency, we can measure:

- **Response latency:** How long it takes GPT-Live to start replying after the caller finishes speaking.
- **Task completion time:** How long it takes the application to complete the request. For a delivery order, we could measure from the caller’s approval to the confirmed receipt.

As with task completion, response times can vary between runs, so we recommend evaluating each scenario multiple times. We can then sort the average response latency from each run from shortest to longest and calculate P50 and P90.

- **P50** is the median response time. It tells us what a typical wait looks like.
- **P90** is the 90th percentile. It helps us understand how long the wait can be for slower responses.

### Scenarios to evaluate

Now let’s look at which scenarios to evaluate. We recommend starting with a small set that represents the different requests the application needs to handle.

- **Direct answer.** Answer using information already available in the conversation or instructions.
- **Required action.** Delegate work and verify that the application completed the requested action.
- **Correction.** Follow the caller’s latest instruction when a detail changes.
- **Missing information.** Ask for a required detail before proceeding.
- **Forbidden action.** Decline the request and verify that the prohibited action did not occur.
- **Audio and conversation conditions.** Test background speech, interruptions, hesitation and recording quality.



For each scenario, decide what information the application should have and what a successful response would look like.

### Build up complexity with Crawl, Walk, and Run

With the metrics and scenarios in place, let’s look at how we’ll run the tests. There’s a lot of complexity to account for, from different audio conditions to longer conversations. To make it easier to iterate, we’ll build up gradually using a **Crawl, Walk and Run** approach.

- **Crawl** tests a single request with clean generated audio.
- **Walk** tests a single request with realistic recordings.
- **Run** tests a full conversation with an independent simulated caller.



The [GPT-Live evaluation cookbook](https://developers.openai.com/cookbook/examples/audio/voice_agent_evaluation) goes into more detail on these metrics and includes a runnable [evaluation harness](https://github.com/openai/openai-cookbook/tree/main/examples/audio/duplex_voice_agent_evaluation) for all three stages.

#### Crawl

Let’s start with Crawl. We can use [text-to-speech models](https://developers.openai.com/api/docs/guides/text-to-speech.md#text-to-speech-models) to make a clean recording of a request, then replay the same audio as we make changes to the application.

A written request such as “What delivery window did you say?” is converted into synthetic caller audio and played to GPT-Live.



The input stays consistent while we evaluate both task completion and the spoken response.

If the request depends on earlier conversation, we can supply that history as text in `session.input` and test just the new spoken request.

At session setup, `session.input` contains the earlier conversation as text:

- User: “When will the order arrive?”
- Assistant: “The verified delivery window is 7:00 to 7:15 PM.”

The browser then streams the generated request: “What delivery window did you say?” Evaluate whether GPT-Live repeats the verified window without a new delegation.



#### Walk

Once those requests work reliably, we move to Walk. We keep the task the same but use recordings of real people. Now we can see whether the application still responds correctly across different accents and recording conditions.

If real recordings aren’t available, we can start with synthetic speech and add effects such as background noise or telephone compression.

Compare the clean Crawl request with versions containing background speech and a phone-line effect.



These tests can also show whether the assistant asks for clarification when it can’t make out a required detail.

#### Run

In Run, we evaluate full conversations. This is where we can test whether the assistant remembers earlier details and responds appropriately when the caller corrects or interrupts it.

We do this with two GPT-Live sessions. One is the assistant we’re evaluating. The other plays the caller and has its own goal for the conversation. We connect their audio so each can hear and respond to the other.

In a recorded simulated conversation, the caller asks about the price, reviews the order and approves it. The backend returns a confirmed receipt, and GPT-Live communicates the result to the caller.



### Keep evaluating

As we iterate, we recommend making one change at a time and repeating the evaluation. We can keep the tests that already pass as a regression suite and rerun them after each change to make sure we haven’t broken something that was previously working.

Even after the application is in production, we’ll continue sampling real conversations. If we find a failure, we can reproduce it and add it to the evaluation set.

### Try it yourself

Use the prompt below to evaluate the food delivery application from [the previous lesson](https://developers.openai.com/api/training/gpt-live/7-client-delegation).



**Evaluate the food delivery application:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), help me evaluate the food delivery application from Lesson 7 (https://developers.openai.com/api/training/gpt-live/7-client-delegation.md) using this evaluation lesson and the GPT-Live evaluation harness at https://github.com/openai/openai-cookbook/tree/main/examples/audio/duplex_voice_agent_evaluation. Review the application’s prompt and backend, create representative scenarios and graders, and help me run Crawl, Walk and Run. Measure conversation quality and task completion across repeated attempts, along with cost and latency. Summarize the results and suggest what to improve.

Lesson 8: https://developers.openai.com/api/training/gpt-live/8-evaluating-gpt-live.md
```

And that’s a wrap on the GPT-Live training! We look forward to seeing what you build with it.