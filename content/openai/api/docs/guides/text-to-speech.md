# Text to speech

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

The `tts-1`, `tts-1-hd`, and `gpt-4o-mini-tts` models are deprecated and will
  shut down on **January 6, 2027**. Migrate to `gpt-realtime-2.1-mini` using the
  [Realtime API](https://developers.openai.com/api/docs/guides/realtime.md). This is a change of API workflow:
  `gpt-realtime-2.1-mini` isn't a supported model for `/v1/audio/speech`.
  Existing integrations can use the Speech API workflows shown below until
  shutdown. See the [deprecation
  notice](https://developers.openai.com/api/docs/deprecations.md#2026-10-01-text-to-speech-models).

For new integrations, [generate speech with Realtime](#generate-speech-with-realtime). For existing integrations, the Audio API [`speech`](https://developers.openai.com/api/reference/resources/audio/subresources/speech/methods/create) endpoint supports [GPT-4o mini TTS](https://developers.openai.com/api/docs/models/gpt-4o-mini-tts), `tts-1`, and `tts-1-hd`. [Available voices](#voice-options) depend on the model. You can use the endpoint to:

- Narrate a written blog post
- Produce spoken audio in multiple languages
- Give realtime audio output using streaming

Here's an example of the `alloy` voice:

Our [usage policies](https://openai.com/policies/usage-policies) require you
  to provide a clear disclosure to end users that the TTS voice they are hearing
  is AI-generated and not a human voice.

## Generate speech with Realtime

To turn a short script into speech without a microphone, connect to `gpt-realtime-2.1-mini` over a WebSocket. Set `OPENAI_API_KEY` on your server.




Run `python -m pip install "openai[realtime]"` to install the Python SDK with WebSocket support.







Run `npm install openai ws` to install the Node.js SDK and its WebSocket client. For TypeScript type checking, run `npm install -D @types/node @types/ws`. On Node.js 24 or later, save the example as `speech.mts` and run `node speech.mts`.







Run `gem install openai async-websocket` to install the Ruby SDK with WebSocket support. If you use Bundler, add both gems to your `Gemfile` instead.




Send the script in a `response.create` event. Collect the audio chunks from `response.output_audio.delta` events in order. When `response.done` reports a `completed` status, save the audio as `speech.wav`, a mono, 24 kHz WAV file.

Generate a WAV file with the Realtime API

```typescript
import { writeFile } from "node:fs/promises";
import { OpenAIRealtimeWS } from "openai/realtime/ws";

const connection = new OpenAIRealtimeWS({ model: "gpt-realtime-2.1-mini" });
const chunks: Buffer[] = [];
try {
  await new Promise<void>((resolve, reject) => {
    connection.on("error", reject);
    connection.socket.once("close", () =>
      reject(new Error("Connection closed before response.done"))
    );
    connection.on("response.output_audio.delta", ({ delta }) => {
      chunks.push(Buffer.from(delta, "base64"));
    });
    connection.on("response.done", ({ response }) => {
      if (response.status === "completed") resolve();
      else reject(new Error("The response did not complete."));
    });
    connection.socket.once("open", () => {
      connection.send({
        type: "response.create",
        response: {
          output_modalities: ["audio"],
          audio: { output: { format: { type: "audio/pcm", rate: 24000 } } },
          instructions: "Read the supplied text aloud exactly as written.",
          input: [
            {
              type: "message",
              role: "user",
              content: [
                { type: "input_text", text: "The blue circle is on the left." },
              ],
            },
          ],
        },
      });
    });
  });
} finally {
  connection.close();
}

const pcm = Buffer.concat(chunks);
if (!pcm.length || pcm.length % 2 !== 0)
  throw new Error("Incomplete PCM audio.");
const header = Buffer.alloc(44);
header.write("RIFF");
header.writeUInt32LE(36 + pcm.length, 4);
header.write("WAVEfmt ", 8);
header.writeUInt32LE(16, 16);
header.writeUInt16LE(1, 20); // PCM
header.writeUInt16LE(1, 22); // Mono
header.writeUInt32LE(24000, 24);
header.writeUInt32LE(48000, 28);
header.writeUInt16LE(2, 32);
header.writeUInt16LE(16, 34);
header.write("data", 36);
header.writeUInt32LE(pcm.length, 40);
await writeFile("speech.wav", Buffer.concat([header, pcm]));
```

```python
import base64
import wave

from openai import OpenAI

client = OpenAI()
pcm = bytearray()

with client.realtime.connect(model="gpt-realtime-2.1-mini") as connection:
    connection.response.create(
        response={
            "output_modalities": ["audio"],
            "audio": {"output": {"format": {"type": "audio/pcm", "rate": 24000}}},
            "instructions": "Read the supplied text aloud exactly as written.",
            "input": [
                {
                    "type": "message",
                    "role": "user",
                    "content": [
                        {
                            "type": "input_text",
                            "text": "The blue circle is on the left.",
                        }
                    ],
                }
            ],
        }
    )
    while True:
        event = connection.recv()
        if event.type == "response.output_audio.delta":
            pcm.extend(base64.b64decode(event.delta))
        elif event.type == "error":
            raise RuntimeError(event.error.message)
        elif event.type == "response.done":
            if event.response.status != "completed" or not pcm or len(pcm) % 2:
                raise RuntimeError("The response did not produce complete audio.")
            break

with wave.open("speech.wav", "wb") as output:
    output.setparams((1, 2, 24000, 0, "NONE", "not compressed"))
    output.writeframes(pcm)
```

```go
package main

import (
	"bytes"
	"context"
	"encoding/base64"
	"encoding/binary"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/openai/openai-go/v3"
	"github.com/openai/openai-go/v3/option"
	"github.com/openai/openai-go/v3/realtime"
)

func main() {
	if err := speak(); err != nil {
		log.Fatal(err)
	}
}

func speak() error {
	ctx, cancel := context.WithTimeout(context.Background(), time.Minute)
	defer cancel()
	client := openai.NewClient()
	conn, err := client.Realtime.Connect(ctx, realtime.RealtimeConnectionOptions{},
		option.WithQuery("model", "gpt-realtime-2.1-mini"))
	if err != nil {
		return err
	}
	defer conn.Close()

	request := realtime.ResponseCreateEventParam{
		Response: realtime.RealtimeResponseCreateParams{
			Instructions:     openai.String("Read the supplied text aloud exactly as written."),
			OutputModalities: []string{"audio"},
			Audio: realtime.RealtimeResponseCreateAudioOutputParam{
				Output: realtime.RealtimeResponseCreateAudioOutputOutputParam{
					Format: realtime.RealtimeAudioFormatsUnionParam{
						OfAudioPCM: &realtime.RealtimeAudioFormatsAudioPCMParam{Type: "audio/pcm", Rate: 24000},
					},
				},
			},
		},
	}
	message := realtime.ConversationItemUnionParam{
		OfRealtimeUserMessageItem: &realtime.RealtimeConversationItemUserMessageParam{
			Content: []realtime.RealtimeConversationItemUserMessageContentParam{
				{Type: "input_text", Text: openai.String("The blue circle is on the left.")},
			},
		},
	}
	if err := conn.SendResponseCreate(ctx, request, []realtime.ResponseInput{realtime.ResponseInputItem(message)}); err != nil {
		return err
	}

	var pcm bytes.Buffer
	for {
		event, err := conn.Recv(ctx)
		if err != nil {
			return err
		}
		switch event.Type {
		case "error":
			return fmt.Errorf("Realtime API error: %s", event.OfRealtimeErrorEvent.Error.Message)
		case "response.output_audio.delta":
			chunk, err := base64.StdEncoding.DecodeString(event.OfResponseAudioDeltaEvent.Delta)
			if err != nil {
				return err
			}
			pcm.Write(chunk)
		case "response.done":
			if event.OfResponseDoneEvent.Response.Status != "completed" || pcm.Len() == 0 || pcm.Len()%2 != 0 {
				return fmt.Errorf("the response did not produce complete audio")
			}
			return saveWAV(pcm.Bytes())
		}
	}
}

func saveWAV(pcm []byte) error {
	size := uint32(len(pcm))
	wav := binary.LittleEndian.AppendUint32([]byte("RIFF"), 36+size)
	wav = append(wav, "WAVEfmt "...)
	wav = binary.LittleEndian.AppendUint32(wav, 16) // Format chunk size
	wav = binary.LittleEndian.AppendUint16(wav, 1)  // PCM
	wav = binary.LittleEndian.AppendUint16(wav, 1)  // Mono
	wav = binary.LittleEndian.AppendUint32(wav, 24000)
	wav = binary.LittleEndian.AppendUint32(wav, 48000) // Bytes per second
	wav = binary.LittleEndian.AppendUint16(wav, 2)     // Bytes per frame
	wav = binary.LittleEndian.AppendUint16(wav, 16)    // Bits per sample
	wav = append(wav, "data"...)
	wav = binary.LittleEndian.AppendUint32(wav, size)
	return os.WriteFile("speech.wav", append(wav, pcm...), 0600)
}
```

```java
import com.openai.client.okhttp.OkHttpClient;
import com.openai.core.ClientOptions;
import com.openai.core.JsonValue;
import com.openai.helpers.RealtimeConnection;
import com.openai.helpers.RealtimeWebSocketOptions;
import com.openai.models.realtime.*;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.util.Base64;
import java.util.List;
import java.util.Map;
import javax.sound.sampled.*;

public final class RealtimeGenerateSpeechExample {
  public static void main(String[] args) throws Exception {
    var http = OkHttpClient.builder().build();
    var options = ClientOptions.builder().fromEnv().httpClient(http).build();
    var pcm = new ByteArrayOutputStream();
    try (http;
        var connection =
            RealtimeConnection.connect(
                options,
                RealtimeWebSocketOptions.builder().model("gpt-realtime-2.1-mini").build())) {
      var script = Map.of("type", "input_text", "text", "The blue circle is on the left.");
      var message = Map.of("type", "message", "role", "user", "content", List.of(script));
      var format = Map.of("type", "audio/pcm", "rate", 24000);
      var response =
          RealtimeResponseCreateParams.builder()
              .instructions("Read the supplied text aloud exactly as written.")
              .addOutputModality(RealtimeResponseCreateParams.OutputModality.AUDIO)
              .putAdditionalProperty("input", JsonValue.from(List.of(message)))
              .putAdditionalProperty(
                  "audio", JsonValue.from(Map.of("output", Map.of("format", format))))
              .build();
      connection.send(
          RealtimeClientEvent.ofResponseCreate(
              ResponseCreateEvent.builder().response(response).build()));
      while (true) {
        var event = connection.receive();
        if (event.error().isPresent())
          throw new IllegalStateException(event.error().get().toString());
        event
            .responseOutputAudioDelta()
            .ifPresent(
                delta ->
                    pcm.writeBytes(
                        Base64.getDecoder().decode(delta._delta().asKnown().orElseThrow())));
        if (event.responseDone().isPresent()) {
          var result = event.responseDone().orElseThrow()._response().asKnown().orElseThrow();
          if (!result.status().filter(RealtimeResponse.Status.COMPLETED::equals).isPresent()) {
            throw new IllegalStateException(
                "Response ended with status " + result.status() + ": " + result.statusDetails());
          }
          break;
        }
      }
    }

    if (pcm.size() == 0 || pcm.size() % 2 != 0)
      throw new IllegalStateException("Incomplete PCM audio");
    var audioFormat = new AudioFormat(24000, 16, 1, true, false);
    try (var audio =
        new AudioInputStream(
            new ByteArrayInputStream(pcm.toByteArray()), audioFormat, pcm.size() / 2)) {
      AudioSystem.write(audio, AudioFileFormat.Type.WAVE, new File("speech.wav"));
    }
  }
}
```

```csharp
using System.ClientModel.Primitives;
using System.Text;
using OpenAI.Realtime;

#pragma warning disable OPENAI002

string key = Environment.GetEnvironmentVariable("OPENAI_API_KEY")!;
RealtimeClient client = new(key);

using CancellationTokenSource timeout = new(TimeSpan.FromMinutes(1));
using RealtimeSessionClient session = await client.StartConversationSessionAsync("gpt-realtime-2.1-mini", cancellationToken: timeout.Token);
await session.SendCommandAsync(BinaryData.FromObjectAsJson(new
{
    type = "response.create",
    response = new
    {
        output_modalities = new List<string> { "audio" },
        audio = new { output = new { format = new { type = "audio/pcm", rate = 24000 } } },
        instructions = "Read the supplied text aloud exactly as written.",
        input = new[]
        {
            new
            {
                type = "message",
                role = "user",
                content = new[] { new { type = "input_text", text = "The blue circle is on the left." } }
            }
        }
    }
}), new RequestOptions { CancellationToken = timeout.Token });

using MemoryStream pcm = new();
await foreach (RealtimeServerUpdate update in session.ReceiveUpdatesAsync(timeout.Token))
{
    if (update is RealtimeServerUpdateError error)
        throw new InvalidOperationException(error.Error.Message);
    if (update is RealtimeServerUpdateResponseOutputAudioDelta delta)
        pcm.Write(delta.Delta.ToArray());
    if (update is RealtimeServerUpdateResponseDone done)
    {
        if (done.Response.Status != RealtimeResponseStatus.Completed || pcm.Length == 0 || pcm.Length % 2 != 0)
            throw new InvalidOperationException("The response did not produce complete audio.");

        using BinaryWriter wav = new(File.Create("speech.wav"));
        wav.Write(Encoding.ASCII.GetBytes("RIFF"));
        wav.Write(36 + (int)pcm.Length);
        wav.Write(Encoding.ASCII.GetBytes("WAVEfmt "));
        wav.Write(16);
        wav.Write((short)1); // PCM
        wav.Write((short)1); // Mono
        wav.Write(24000);
        wav.Write(48000);
        wav.Write((short)2);
        wav.Write((short)16);
        wav.Write(Encoding.ASCII.GetBytes("data"));
        wav.Write((int)pcm.Length);
        wav.Write(pcm.ToArray());
        return;
    }
}
throw new InvalidOperationException("Connection closed before response.done.");
```

```ruby
require "openai"

pcm = String.new(encoding: Encoding::BINARY)
client = OpenAI::Client.new
client.realtime.connect(model: "gpt-realtime-2.1-mini") do |connection|
  connection.response.create(
    output_modalities: [:audio],
    audio: {
      output: {
        format: {
          type: "audio/pcm",
          rate: 24_000
        }
      }
    },
    instructions: "Read the supplied text aloud exactly as written.",
    input: [
      {
        type: :message,
        role: :user,
        content: [
          {
            type: :input_text,
            text: "The blue circle is on the left."
          }
        ]
      }
    ]
  )

  done = connection.find do |event|
    case event
    when OpenAI::Realtime::ResponseAudioDeltaEvent
      pcm << event.delta.unpack1("m0")
      false
    when OpenAI::Realtime::RealtimeErrorEvent
      raise event.error.message
    when OpenAI::Realtime::ResponseDoneEvent
      raise "Response failed: #{event.response.status}" unless event.response.status == :completed

      true
    end
  end
  unless done && !pcm.empty? && pcm.bytesize.even?
    raise "The response did not produce complete audio."
  end
end

# Mono, 24 kHz PCM16.
header = ["RIFF", 36 + pcm.bytesize, "WAVEfmt ", 16, 1, 1, 24_000, 48_000, 2, 16, "data", pcm.bytesize]
File.binwrite("speech.wav", header.pack("a4Va8VvvVVvva4V") + pcm)
```


Listen to the recording before sharing it. The model can change the wording even when you ask it to read the text exactly.

## Quickstart

The following examples show how existing integrations use the deprecated text-to-speech models with the Speech API.

The `speech` endpoint takes three key inputs:

1. The [model](https://developers.openai.com/api/reference/resources/audio/subresources/speech/methods/create#%28resource%29%20audio.speech%20%3E%20%28method%29%20create%20%3E%20%28params%29%200%20%3E%20%28param%29%20model%20%3E%20%28schema%29) you're using
1. The [text](https://developers.openai.com/api/reference/resources/audio/subresources/speech/methods/create#%28resource%29%20audio.speech%20%3E%20%28method%29%20create%20%3E%20%28params%29%200%20%3E%20%28param%29%20input%20%3E%20%28schema%29) to be turned into audio
1. The [voice](https://developers.openai.com/api/reference/resources/audio/subresources/speech/methods/create#%28resource%29%20audio.speech%20%3E%20%28method%29%20create%20%3E%20%28params%29%200%20%3E%20%28param%29%20voice%20%3E%20%28schema%29) that will speak the output

Here's an example request:

Legacy example—Generate spoken audio from input text

```typescript
import fs from "fs";
import path from "path";
import OpenAI from "openai";

const openai = new OpenAI();
const speechFile = path.resolve("./speech.mp3");

const mp3 = await openai.audio.speech.create({
  model: "gpt-4o-mini-tts",
  voice: "coral",
  input: "Today is a wonderful day to build something people love!",
  instructions: "Speak in a cheerful and positive tone.",
});

const buffer = Buffer.from(await mp3.arrayBuffer());
await fs.promises.writeFile(speechFile, buffer);
```

```python
from pathlib import Path
from openai import OpenAI

client = OpenAI()
speech_file_path = Path(__file__).parent / "speech.mp3"

with client.audio.speech.with_streaming_response.create(
    model="gpt-4o-mini-tts",
    voice="coral",
    input="Today is a wonderful day to build something people love!",
    instructions="Speak in a cheerful and positive tone.",
) as response:
    response.stream_to_file(speech_file_path)
```

```go
package main

import (
	"context"
	"io"
	"os"

	"github.com/openai/openai-go/v3"
)

func main() {
	client := openai.NewClient()
	response, err := client.Audio.Speech.New(context.Background(), openai.AudioSpeechNewParams{
		Model:        openai.SpeechModelGPT4oMiniTTS,
		Voice:        openai.AudioSpeechNewParamsVoiceUnion{OfAudioSpeechNewsVoiceString2: openai.String("coral")},
		Input:        "Today is a wonderful day to build something people love!",
		Instructions: openai.String("Speak in a cheerful and positive tone."),
	})
	if err != nil {
		panic(err)
	}
	defer response.Body.Close()

	file, err := os.Create("speech.mp3")
	if err != nil {
		panic(err)
	}
	if _, err := io.Copy(file, response.Body); err != nil {
		panic(err)
	}
	if err := file.Close(); err != nil {
		panic(err)
	}
}
```

```java
import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;
import com.openai.core.http.HttpResponse;
import com.openai.models.audio.speech.SpeechCreateParams;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

try (HttpResponse audio =
    client
        .audio()
        .speech()
        .create(
            SpeechCreateParams.builder()
                .model("gpt-4o-mini-tts")
                .voice("coral")
                .input("Today is a wonderful day to build something people love!")
                .instructions("Speak in a cheerful and positive tone.")
                .build())) {
  Files.copy(audio.body(), Path.of("speech.mp3"), StandardCopyOption.REPLACE_EXISTING);
}
```

```csharp
using OpenAI.Audio;
#pragma warning disable OPENAI001

string key = Environment.GetEnvironmentVariable("OPENAI_API_KEY")!;
string model = "gpt-4o-mini-tts";
AudioClient client = new(model, key);

BinaryData audio = await client.GenerateSpeechAsync(
    "Today is a wonderful day to build something people love!",
    GeneratedSpeechVoice.Coral,
    new SpeechGenerationOptions
    {
        Instructions = "Speak in a cheerful and positive tone.",
    }
);

await File.WriteAllBytesAsync("speech.mp3", audio.ToArray());
```

```ruby
require "openai"

client = OpenAI::Client.new
audio = client.audio.speech.create(
  model: "gpt-4o-mini-tts",
  voice: "coral",
  input: "Today is a wonderful day to build something people love!",
  instructions: "Speak in a cheerful and positive tone."
)
File.binwrite("speech.mp3", audio.read)
```

```bash
curl https://api.openai.com/v1/audio/speech \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini-tts",
    "input": "Today is a wonderful day to build something people love!",
    "voice": "coral",
    "instructions": "Speak in a cheerful and positive tone."
  }' \
  --output speech.mp3
```

```bash
openai audio:speech create \
  --model gpt-4o-mini-tts \
  --voice coral \
  --instructions "Speak in a cheerful and positive tone." \
  --input "Today is a wonderful day to build something people love!" \
  --output speech.mp3
```


By default, the endpoint outputs an MP3 of the spoken audio, but you can configure it to output any [supported format](#supported-output-formats).

### Text-to-speech models

For existing Speech API integrations, `gpt-4o-mini-tts` lets you use prompts to control these aspects of speech:

- Accent
- Emotional range
- Intonation
- Impressions
- Speed of speech
- Tone
- Whispering

Our other text-to-speech models are `tts-1` and `tts-1-hd`. The `tts-1` model provides lower latency, but at a lower quality than the `tts-1-hd` model.

### Voice options

The Speech API provides 13 built-in voices optimized for English.

- `alloy`
- `ash`
- `ballad`
- `coral`
- `echo`
- `fable`
- `nova`
- `onyx`
- `sage`
- `shimmer`
- `verse`
- `marin`
- `cedar`

For best quality, we recommend using `marin` or `cedar`.

Voice availability depends on the model. The `tts-1` and `tts-1-hd` models support a smaller set: `alloy`, `ash`, `coral`, `echo`, `fable`, `onyx`, `nova`, `sage`, and `shimmer`.

If you use `fable`, `nova`, or `onyx`, choose a different voice before migrating to the [Realtime API](https://developers.openai.com/api/docs/guides/realtime.md). See the [realtime conversations guide](https://developers.openai.com/api/docs/guides/realtime-conversations.md#voice-options) for available Realtime voices.

### Streaming realtime audio

The Speech API provides support for realtime audio streaming using [chunk transfer encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Transfer-Encoding). This means the audio can be played before the full file is generated and made accessible.




In Node.js, `playAudio` needs `ffplay` on your `PATH` for local playback.
Run `ffplay -version` in the same environment as your app to check.
If you forward `response.body` to another client, you don't need `ffplay`.




Legacy example—Stream spoken audio from input text directly to your speakers

```typescript
import OpenAI from "openai";
import { playAudio } from "openai/helpers/audio";

const openai = new OpenAI();

const response = await openai.audio.speech.create({
  model: "gpt-4o-mini-tts",
  voice: "coral",
  input: "Today is a wonderful day to build something people love!",
  instructions: "Speak in a cheerful and positive tone.",
  response_format: "wav",
});

await playAudio(response);
```

```python
import asyncio

from openai import AsyncOpenAI
from openai.helpers import LocalAudioPlayer

openai = AsyncOpenAI()


async def main() -> None:
    async with openai.audio.speech.with_streaming_response.create(
        model="gpt-4o-mini-tts",
        voice="coral",
        input="Today is a wonderful day to build something people love!",
        instructions="Speak in a cheerful and positive tone.",
        response_format="pcm",
    ) as response:
        await LocalAudioPlayer().play(response)


if __name__ == "__main__":
    asyncio.run(main())
```

```go
package main

import (
	"context"
	"io"
	"os"

	"github.com/openai/openai-go/v3"
)

func main() {
	client := openai.NewClient()
	response, err := client.Audio.Speech.New(context.Background(), openai.AudioSpeechNewParams{
		Model:          openai.SpeechModelGPT4oMiniTTS,
		Voice:          openai.AudioSpeechNewParamsVoiceUnion{OfAudioSpeechNewsVoiceString2: openai.String("coral")},
		Input:          "Today is a wonderful day to build something people love!",
		Instructions:   openai.String("Speak in a cheerful and positive tone."),
		ResponseFormat: openai.AudioSpeechNewParamsResponseFormatWAV,
	})
	if err != nil {
		panic(err)
	}
	defer response.Body.Close()
	if _, err := io.Copy(os.Stdout, response.Body); err != nil {
		panic(err)
	}
}
```

```java
import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;
import com.openai.core.http.HttpResponse;
import com.openai.models.audio.speech.SpeechCreateParams;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import javax.sound.sampled.AudioFormat;
import javax.sound.sampled.AudioSystem;
import javax.sound.sampled.LineUnavailableException;
import javax.sound.sampled.SourceDataLine;

try (HttpResponse audio =
    client
        .audio()
        .speech()
        .create(
            SpeechCreateParams.builder()
                .model("gpt-4o-mini-tts")
                .voice("coral")
                .input("Today is a wonderful day to build something people love!")
                .instructions("Speak in a cheerful and positive tone.")
                .responseFormat(SpeechCreateParams.ResponseFormat.PCM)
                .streamFormat(SpeechCreateParams.StreamFormat.AUDIO)
                .build())) {
  AudioFormat format = new AudioFormat(24_000, 16, 1, true, false);
  String outputPath = System.getenv("OPENAI_EXAMPLE_AUDIO_OUTPUT_PATH");
  if (outputPath == null || outputPath.isBlank()) {
    try (SourceDataLine speakers = AudioSystem.getSourceDataLine(format)) {
      speakers.open(format);
      speakers.start();
      byte[] chunk = new byte[1024];
      int bytesRead;
      while ((bytesRead = audio.body().read(chunk)) != -1) {
        speakers.write(chunk, 0, bytesRead);
      }
      speakers.drain();
    }
  } else {
    try (OutputStream output = Files.newOutputStream(Path.of(outputPath))) {
      long bytes = audio.body().transferTo(output);
      System.out.println(bytes + " audio bytes");
    }
  }
}
```

```ruby
require "openai"

client = OpenAI::Client.new
audio = client.audio.speech.create(
  model: "gpt-4o-mini-tts",
  voice: "alloy",
  input: "Welcome to the OpenAI API.",
  response_format: :pcm,
  stream_format: :audio
)
while (chunk = audio.read(1_024))
  puts(chunk.bytesize)
end
```

```bash
curl https://api.openai.com/v1/audio/speech \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini-tts",
    "input": "Today is a wonderful day to build something people love!",
    "voice": "coral",
    "instructions": "Speak in a cheerful and positive tone.",
    "response_format": "wav"
  }' | ffplay -i -
```


For the fastest response times, we recommend using `wav` or `pcm` as the response format.

## Supported output formats

The default response format is `mp3`, but other formats like `opus` and `wav` are available.

- **MP3**: The default response format for general use cases.
- **Opus**: For internet streaming and communication, low latency.
- **AAC**: For digital audio compression, preferred by YouTube, Android, iOS.
- **FLAC**: For lossless audio compression, favored by audio enthusiasts for archiving.
- **WAV**: Uncompressed WAV audio, suitable for low-latency applications to avoid decoding overhead.
- **PCM**: Similar to WAV but contains the raw samples in 24kHz (16-bit signed, low-endian), without the header.

## Supported languages

The TTS model generally follows the Whisper model in terms of language support. Whisper [supports the following languages](https://github.com/openai/whisper#available-models-and-languages) and performs well, despite voices being optimized for English:

Afrikaans, Arabic, Armenian, Azerbaijani, Belarusian, Bosnian, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Marathi, Maori, Nepali, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tagalog, Tamil, Thai, Turkish, Ukrainian, Urdu, Vietnamese, and Welsh.

You can generate spoken audio in these languages by providing input text in the language of your choice.

## Custom voices

Create an approved custom voice from a speaker's consent recording and matching
audio sample. See [Custom voices](https://developers.openai.com/api/docs/guides/custom-voices.md) for eligibility,
recording requirements, consent phrases, and API requests.

#### Creating a voice

Follow [Create a custom voice](https://developers.openai.com/api/docs/guides/custom-voices.md#creating-a-voice).

#### Using a voice during speech generation

Pass the created voice ID when generating speech. See the
[speech generation examples](https://developers.openai.com/api/docs/guides/custom-voices.md#using-a-voice-during-speech-generation).

## Related guides

[Realtime and audio overview](https://developers.openai.com/api/docs/guides/realtime.md)

Choose the right path for voice agents, translation, transcription, and speech generation.



[Audio and speech concepts](https://developers.openai.com/api/docs/guides/audio.md)

Review audio modalities, speech tasks, streaming, and request-based APIs.