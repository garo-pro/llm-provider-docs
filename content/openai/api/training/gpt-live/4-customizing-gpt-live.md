# GPT-Live

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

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
