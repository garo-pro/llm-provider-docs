# GPT-Live

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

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



<details>
  <summary>Run a Decisions trigger in your language</summary>

The application starts a search when the probability reaches 0.75 and GPT-Live hasn’t already delegated the request. Download the [sample recording](https://developers.openai.com/audio/training/gpt-live/camera-shopping.pcm) and save it as `camera-shopping.pcm` in the directory where you run the example. You can also use your own mono PCM16 file recorded at 24 kHz.

- For **JavaScript and TypeScript**, run `npm install ws@8.23.0` in the Node.js project from Lesson 3. Run `node decisions-trigger.mjs camera-shopping.pcm` or `node --experimental-strip-types decisions-trigger.ts camera-shopping.pcm`.
- For **Python**, use Python 3.11 or later. Run `python -m pip install 'openai[realtime]'` and then `python decisions_trigger.py camera-shopping.pcm`.
- For **Ruby**, run `gem install openai async-websocket` and then `ruby main.rb camera-shopping.pcm`.
- For **Go**, save the example as `main.go` in a module that uses the OpenAI Go SDK. Run `go run main.go camera-shopping.pcm`.
- For **Java**, save the example as `LiveCourseDecisionsTriggerExample.java`. The example uses `com.openai:openai-java:4.119.0`. With SDK 5.7.0, replace `DecisionTrigger.Decisions.Question.Predicate.builder()` with `com.openai.models.live.DecisionQuestion.Predicate.builder()`. Add the SDK and its dependencies to your classpath and run `java LiveCourseDecisionsTriggerExample.java camera-shopping.pcm` on JDK 17 or later.

Trigger a product search from speech

```typescript
import OpenAI from "openai";
import { LiveWS } from "openai/resources/live/ws";
import type {
  ClientEvent,
  SessionConfig,
  ServerEvent,
} from "openai/resources/live/live";
import { readFile, writeFile } from "node:fs/promises";
import { randomUUID } from "node:crypto";

const threshold = 0.75;
const session: SessionConfig = {
  model: "gpt-live-1.1",
  instructions:
    "You are Scout, a friendly shopping assistant. If the shopper only names a product category, ask what they plan to use it for. Keep the question short and open-ended. The application starts the product search. Wait for the backend's findings before recommending anything. Briefly explain each option and its price in everyday language.",
  delegation: {
    type: "responses",
    responses: {
      model: "gpt-6-luna",
      instructions:
        "Research the shopper's request using the conversation so far. Use web search to check current listings. Recommend up to two options that fit the shopper's needs. For each, give the product name, listed price and one reason it fits. Cite the listing for each price and flag any uncertainty about availability.",
      tools: [{ type: "web_search" }],
      tool_choice: "required",
    },
  },
  triggers: [
    {
      type: "decisions",
      event_type: "session.input_transcript.delta",
      decisions: {
        questions: [
          {
            type: "predicate",
            name: "should_delegate",
            instructions:
              "Does the latest request need a product lookup now? A recommendation is ready for search when the shopper has described what the product is for and narrowed the options with concrete buying requirements. A category or broad intended use alone is too early. Consider a reply to a follow-up in the context of the earlier request. If the shopper is still specifying a requirement, wait until it is complete. A request for a specific current price or availability also needs a lookup. General advice or questions already answered by the conversation do not.",
          },
        ],
      },
    },
  ],
};

// Supply a mono PCM16 file at 24 kHz, or use --demo for the bundled synthetic conversation.
const input = process.argv[2];
const output = process.argv[3];
if (!input)
  throw new Error(
    "Usage: node decisions-trigger.ts <audio.pcm|--demo> [events.json]"
  );
const pcm = await readFile(
  input === "--demo"
    ? new URL(
        "../../../../../public/audio/training/gpt-live/camera-shopping.pcm",
        import.meta.url
      )
    : input
);

const socket = new LiveWS(new OpenAI(), { handshakeTimeout: 10_000 });
const trace: { direction: string; event: ClientEvent | ServerEvent }[] = [];
const inputOrder = new Map<string, number>();
let lastDecision = 0;
let searchStarted = false;
let closing = false;
let completed = false;
let closeTimeout: ReturnType<typeof setTimeout> | undefined;
function send(event: ClientEvent) {
  if (event.type !== "session.input_audio.append")
    trace.push({ direction: "sent", event });
  socket.send(event);
}
function closeSession() {
  if (closing) return;
  closing = true;
  // Bound the wait for the server's final session.closed event.
  closeTimeout = setTimeout(
    () => socket.socket.platformSocket.terminate(),
    10_000
  );
  send({ type: "session.close" });
}
async function streamAudio() {
  const data = Buffer.concat([
    Buffer.alloc(24_000),
    pcm,
    Buffer.alloc(48_000 * 12),
  ]);
  for (let offset = 0; offset < data.length && !closing; offset += 4800) {
    send({
      type: "session.input_audio.append",
      audio: data.subarray(offset, offset + 4800).toString("base64"),
    });
    await new Promise((resolve) => setTimeout(resolve, 100));
  }
}

let feeder: Promise<void> | undefined;
let audioError: unknown;
const timeout = setTimeout(() => {
  if (feeder) closeSession();
  else socket.socket.platformSocket.terminate();
}, 45_000);
let closed = false;
try {
  for await (const frame of socket) {
    if (frame.type === "error") throw frame.error;
    if (frame.type === "open") send({ type: "session.start", session });
    if (frame.type !== "message") continue;
    const event = frame.message;
    if (event.type === "error") throw new Error(event.error.message);
    if (
      event.type !== "session.output_audio.delta" &&
      event.type !== "session.usage.updated"
    ) {
      trace.push({ direction: "received", event });
    }
    if (event.type === "session.started" && !feeder) {
      feeder = streamAudio().catch((error) => {
        audioError = error;
        socket.socket.platformSocket.terminate();
      });
    }
    if (event.type === "session.input_transcript.delta")
      inputOrder.set(event.event_id, trace.length);
    if (
      event.type === "session.delegation.created" &&
      event.delegation.target === "responses"
    )
      searchStarted = true;
    if (
      event.type === "decision.event" &&
      event.delegation_id === null &&
      !searchStarted &&
      !closing
    ) {
      const order = inputOrder.get(event.source_event_id ?? "") ?? 0;
      const answer = event.event.decision.answers.find(
        (a) => a.name === "should_delegate"
      );
      if (order <= lastDecision || answer?.type !== "predicate") continue;
      // A correction can finish before the decision for an earlier fragment.
      lastDecision = order;
      if (answer.probability >= threshold) {
        searchStarted = true;
        send({ type: "response.create", event_id: randomUUID() });
      }
    }
    if (event.type === "response.event") {
      const kind = event.event.type;
      if (kind === "response.failed" || kind === "response.incomplete") {
        closeSession();
        throw new Error(`Delegated response ended with ${kind}`);
      }
      if (kind === "response.completed") {
        completed = true;
        closeSession();
      }
    }
    if (event.type === "session.closed") {
      closed = true;
      break;
    }
  }
  if (audioError) throw audioError;
  if (!closed) throw new Error("Live session disconnected before closing");
  if (!completed)
    throw new Error("Session closed before the response completed");
} finally {
  closing = true;
  clearTimeout(timeout);
  clearTimeout(closeTimeout);
  socket.close();
  await feeder;
}
if (output) await writeFile(output, JSON.stringify(trace, null, 2) + "\n");
else console.log(JSON.stringify(trace));
```

```python
import asyncio
import base64
import json
import sys
from pathlib import Path
from uuid import uuid4

from openai import AsyncOpenAI
from openai.resources.live.live import AsyncLiveConnection
from openai.types.live.session_config_param import SessionConfigParam

session: SessionConfigParam = {
    "model": "gpt-live-1.1",
    "instructions": (
        "You are Scout, a shopping assistant. If you only know the category, "
        "ask how the shopper will use the product. Delegate when you know what "
        "they need. Wait for the results before recommending anything."
    ),
    "delegation": {
        "type": "responses",
        "responses": {
            "model": "gpt-6-luna",
            "instructions": (
                "Use web search to check current listings. Recommend up to two "
                "products with prices, sources, and reasons they fit."
            ),
            "tools": [{"type": "web_search"}],
            "tool_choice": "required",
        },
    },
    "triggers": [
        {
            "type": "decisions",
            "event_type": "session.input_transcript.delta",
            "decisions": {
                "questions": [
                    {
                        "type": "predicate",
                        "name": "should_delegate",
                        "instructions": (
                            "Does the latest request need a product lookup now? "
                            "Wait until the shopper has described a use and concrete "
                            "requirements or asked for a specific price or availability. "
                            "A category alone is too early. Consider earlier answers."
                        ),
                    }
                ]
            },
        }
    ],
}


async def stream_audio(connection: AsyncLiveConnection, pcm: bytes):
    # At 24 kHz, each 100 ms of mono PCM16 takes 4,800 bytes.
    data = bytes(24_000) + pcm + bytes(48_000 * 12)
    for offset in range(0, len(data), 4_800):
        frame = data[offset : offset + 4_800]
        await connection.session.input_audio.append(
            audio=base64.b64encode(frame).decode("ascii")
        )
        await asyncio.sleep(0.1)


async def run(connection: AsyncLiveConnection, pcm: bytes):
    trace = []
    input_order: dict[str, int] = {}
    last_decision = 0
    search_started = False
    response_completed = False
    session_closed = False
    sender = None
    await connection.session.start(session=session)
    try:
        async with asyncio.timeout(45), asyncio.TaskGroup() as tasks:
            async for event in connection:
                if event.type not in (
                    "session.output_audio.delta",
                    "session.usage.updated",
                ):
                    trace.append(
                        {
                            "direction": "received",
                            "event": event.model_dump(mode="json"),
                        }
                    )
                if event.type == "error":
                    raise RuntimeError(event.error.message)
                if event.type == "session.closed":
                    session_closed = True
                    if sender:
                        sender.cancel()
                    if not response_completed:
                        raise RuntimeError(
                            "Session closed before the response completed"
                        )
                    return trace
                if response_completed:
                    continue
                if event.type == "session.started":
                    sender = tasks.create_task(stream_audio(connection, pcm))
                elif event.type == "session.input_transcript.delta":
                    input_order[event.event_id] = len(trace)
                elif event.type == "session.delegation.created":
                    if event.delegation.target == "responses":
                        search_started = True
                elif (
                    event.type == "decision.event"
                    and event.delegation_id is None
                    and event.event.type == "decision.completed"
                    and not search_started
                ):
                    order = input_order.get(event.source_event_id or "", 0)
                    if order <= last_decision:
                        continue
                    for answer in event.event.decision.answers:
                        if (
                            answer.type != "predicate"
                            or answer.name != "should_delegate"
                        ):
                            continue
                        # A correction can finish before an earlier decision.
                        last_decision = order
                        if answer.probability < 0.75:
                            break
                        search_started = True
                        request_id = str(uuid4())
                        await connection.response.create(event_id=request_id)
                        trace.append(
                            {
                                "direction": "sent",
                                "event": {
                                    "type": "response.create",
                                    "event_id": request_id,
                                },
                            }
                        )
                        break
                elif event.type == "response.event":
                    status = event.event["type"]
                    if status not in (
                        "response.completed",
                        "response.failed",
                        "response.incomplete",
                    ):
                        continue
                    if sender:
                        sender.cancel()
                    if status != "response.completed":
                        raise RuntimeError(f"Delegated search ended with {status}")
                    response_completed = True
                    await connection.session.close()
            raise RuntimeError("The session disconnected before session.closed")
    finally:
        if not session_closed and not response_completed:
            await connection.session.close()


async def main():
    if len(sys.argv) != 2:
        sys.exit("Usage: decisions_trigger.py <audio.pcm|--demo>")
    path = (
        Path(__file__).resolve().parents[5]
        / "public/audio/training/gpt-live/camera-shopping.pcm"
        if sys.argv[1] == "--demo"
        else Path(sys.argv[1])
    )
    pcm = path.read_bytes()
    async with AsyncOpenAI(max_retries=0) as client:
        async with client.live.connect(max_retries=0) as connection:
            print(json.dumps(await run(connection, pcm)))


if __name__ == "__main__":
    asyncio.run(main())
```

```go
package main

import (
	"context"
	"crypto/rand"
	"encoding/base64"
	"encoding/json"
	"errors"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/openai/openai-go/v3"
	"github.com/openai/openai-go/v3/live"
	"github.com/openai/openai-go/v3/option"
)

const question = "should_delegate"

func shoppingSession() live.SessionConfigParam {
	backend := live.ResponsesDelegationConfigParam{
		Model:        "gpt-6-luna",
		Instructions: openai.String("Use web search to check prices and availability. Recommend up to two products that meet the shopper's needs and cite the listings."),
		Tools:        []live.ResponsesDelegationConfigToolUnionParam{{OfWebSearch: &live.ResponsesDelegationConfigToolWebSearchParam{}}},
		ToolChoice:   live.ResponsesDelegationConfigToolChoiceUnionParam{OfLiveToolChoiceEnum: openai.String("required")},
	}
	predicate := live.DecisionTriggerDecisionsQuestionPredicateParam{
		Name: openai.String(question),
		Instructions: live.DecisionTriggerDecisionsQuestionPredicateInstructionsUnionParam{
			OfString: openai.String("Does the latest request need a product lookup now? A category alone is too early. Consider all turns and wait until the shopper describes the intended use and concrete buying requirements."),
		},
	}
	return live.SessionConfigParam{
		Model:        "gpt-live-1.1",
		Instructions: openai.String("You are Scout, a friendly shopping assistant. Ask what the shopper plans to use the product for. Wait for the backend's findings before recommending anything."),
		Delegation: live.SessionConfigDelegationUnionParam{
			OfResponses: &live.SessionConfigDelegationResponsesParam{Responses: backend},
		},
		Triggers: []live.DecisionTriggerParam{{
			EventType: live.DecisionTriggerEventTypeSessionInputTranscriptDelta,
			Decisions: live.DecisionTriggerDecisionsParam{
				Questions: []live.DecisionTriggerDecisionsQuestionUnionParam{{OfPredicate: &predicate}},
			},
		}},
	}
}

type searchTrigger struct {
	inputOrder   map[string]int
	lastDecision int
}

func (trigger *searchTrigger) readyToSearch(event live.DecisionEvent) bool {
	order := trigger.inputOrder[event.SourceEventID]
	if order <= trigger.lastDecision {
		return false
	}
	if event.JSON.DelegationID.Raw() != "null" || event.Event.Type != "decision.completed" {
		return false
	}
	for _, answer := range event.Event.Decision.Answers {
		if answer.Type == "predicate" {
			predicate := answer.AsDecisionAnswerPredicate()
			if predicate.Name == question {
				// A correction can finish before the decision for an earlier fragment.
				trigger.lastDecision = order
				return predicate.Probability >= 0.75
			}
		}
	}
	return false
}

type frame struct {
	Direction string `json:"direction"`
	Event     any    `json:"event"`
}

func run(ctx context.Context, connection *live.LiveConnection, pcm []byte) ([]frame, error) {
	ctx, cancel := context.WithTimeout(ctx, 45*time.Second)
	defer cancel()
	start := live.ClientEventParamOfSessionStart(shoppingSession())
	if err := connection.Send(ctx, start); err != nil {
		return nil, err
	}
	trace := []frame{{"sent", start}}
	closeSession := live.ClientEventUnionParam{OfSessionClose: &live.SessionCloseEventParam{}}
	trigger := searchTrigger{inputOrder: make(map[string]int)}
	var searchStarted, responseCompleted, closing bool
	defer func() {
		if !closing {
			cleanup, stop := context.WithTimeout(context.Background(), 3*time.Second)
			defer stop()
			_ = connection.Send(cleanup, closeSession)
		}
	}()

	// Feed 100 ms frames of mono PCM16 at 24 kHz while handling incoming events.
	var nextFrame time.Time
	for {
		var event live.ServerEventUnion
		var err error
		feeding := !closing && !nextFrame.IsZero() && len(pcm) > 0
		if feeding {
			wait, stop := context.WithDeadline(ctx, nextFrame)
			event, err = connection.Recv(wait)
			stop()
		} else {
			event, err = connection.Recv(ctx)
		}
		if feeding && errors.Is(err, context.DeadlineExceeded) && ctx.Err() == nil {
			size := min(4800, len(pcm))
			audio := base64.StdEncoding.EncodeToString(pcm[:size])
			if err := connection.Send(ctx, live.ClientEventParamOfSessionInputAudioAppend(audio)); err != nil {
				return nil, err
			}
			pcm = pcm[size:]
			nextFrame = time.Now().Add(100 * time.Millisecond)
			continue
		}
		if err != nil {
			return nil, err
		}
		if event.Type != "session.output_audio.delta" && event.Type != "session.usage.updated" {
			trace = append(trace, frame{"received", json.RawMessage(event.RawJSON())})
		}

		switch event.Type {
		case "session.started":
			nextFrame = time.Now()
		case "session.input_transcript.delta":
			trigger.inputOrder[event.AsInputTranscriptDeltaEvent().EventID] = len(trace)
		case "session.delegation.created":
			if event.AsDelegationCreatedEvent().Delegation.Target == "responses" {
				searchStarted = true
			}
		case "decision.event":
			if !closing && !searchStarted && trigger.readyToSearch(event.AsDecisionEvent()) {
				searchStarted = true
				request := live.ClientEventUnionParam{OfResponseCreate: &live.ResponseCreateEventParam{EventID: openai.String(rand.Text())}}
				if err := connection.Send(ctx, request); err != nil {
					return nil, err
				}
				trace = append(trace, frame{"sent", request})
			}
		case "response.event":
			switch event.AsResponseEvent().Event["type"] {
			case "response.failed", "response.incomplete":
				return nil, fmt.Errorf("the delegated response did not complete")
			case "response.completed":
				responseCompleted = true
				if !closing {
					closing = true
					if err := connection.Send(ctx, closeSession); err != nil {
						return nil, err
					}
					trace = append(trace, frame{"sent", closeSession})
				}
			}
		case "session.closed":
			closing = true
			if !responseCompleted {
				return nil, errors.New("session closed before the response completed")
			}
			return trace, nil
		case "error":
			return nil, fmt.Errorf("live error: %s", event.AsErrorEvent().Error.Message)
		}
	}
}

func demo(input string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 85*time.Second)
	defer cancel()
	client := openai.NewClient(option.WithMaxRetries(0))
	// Run --demo from go-examples to use the bundled 24 kHz mono PCM16 recording.
	if input == "--demo" {
		input = "../../../../public/audio/training/gpt-live/camera-shopping.pcm"
	}
	pcm, err := os.ReadFile(input)
	if err != nil {
		return err
	}
	pcm = append(make([]byte, 24000), pcm...)
	pcm = append(pcm, make([]byte, 12*48000)...)
	connection, err := client.Live.Connect(ctx, live.LiveConnectionOptions{})
	if err != nil {
		return err
	}
	defer connection.Close()
	trace, err := run(ctx, connection, pcm)
	if err != nil {
		return err
	}
	return json.NewEncoder(os.Stdout).Encode(trace)
}

func main() {
	if len(os.Args) != 2 {
		log.Fatal("Usage: decisions-trigger <audio.pcm|--demo>")
	}
	if err := demo(os.Args[1]); err != nil {
		log.Fatal(err)
	}
}
```

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.openai.client.okhttp.OkHttpClient;
import com.openai.core.ClientOptions;
import com.openai.core.ObjectMappers;
import com.openai.core.http.WebSocketWriteNotAttempted;
import com.openai.helpers.LiveConnection;
import com.openai.models.live.ClientEvent;
import com.openai.models.live.DecisionTrigger;
import com.openai.models.live.InputAudioAppendEvent;
import com.openai.models.live.ResponseCreateEvent;
import com.openai.models.live.ResponsesDelegationConfig;
import com.openai.models.live.SessionCloseEvent;
import com.openai.models.live.SessionConfig;
import com.openai.models.live.SessionStartEvent;
import java.io.ByteArrayOutputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Arrays;
import java.util.Base64;
import java.util.HashMap;
import java.util.Map;
import java.util.OptionalDouble;
import java.util.UUID;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

public final class LiveCourseDecisionsTriggerExample {
  private static final ObjectMapper JSON = ObjectMappers.jsonMapper();
  private static final String QUESTION = "should_delegate";

  private static SessionConfig session() {
    return SessionConfig.builder()
        .model("gpt-live-1.1")
        .instructions(
            "You are Scout, a friendly shopping assistant. Ask what the shopper plans to use a product for. Wait for the backend's findings before recommending anything.")
        .responsesDelegation(
            ResponsesDelegationConfig.builder()
                .model("gpt-6-luna")
                .instructions(
                    "Use web search to find products that fit the shopper's needs. Check prices and availability.")
                .addToolWebSearch()
                .toolChoice(ResponsesDelegationConfig.ToolChoice.LiveToolChoiceEnum.REQUIRED)
                .build())
        .addTrigger(
            DecisionTrigger.builder()
                .eventType(DecisionTrigger.EventType.SESSION_INPUT_TRANSCRIPT_DELTA)
                .decisions(
                    DecisionTrigger.Decisions.builder()
                        .addQuestion(
                            DecisionTrigger.Decisions.Question.Predicate.builder()
                                .name(QUESTION)
                                .instructions(
                                    "Does the latest request need a product lookup now? Search once the shopper gives a concrete use and buying requirements. A category alone is too early. Take earlier turns into account.")
                                .build())
                        .build())
                .build())
        .build();
  }

  private static OptionalDouble searchProbability(JsonNode event) {
    if (!event.path("delegation_id").isNull()
        || !"decision.completed".equals(event.at("/event/type").asText())) {
      return OptionalDouble.empty();
    }
    for (var answer : event.at("/event/decision/answers")) {
      if ("predicate".equals(answer.path("type").asText())
          && QUESTION.equals(answer.path("name").asText())) {
        return OptionalDouble.of(answer.path("probability").asDouble());
      }
    }
    return OptionalDouble.empty();
  }

  public static JsonNode run(LiveConnection connection, byte[] pcm) throws Exception {
    var trace = JSON.createArrayNode();
    send(
        connection,
        ClientEvent.ofSessionStart(SessionStartEvent.builder().session(session()).build()));
    var inputOrder = new HashMap<String, Integer>();
    int lastDecision = 0;
    boolean searchStarted = false;
    String outcome = null;
    boolean closed = false;
    long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(45);
    long nextAudioFrame = 0;
    int offset = 0;
    var pending = connection.receiveAsync();
    try {
      while (System.nanoTime() < deadline) {
        if (outcome == null
            && nextAudioFrame != 0
            && System.nanoTime() >= nextAudioFrame
            && offset < pcm.length) {
          int end = Math.min(offset + 4_800, pcm.length);
          send(
              connection,
              ClientEvent.ofSessionInputAudioAppend(
                  InputAudioAppendEvent.builder()
                      .audio(
                          Base64.getEncoder().encodeToString(Arrays.copyOfRange(pcm, offset, end)))
                      .build()));
          offset = end;
          nextAudioFrame = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(100);
        }

        JsonNode event;
        try {
          event = JSON.valueToTree(pending.get(25, TimeUnit.MILLISECONDS));
        } catch (TimeoutException waitingForEvent) {
          continue;
        }
        var type = event.path("type").asText();
        if (!"session.output_audio.delta".equals(type) && !"session.usage.updated".equals(type)) {
          trace.add(JSON.valueToTree(Map.of("direction", "received", "event", event)));
        }
        switch (type) {
          case "session.started" -> nextAudioFrame = System.nanoTime();
          case "session.input_transcript.delta" ->
              inputOrder.put(event.path("event_id").asText(), trace.size());
          case "session.delegation.created" -> {
            if ("responses".equals(event.at("/delegation/target").asText())) searchStarted = true;
          }
          case "decision.event" -> {
            int order = inputOrder.getOrDefault(event.path("source_event_id").asText(), 0);
            var probability = searchProbability(event);
            if (order <= lastDecision || probability.isEmpty()) break;
            // A correction can finish before the decision for an earlier fragment.
            lastDecision = order;
            if (outcome == null && !searchStarted && probability.getAsDouble() >= 0.75) {
              searchStarted = true;
              var command =
                  ResponseCreateEvent.builder().eventId(UUID.randomUUID().toString()).build();
              send(connection, ClientEvent.ofResponseCreate(command));
              trace.add(JSON.valueToTree(Map.of("direction", "sent", "event", command)));
            }
          }
          case "response.event" -> {
            var responseType = event.at("/event/type").asText();
            if (outcome == null
                && ("response.completed".equals(responseType)
                    || "response.failed".equals(responseType)
                    || "response.incomplete".equals(responseType))) {
              outcome = responseType;
              send(connection, ClientEvent.ofSessionClose(SessionCloseEvent.builder().build()));
              // Give the queued close time to reach the server before releasing the socket.
              if (!"response.completed".equals(outcome)) {
                deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(3);
              }
            }
          }
          case "session.closed" -> closed = true;
          case "error" -> throw new IllegalStateException(event.at("/error/message").asText());
          default -> {}
        }
        if (closed) break;
        pending = connection.receiveAsync();
      }
      if (outcome != null && !"response.completed".equals(outcome)) {
        throw new IllegalStateException("Delegated search ended with " + outcome);
      }
      if (!closed) {
        throw new IllegalStateException("Timed out waiting for the Live session to close");
      }
      if (outcome == null) {
        throw new IllegalStateException("Session closed before the response completed");
      }
      return trace;
    } finally {
      if (!closed && outcome == null) {
        send(connection, ClientEvent.ofSessionClose(SessionCloseEvent.builder().build()));
      }
    }
  }

  private static void send(LiveConnection connection, ClientEvent event)
      throws InterruptedException {
    long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(5);
    while (true) {
      try {
        connection.send(event);
        return;
      } catch (WebSocketWriteNotAttempted.Busy busy) {
        // The SDK guarantees a busy write was never queued.
        if (System.nanoTime() >= deadline) throw busy;
        Thread.sleep(10);
      }
    }
  }

  public static void main(String[] args) throws Exception {
    if (args.length != 1) {
      throw new IllegalArgumentException(
          "Usage: LiveCourseDecisionsTriggerExample <audio.pcm|--demo>");
    }
    var audio = new ByteArrayOutputStream();
    audio.write(new byte[24_000]);
    // Run --demo from java-examples to use the bundled 24 kHz mono PCM16 recording.
    var input =
        args[0].equals("--demo")
            ? Path.of("../../../../public/audio/training/gpt-live/camera-shopping.pcm")
            : Path.of(args[0]);
    audio.write(Files.readAllBytes(input));
    audio.write(new byte[48_000 * 12]);
    var options =
        ClientOptions.builder().fromEnv().httpClient(OkHttpClient.builder().build()).build();
    try (var connection = LiveConnection.connect(options)) {
      System.out.println(run(connection, audio.toByteArray()));
    } finally {
      options.close();
    }
  }
}
```

```ruby
require "openai"
require "async"
require "base64"
require "json"
require "securerandom"

def shopping_session
  {
    model: "gpt-live-1.1",
    instructions: "You are Scout, a shopping assistant. Ask what the shopper plans to use a product for. Wait for the backend's findings before recommending anything.",
    delegation: {
      type: :responses,
      responses: {
        model: "gpt-6-luna",
        instructions: "Use web search to find products that fit the shopper's needs. Check prices and availability.",
        tools: [{ type: :web_search }],
        tool_choice: :required
      }
    },
    triggers: [
      {
        type: :decisions,
        event_type: "session.input_transcript.delta",
        decisions: {
          questions: [
            {
              type: :predicate,
              name: "should_delegate",
              instructions: "Does the latest request need a product lookup now? Search once the shopper gives a concrete use and buying requirements. A category alone is too early. Take earlier turns into account."
            }
          ]
        }
      }
    ]
  }
end

def search_probability(event)
  return unless event.delegation_id.nil? && event.event.type == :"decision.completed"

  answer = event.event.decision.answers.find do |candidate|
    candidate.type == :predicate && candidate.name == "should_delegate"
  end
  answer&.probability
end

def run_shopping_session(task, connection, pcm)
  trace = []
  input_order = {}
  state = {
    last_decision: 0,
    searching: false,
    closing: false
  }
  begin
    connection.send_event(type: "session.start", session: shopping_session)
    connection.each do |event|
      next if [:"session.output_audio.delta", :"session.usage.updated"].include?(event.type)

      trace << {
        direction: "received",
        event: event.to_h
      }
      case event.type
      when :"session.started"
        # Stream 100 ms of mono PCM16 at 24 kHz per frame.
        state[:feeder] = task.async do
          (0...pcm.bytesize).step(4800) do |offset|
            chunk = pcm.byteslice(offset, 4800)
            connection.send_event(type: "session.input_audio.append", audio: Base64.strict_encode64(chunk))
            sleep 0.1
          end
        end
      when :"session.input_transcript.delta"
        input_order[event.event_id] = trace.length
      when :"session.delegation.created"
        state[:searching] = true if event.delegation.target == :responses
      when :"decision.event"
        next if state[:searching] || state[:closing]

        order = input_order.fetch(event.source_event_id, 0)
        probability = search_probability(event)
        next if order <= state[:last_decision] || probability.nil?

        # A correction can finish before the decision for an earlier fragment.
        state[:last_decision] = order
        next if probability < 0.75

        state[:searching] = true
        command = {
          type: "response.create",
          event_id: SecureRandom.uuid
        }
        connection.send_event(command)
        trace << {
          direction: "sent",
          event: command
        }
      when :"response.event"
        kind = event.event[:type]
        if kind == "response.failed" || kind == "response.incomplete"
          raise "Delegated response ended with #{kind}"
        end
        next unless kind == "response.completed" && !state[:closing]

        state[:feeder]&.stop
        state[:closing] = true
        connection.send_event(type: "session.close")
      when :"session.closed"
        state[:closed] = true
        raise "Session closed before the response completed" unless state[:closing]

        return trace
      when :error
        raise "Live session error"
      end
    end
    raise "Connection ended before session.closed"
  ensure
    state[:feeder]&.stop
    connection.send_event(type: "session.close") unless state[:closing] || state[:closed] || connection.closed?
  end
end

if $PROGRAM_NAME == __FILE__
  abort "Usage: ruby main.rb <audio.pcm|--demo>" unless ARGV.length == 1

  client = OpenAI::Client.new(max_retries: 0)
  pcm = "\0".b * 24_000
  path = if ARGV.first == "--demo"
           File.expand_path("../../../../../../public/audio/training/gpt-live/camera-shopping.pcm", __dir__)
         else
           ARGV.first
         end
  pcm << File.binread(path)
  pcm << "\0" * (48_000 * 12)

  Sync do |task|
    client.live.connect do |connection|
      trace = task.with_timeout(45) { run_shopping_session(task, connection, pcm) }
      puts JSON.generate(trace)
    end
  end
end
```


</details>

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
