# GPT-Live

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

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



<details>
  <summary>Search the store inventory in your language</summary>

Save the full inventory below as `inventory.md`.

inventory.md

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


Search for cameras with a price limit of $800. The search runs locally and returns both Canon kits, including the lens for each kit.

Search the inventory

```typescript
import { readFile } from "node:fs/promises";
import { pathToFileURL } from "node:url";

type CatalogQuery = { category: string; max_price: number | null };

function categoryKey(value: string) {
  return value.trim().toLowerCase().replace(/s$/, "");
}

export function searchCatalog(markdown: string, query: CatalogQuery) {
  const { category, max_price } = query;
  if (
    typeof category !== "string" ||
    !category.trim() ||
    category.length > 80 ||
    (max_price !== null && (!Number.isFinite(max_price) || max_price < 0))
  ) {
    throw new Error("Expected a product category and a valid price limit");
  }

  const key = categoryKey(category);
  const rows = markdown
    .split(/\r?\n/)
    .filter((row) => row.startsWith("|"))
    .slice(2);
  const matches = [];
  for (const row of rows) {
    const [, kind, product, price, attributes, details] = row
      .split("|")
      .map((cell) => cell.trim());
    if (categoryKey(kind) !== key) continue;
    const price_usd = Number(price);
    if (max_price !== null && price_usd > max_price) continue;

    const extra: Record<string, unknown> = JSON.parse(attributes);
    matches.push({ product, price_usd, ...extra, details });
  }
  return { matches };
}

if (
  process.argv[1] &&
  import.meta.url === pathToFileURL(process.argv[1]).href
) {
  const [path, category, limit] = process.argv.slice(2);
  if (!path || !category || limit?.trim() === "" || process.argv.length > 5) {
    throw new Error(
      "Usage: node catalog.ts <inventory.md> <category> [max-price]"
    );
  }
  const markdown = await readFile(path, "utf8");
  const max_price = limit == null || limit === "null" ? null : Number(limit);
  console.log(JSON.stringify(searchCatalog(markdown, { category, max_price })));
}
```

```python
import json
import math
import sys
from pathlib import Path


def category_key(value: str) -> str:
    return value.strip().lower().removesuffix("s")


def search_catalog(
    markdown: str, category: str, max_price: float | None = None
) -> dict:
    if (
        not category.strip()
        or len(category) > 80
        or (max_price is not None and (not math.isfinite(max_price) or max_price < 0))
    ):
        raise ValueError("Expected a product category and a valid price limit")

    matches = []
    rows = [line for line in markdown.splitlines() if line.startswith("|")]
    for row in rows[2:]:
        kind, product, price, attributes, details = (
            cell.strip() for cell in row.split("|")[1:-1]
        )
        if category_key(kind) != category_key(category):
            continue
        price_usd = float(price)
        if max_price is None or price_usd <= max_price:
            matches.append(
                {
                    "product": product,
                    "price_usd": price_usd,
                    **json.loads(attributes),
                    "details": details,
                }
            )
    return {"matches": matches}


if __name__ == "__main__":
    if not 3 <= len(sys.argv) <= 4:
        sys.exit("Usage: catalog.py <inventory.md> <category> [max-price]")
    inventory = Path(sys.argv[1]).read_text(encoding="utf-8")
    limit = float(sys.argv[3]) if len(sys.argv) == 4 and sys.argv[3] != "null" else None
    print(json.dumps(search_catalog(inventory, sys.argv[2], limit)))
```

```go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"math"
	"os"
	"strconv"
	"strings"
	"unicode/utf8"
)

func categoryKey(value string) string {
	return strings.TrimSuffix(strings.ToLower(strings.TrimSpace(value)), "s")
}

func searchCatalog(markdown, category string, maxPrice *float64) ([]map[string]any, error) {
	if strings.TrimSpace(category) == "" || utf8.RuneCountInString(category) > 80 ||
		(maxPrice != nil && (*maxPrice < 0 || math.IsNaN(*maxPrice) || math.IsInf(*maxPrice, 0))) {
		return nil, fmt.Errorf("expected a product category and a valid price limit")
	}

	matches := []map[string]any{}
	headerRows := 2
	for line := range strings.Lines(markdown) {
		if !strings.HasPrefix(line, "|") {
			continue
		}
		if headerRows > 0 {
			headerRows--
			continue
		}
		fields := strings.Split(strings.TrimSpace(line), "|")
		if len(fields) != 7 {
			return nil, fmt.Errorf("expected five inventory columns")
		}
		if categoryKey(fields[1]) != categoryKey(category) {
			continue
		}
		price, err := strconv.ParseFloat(strings.TrimSpace(fields[3]), 64)
		if err != nil {
			return nil, err
		}
		if maxPrice != nil && price > *maxPrice {
			continue
		}
		listing := map[string]any{"product": strings.TrimSpace(fields[2]), "price_usd": price}
		if err := json.Unmarshal([]byte(fields[4]), &listing); err != nil {
			return nil, err
		}
		listing["details"] = strings.TrimSpace(fields[5])
		matches = append(matches, listing)
	}
	return matches, nil
}

func main() {

	if len(os.Args) < 3 || len(os.Args) > 4 {
		log.Fatal("Usage: catalog <inventory.md> <category> [max-price]")
	}
	data, err := os.ReadFile(os.Args[1])
	if err != nil {
		log.Fatal(err)
	}
	var maxPrice *float64
	if len(os.Args) == 4 && os.Args[3] != "null" {
		price, err := strconv.ParseFloat(os.Args[3], 64)
		if err != nil {
			log.Fatal(err)
		}
		maxPrice = &price
	}
	matches, err := searchCatalog(string(data), os.Args[2], maxPrice)
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(map[string]any{"matches": matches}); err != nil {
		log.Fatal(err)
	}
}
```

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ObjectNode;
import com.openai.core.ObjectMappers;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Locale;

public final class LiveCourseCatalogExample {
  private static final ObjectMapper JSON = ObjectMappers.jsonMapper();

  private static String categoryKey(String value) {
    return value.strip().toLowerCase(Locale.ROOT).replaceFirst("s$", "");
  }

  public static ObjectNode searchCatalog(Path inventory, String category, BigDecimal maxPrice)
      throws IOException {
    if (category.isBlank()
        || category.length() > 80
        || (maxPrice != null && maxPrice.signum() < 0)) {
      throw new IllegalArgumentException("Expected a product category and a valid price limit");
    }

    var results = new ArrayList<ObjectNode>();
    for (var line :
        Files.readAllLines(inventory).stream()
            .filter(row -> row.startsWith("|"))
            .skip(2)
            .toList()) {
      var fields = line.split("\\|", -1);
      var price = new BigDecimal(fields[3].strip());
      if (categoryKey(fields[1]).equals(categoryKey(category))
          && (maxPrice == null || price.compareTo(maxPrice) <= 0)) {
        var listing = JSON.createObjectNode();
        listing.put("product", fields[2].strip());
        listing.put("price_usd", price);
        listing.setAll((ObjectNode) JSON.readTree(fields[4].strip()));
        listing.put("details", fields[5].strip());
        results.add(listing);
      }
    }
    var result = JSON.createObjectNode();
    result.putArray("matches").addAll(results);
    return result;
  }

  public static void main(String[] args) throws IOException {
    if (args.length < 2 || args.length > 3) {
      throw new IllegalArgumentException(
          "Usage: LiveCourseCatalogExample <inventory.md> <category> [max-price]");
    }
    var maxPrice = args.length == 3 && !args[2].equals("null") ? new BigDecimal(args[2]) : null;
    System.out.println(searchCatalog(Path.of(args[0]), args[1], maxPrice));
  }
}
```

```csharp
using System.Globalization;
using System.Text.Json.Nodes;

string[] arguments = Environment.GetCommandLineArgs()[1..];

static string CategoryKey(string value)
{
    string key = value.Trim().ToLowerInvariant();
    return key.EndsWith('s') ? key[..^1] : key;
}

static JsonObject SearchCatalog(string inventory, string category, decimal? maxPrice)
{
    if (string.IsNullOrWhiteSpace(category) || category.Length > 80 || maxPrice < 0)
    {
        throw new ArgumentException("Expected a product category and a valid price limit.");
    }

    string key = CategoryKey(category);
    JsonArray matches = [];
    foreach (string row in File.ReadLines(inventory).Where(line => line.StartsWith('|')).Skip(2))
    {
        string[] fields = row.Split('|', StringSplitOptions.TrimEntries);
        decimal price = decimal.Parse(fields[3], CultureInfo.InvariantCulture);
        if (CategoryKey(fields[1]) != key || price > maxPrice)
        {
            continue;
        }

        JsonObject listing = JsonNode.Parse(fields[4])!.AsObject();
        listing["product"] = fields[2];
        listing["price_usd"] = price;
        listing["details"] = fields[5];
        matches.Add(listing);
    }

    return new JsonObject { ["matches"] = matches };
}

if (arguments.Length is < 2 or > 3)
{
    throw new ArgumentException("Expected <inventory.md> <category> [max-price].");
}
decimal? maxPrice = arguments.Length == 3 && arguments[2] != "null"
    ? decimal.Parse(arguments[2], CultureInfo.InvariantCulture) : null;
Console.WriteLine(SearchCatalog(arguments[0], arguments[1], maxPrice).ToJsonString());
```

```ruby
require "json"

def category_key(value)
  value.strip.downcase.delete_suffix("s")
end

def search_catalog(markdown, category:, max_price: nil)
  valid_price = max_price.nil? || (max_price.is_a?(Numeric) && max_price.finite? && max_price >= 0)
  if !category.is_a?(String) || category.strip.empty? || category.length > 80 || !valid_price
    raise ArgumentError, "Expected a product category and a valid price limit"
  end

  key = category_key(category)
  rows = markdown.lines.grep(/^\|/).drop(2)
  matches = rows.filter_map do |row|
    _, kind, product, price, attributes, details = row.split("|").map(&:strip)
    next unless category_key(kind) == key

    price_usd = Float(price)
    next if max_price && price_usd > max_price

    {
      "product" => product,
      "price_usd" => price_usd,
      **JSON.parse(attributes),
      "details" => details
    }
  end
  { matches: matches }
end

if $PROGRAM_NAME == __FILE__
  abort "Usage: ruby main.rb <inventory.md> <category> [max-price]" unless ARGV.length.between?(2, 3)

  path, category, limit = ARGV
  max_price = Float(limit) if limit && limit != "null"
  puts JSON.generate(search_catalog(File.read(path), category: category, max_price: max_price))
end
```


</details>

<details>
  <summary>Connect the store tools to a Live session</summary>

Use the browser’s SDP offer to create the session on your server. Use the session ID to open one sideband connection. Keep the same reader for follow-up questions and corrections.

For JavaScript and TypeScript, run `npm install ws@8.23.0` in your Node.js project before importing the store or order examples. The SDK uses `ws` for the sideband connection.

For Python, use Python 3.11 or later and run `python -m pip install 'openai[realtime]'`. For Ruby, run `gem install openai async-websocket`. Both examples use WebSockets for the sideband connection.

For Go, save the inventory example as `main.go` in a module that uses Go 1.26 or later. Install the OpenAI Go SDK with `go get github.com/openai/openai-go/v3@v3.111.0`. Add `"context"`, `"crypto/rand"`, `"github.com/openai/openai-go/v3"`, `"github.com/openai/openai-go/v3/live"`, and `"github.com/openai/openai-go/v3/responses"` to the `import` block. Paste the next three examples after `main`.

The Go, Java, Python, and Ruby examples start a search with a text request. They match the `event_id` of their `response.create` command to the `client_event_id` on `session.delegation.created`.

For a spoken request like the one above, GPT-Live starts the search. Follow the TypeScript example and group incoming calls by `delegation_id` without waiting for a client command ID. Live replays the last three seconds when you reconnect. Keep the same `CatalogProgress` for that session so you can skip calls you already answered by `call_id`.

Create the store session

```typescript
import type OpenAI from "openai";
import { SidebandWS } from "openai/resources/live/sideband/ws";
import { CatalogProgress, catalogHandler, storeSession } from "./store-tool.ts";

export { CatalogProgress };

export function createStoreSession(client: OpenAI, sdp: string) {
  return client.live.create({
    session: storeSession,
    transport: { type: "webrtc", sdp },
  });
}

// After the browser connects, use result.session.id and the same client.
// Create one new CatalogProgress() per session and reuse it across attachments.
export function attachStore(
  client: OpenAI,
  sessionId: string,
  progress: CatalogProgress
) {
  const sideband = new SidebandWS(client, { session_id: sessionId });
  let active = true;
  const { resume, onEvent } = catalogHandler(sideband, progress, () => active);
  function fail() {
    if (!active) return;
    active = false;
    console.error("Store sideband failed. Closing this connection.");
    sideband.close();
  }
  sideband.on("close", () => {
    active = false;
    if (
      Array.from(progress.batches.values()).some(
        (batch) =>
          !batch.ready && (batch.pendingCallIds.size || batch.calls.size)
      )
    ) {
      console.warn(
        "Incomplete catalog lookup. Check the session before restarting it."
      );
    }
    if (progress.unconfirmed.size) {
      console.warn(
        "Catalog submission unconfirmed. Check the session before retrying."
      );
    }
  });
  sideband.on("error", fail);
  sideband.socket.on("open", () => {
    void resume().catch(fail);
  });
  sideband.on("event", (event) => {
    void onEvent(event).catch(fail);
  });
  return sideband;
}
```

```python
import sys
from pathlib import Path

from openai import OpenAI

from store_tool import catalog_tool


def create_store_session(client: OpenAI, sdp_offer: str):
    return client.live.create(
        session={
            "model": "gpt-live-1.1",
            "audio": {"output": {"voice": "marin"}},
            "instructions": (
                "You are Scout, a shopping assistant. Ask what the shopper needs. "
                "Delegate when you know enough. Wait for catalog results before "
                "recommending anything."
            ),
            "delegation": {
                "type": "responses",
                "responses": {
                    "model": "gpt-6-luna",
                    "instructions": (
                        "Use search_catalog with the shopper's category and budget. "
                        "Recommend up to two matches from the results, giving each "
                        "price and why the product fits. If nothing fits, say so."
                    ),
                    "tools": [catalog_tool],
                },
            },
        },
        transport={"type": "webrtc", "sdp": sdp_offer},
    )


if __name__ == "__main__":
    if len(sys.argv) != 3 or sys.argv[1] != "create":
        sys.exit("Usage: store_session.py create <offer.sdp>")
    with OpenAI(max_retries=0) as client:
        result = create_store_session(client, Path(sys.argv[2]).read_bytes().decode())
        # Keep result.session.id on your server. Return the SDP answer to the browser.
        print(result.model_dump_json())
```

```go
func createSession(ctx context.Context, client openai.Client, offer string, config live.MediaSessionConfigParam) (*live.LiveNewResponse, error) {
	return client.Live.New(ctx, live.LiveNewParams{
		Session:   config,
		Transport: live.LiveNewParamsTransport{Sdp: offer},
	})
}

// After the browser connects, pass the session ID returned by createSession.
func attachStore(ctx context.Context, client openai.Client, sessionID string) (*live.SidebandConnection, error) {
	return client.Live.Sideband.Connect(ctx, sessionID, live.SidebandConnectionOptions{})
}
```

```java
import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OkHttpClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;
import com.openai.core.ClientOptions;
import com.openai.core.ObjectMappers;
import com.openai.helpers.LiveSidebandConnection;
import com.openai.models.live.LiveCreateParams;
import com.openai.models.live.LiveCreateResponse;
import java.nio.file.Files;
import java.nio.file.Path;

public final class LiveCourseStoreSessionExample {
  public static LiveCreateResponse createStoreSession(OpenAIClient client, String sdpOffer) {
    return client
        .live()
        .create(
            LiveCreateParams.builder()
                .session(LiveCourseStoreToolExample.storeSession())
                .transport(LiveCreateParams.Transport.builder().sdp(sdpOffer).build())
                .build());
  }

  // After the browser connects, pass the ID from the session creation response.
  public static LiveSidebandConnection attachStore(ClientOptions options, String sessionId) {
    return LiveSidebandConnection.connect(options, sessionId);
  }

}
```

```ruby
require "openai"
require_relative "../store-tool/main"

def create_store_session(client, sdp_offer)
  client.live.create(
    session: store_session,
    transport: {
      type: :webrtc,
      sdp: sdp_offer
    }
  )
end
```


Use the inventory search from the previous example. For JavaScript and TypeScript, save `inventory.md` in a `.store` folder next to the store tool. Return each result with the call ID from the request, then let Responses continue.

Handle catalog searches

```typescript
import type {
  FunctionTool,
  LiveCreateParams,
} from "openai/resources/live/live";
import type { SidebandWS } from "openai/resources/live/sideband/ws";
import type { SidebandServerEvent } from "openai/resources/live/sideband/sideband";
import type { ResponseFunctionToolCall } from "openai/resources/responses/responses";
import fs from "node:fs/promises";
import { searchCatalog } from "./catalog.ts";

export const catalogTool: FunctionTool = {
  type: "function",
  name: "search_catalog",
  description:
    "Search our store catalog by product category and price. Returns matching listings with prices and product details.",
  parameters: {
    type: "object",
    properties: {
      category: {
        type: "string",
        description: "Product category as a singular noun.",
      },
      max_price: {
        type: ["number", "null"],
        description: "Maximum price in USD, or null if no budget was given.",
      },
    },
    required: ["category", "max_price"],
    additionalProperties: false,
  },
  strict: true,
};

export const storeSession: LiveCreateParams["session"] = {
  model: "gpt-live-1.1",
  audio: { output: { voice: "marin" } },
  input: [
    {
      role: "developer",
      content: [
        {
          type: "input_text",
          text: "Greet the shopper now in English. Say you're Scout, their shopping assistant, and ask what they're looking for. Then pause and listen.",
        },
      ],
    },
  ],
  instructions:
    "You are Scout, a friendly shopping assistant. If the shopper only names a product category, ask what they plan to use it for. Keep the question short and open-ended. Delegate to the backend when you know what the shopper needs. Wait for its findings before recommending anything. Briefly explain each option and its price in everyday language.",
  delegation: {
    type: "responses",
    responses: {
      model: "gpt-6-luna",
      instructions:
        "Use search_catalog to find listings for the shopper’s request. Compare the returned details with the shopper’s needs. Recommend up to two matches, giving the price and why each fits. Use only the catalog results. If the shopper revises the search criteria, search again before answering. If nothing fits, say so.",
      tools: [catalogTool],
    },
  },
};

export async function runCatalogCall(call: ResponseFunctionToolCall) {
  if (call.type !== "function_call" || call.name !== catalogTool.name)
    throw new Error("Unexpected tool call");
  const args = JSON.parse(call.arguments);
  const catalog = await fs.readFile(
    new URL("./.store/inventory.md", import.meta.url),
    "utf8"
  );
  return searchCatalog(catalog, args);
}

type CatalogBatch = {
  lastEventId: string;
  outputs: Set<number>;
  pendingCallIds: Set<string>;
  calls: Map<string, ResponseFunctionToolCall>;
  ready: boolean;
};

// Keep only this session's progress. Live replays just three seconds on attachment.
export class CatalogProgress {
  readonly batches = new Map<string, CatalogBatch>();
  readonly sentCallIds = new Set<string>();
  readonly unconfirmed = new Set<string>();
  readonly seenEvents = new Set<string>();
}

export function catalogHandler(
  connection: SidebandWS,
  progress: CatalogProgress,
  isActive: () => boolean
) {
  const { batches, sentCallIds, unconfirmed, seenEvents } = progress;
  // A reconnect can miss the last call even when saved indexes have no gaps.
  // Require replay of the last saved event before continuing an unfinished batch.
  const awaitingReplay = new Set(
    Array.from(batches.values(), (batch) => batch.lastEventId)
  );

  function discardIncomplete(id: string) {
    batches.delete(id);
    console.warn(
      "Incomplete catalog lookup. Check the session before retrying."
    );
  }

  async function submit(id: string, batch: CatalogBatch) {
    for (const call of batch.calls.values()) {
      if (sentCallIds.has(call.call_id)) return;
      let result;
      try {
        result = await runCatalogCall(call);
      } catch {
        result = { error: "Catalog search failed" };
      }
      // The socket may have closed or the batch may have been cancelled.
      if (!isActive() || batches.get(id) !== batch) return;
      if (sentCallIds.has(call.call_id)) return;
      // Live sends no receipt for individual results. Hold the batch from the first send.
      unconfirmed.add(id);
      connection.send({
        type: "response.item.create",
        item: {
          type: "function_call_output",
          call_id: call.call_id,
          output: JSON.stringify(result),
        },
      });
      // A failed send can emit an error without throwing.
      if (!isActive()) return;
      sentCallIds.add(call.call_id);
    }
    if (!isActive() || !batches.delete(id)) return;
    connection.send({ type: "response.create" });
  }

  async function resume() {
    for (const [id, batch] of batches) {
      if (batch.ready && !unconfirmed.has(id)) await submit(id, batch);
    }
  }

  async function onEvent(event: SidebandServerEvent) {
    if (!isActive() || event.type !== "response.event") return;
    const update = event.event;
    const id = event.delegation_id;
    // A delegation can span several responses. Ignore replayed events from earlier ones.
    if (!id) return;
    awaitingReplay.delete(event.event_id);
    if (seenEvents.has(event.event_id)) return;
    if (update.type === "response.created") {
      seenEvents.add(event.event_id);
      unconfirmed.delete(id);
      batches.set(id, {
        lastEventId: event.event_id,
        outputs: new Set(),
        pendingCallIds: new Set(),
        calls: new Map(),
        ready: false,
      });
      return;
    }
    if (
      update.type === "response.failed" ||
      update.type === "response.incomplete" ||
      update.type === "response.cancelled"
    ) {
      seenEvents.add(event.event_id);
      batches.delete(id);
      unconfirmed.delete(id);
      return;
    }
    const batch = batches.get(id);
    if (batch && !batch.ready) {
      if (awaitingReplay.has(batch.lastEventId)) {
        // Earlier deltas may replay before the event we last received.
        if (
          update.type === "response.output_item.done" ||
          update.type === "response.completed"
        ) {
          return discardIncomplete(id);
        }
        return;
      }
      batch.lastEventId = event.event_id;
    }
    if (
      update.type === "response.output_item.added" &&
      isFunctionCall(update.item)
    ) {
      seenEvents.add(event.event_id);
      if (!batch) return discardIncomplete(id);
      // Arguments can be interrupted before output_item.done supplies the full call.
      batch.pendingCallIds.add(update.item.call_id);
      return;
    }
    if (update.type === "response.output_item.done") {
      seenEvents.add(event.event_id);
      if (!batch || typeof update.output_index !== "number") {
        return discardIncomplete(id);
      }
      // Reasoning and messages also occupy output indexes.
      batch.outputs.add(update.output_index);
      if (isFunctionCall(update.item)) {
        batch.pendingCallIds.delete(update.item.call_id);
        if (!sentCallIds.has(update.item.call_id))
          batch.calls.set(update.item.call_id, update.item);
      }
      return;
    }
    if (update.type !== "response.completed") return;
    seenEvents.add(event.event_id);
    if (!batch || batch.ready) return;
    if (batch.pendingCallIds.size) return discardIncomplete(id);
    if (!batch.calls.size) {
      batches.delete(id);
      return;
    }
    // Live clears response.output, so check the indexes received before continuing.
    if (Math.max(...batch.outputs) + 1 !== batch.outputs.size) {
      return discardIncomplete(id);
    }
    batch.ready = true;
    await submit(id, batch);
  }

  return { resume, onEvent };
}

function isFunctionCall(value: unknown): value is ResponseFunctionToolCall {
  return (
    typeof value === "object" &&
    value !== null &&
    "type" in value &&
    value.type === "function_call" &&
    "name" in value &&
    typeof value.name === "string" &&
    "call_id" in value &&
    typeof value.call_id === "string" &&
    "arguments" in value &&
    typeof value.arguments === "string"
  );
}
```

```python
import asyncio
import json
import sys
from collections.abc import Callable
from pathlib import Path
from uuid import uuid4

from openai import AsyncOpenAI
from openai.resources.live.sideband import AsyncSidebandConnection
from openai.types.live.function_tool_param import FunctionToolParam

from catalog import search_catalog

catalog_tool: FunctionToolParam = {
    "type": "function",
    "name": "search_catalog",
    "description": "Search our store catalog by product category and price in USD.",
    "parameters": {
        "type": "object",
        "properties": {
            "category": {
                "type": "string",
                "description": "A singular product category.",
            },
            "max_price": {
                "type": ["number", "null"],
                "description": "Maximum price in USD, or null for no limit.",
            },
        },
        "required": ["category", "max_price"],
        "additionalProperties": False,
    },
    "strict": True,
}


async def run_tool(
    connection: AsyncSidebandConnection,
    request: str,
    name: str,
    lookup: Callable[[dict], dict],
):
    await connection.response.item.create(
        item={
            "type": "message",
            "role": "user",
            "content": [{"type": "input_text", "text": request}],
        }
    )
    # Ignore earlier turns replayed when the sideband attaches.
    command_id = str(uuid4())
    await connection.response.create(event_id=command_id)
    delegation_id = None
    pending = []
    tools = []
    answer = []
    async for event in connection:
        if event.type == "error":
            raise RuntimeError(event.error.message)
        if event.type == "session.delegation.created":
            if (
                event.client_event_id == command_id
                and event.delegation.target == "responses"
            ):
                delegation_id = event.delegation.id
        if (
            event.type != "response.event"
            or delegation_id is None
            or event.delegation_id != delegation_id
        ):
            continue

        update = event.event
        if update["type"] == "response.output_item.done":
            item = update["item"]
            if item["type"] == "function_call":
                if item["name"] != name:
                    raise ValueError("Unexpected tool call")
                pending.append(item)
        elif update["type"] in ("response.failed", "response.incomplete"):
            raise RuntimeError("The delegated response did not complete")
        elif update["type"] == "response.output_text.delta":
            answer.append(update["delta"])
        elif update["type"] == "response.completed":
            if not pending:
                text = "".join(answer)
                if not text:
                    raise RuntimeError(
                        "The delegated response contained no text or tool calls"
                    )
                return {"tools": tools, "answer": text}

            # Discard the preamble and send every result before continuing once.
            answer.clear()
            for call in pending:
                arguments = json.loads(call["arguments"])
                result = lookup(arguments)
                await connection.response.item.create(
                    item={
                        "type": "function_call_output",
                        "call_id": call["call_id"],
                        "output": json.dumps(result),
                    }
                )
                tools.append(
                    {
                        "name": name,
                        "call_id": call["call_id"],
                        "arguments": arguments,
                        "result": result,
                    }
                )
            pending.clear()
            command_id = str(uuid4())
            await connection.response.create(event_id=command_id)
    raise RuntimeError("The sideband disconnected before the answer arrived")


async def search(connection: AsyncSidebandConnection, inventory: str, request: str):
    def lookup(arguments: dict) -> dict:
        try:
            category = arguments["category"]
            limit = arguments["max_price"]
            if not isinstance(category, str) or (
                limit is not None and type(limit) not in (float, int)
            ):
                raise ValueError("Expected a category and a numeric price or null")
            return search_catalog(inventory, category, limit)
        except (KeyError, TypeError, ValueError):
            return {"error": "Catalog search failed"}

    async with asyncio.timeout(45):
        return await run_tool(connection, request, "search_catalog", lookup)


async def main():
    if len(sys.argv) != 5 or sys.argv[1] != "search":
        sys.exit("Usage: store_tool.py search <session-id> <inventory.md> <request>")
    inventory = Path(sys.argv[3]).read_text(encoding="utf-8")
    # Attach once after the browser connects. Await each search on this connection.
    async with AsyncOpenAI() as client:
        async with client.live.sideband.connect(
            session_id=sys.argv[2], max_retries=0
        ) as connection:
            print(json.dumps(await search(connection, inventory, sys.argv[4])))


if __name__ == "__main__":
    asyncio.run(main())
```

```go
func storeSession() live.MediaSessionConfigParam {
	tool := live.FunctionToolParam{
		Name:        "search_catalog",
		Description: openai.String("Search our store catalog by product category and price."),
		Strict:      openai.Bool(true),
		Parameters: map[string]any{
			"type": "object",
			"properties": map[string]any{
				"category":  map[string]any{"type": "string"},
				"max_price": map[string]any{"type": []string{"number", "null"}},
			},
			"required":             []string{"category", "max_price"},
			"additionalProperties": false,
		},
	}
	backend := live.ResponsesDelegationConfigParam{
		Model:        "gpt-6-luna",
		Instructions: openai.String("Use search_catalog with the shopper's category and price limit. Recommend up to two matches from the results. Include the price and why each fits."),
		Tools:        []live.ResponsesDelegationConfigToolUnionParam{{OfFunction: &tool}},
	}
	return live.MediaSessionConfigParam{
		Model:        "gpt-live-1.1",
		Instructions: openai.String("You are Scout, a shopping assistant. Delegate when you know what the shopper needs. Wait for the catalog results before recommending anything."),
		Delegation: live.MediaSessionConfigDelegationUnionParam{
			OfResponses: &live.MediaSessionConfigDelegationResponsesParam{Responses: backend},
		},
	}
}

func catalogLookup(markdown string, arguments string) (any, error) {
	failed := map[string]string{"error": "Catalog search failed"}
	var args struct {
		Category string          `json:"category"`
		MaxPrice json.RawMessage `json:"max_price"`
	}
	if err := json.Unmarshal([]byte(arguments), &args); err != nil {
		return failed, nil
	}
	var price *float64
	if err := json.Unmarshal(args.MaxPrice, &price); err != nil {
		return failed, nil
	}
	matches, err := searchCatalog(markdown, args.Category, price)
	if err != nil {
		return failed, nil
	}
	return map[string]any{"matches": matches}, nil
}

type lookup func(arguments string) (any, error)

type toolResult struct {
	Name      string          `json:"name"`
	CallID    string          `json:"call_id"`
	Arguments json.RawMessage `json:"arguments"`
	Result    any             `json:"result"`
}

type reply struct {
	Tools  []toolResult `json:"tools"`
	Answer string       `json:"answer"`
}

func runTool(ctx context.Context, conn *live.SidebandConnection, request, name string, find lookup) (reply, error) {
	sendItem := func(item responses.ResponseInputItemUnionParam) error {
		return conn.Send(ctx, live.ConnectClientEventUnionParam{
			OfResponseItemCreate: &live.ResponseItemCreateEventParam{Item: item},
		})
	}
	var commandID string
	createResponse := func() error {
		commandID = rand.Text()
		return conn.Send(ctx, live.ConnectClientEventUnionParam{
			OfResponseCreate: &live.ResponseCreateEventParam{EventID: openai.String(commandID)},
		})
	}
	content := responses.ResponseInputMessageContentListParam{responses.ResponseInputContentParamOfInputText(request)}
	message := responses.ResponseInputItemParamOfMessage(content, "user")
	message.OfMessage.Type = "message"
	if err := sendItem(message); err != nil {
		return reply{}, err
	}
	if err := createResponse(); err != nil {
		return reply{}, err
	}

	var delegationID string
	var pending []responses.ResponseFunctionToolCall
	result := reply{Tools: []toolResult{}}
	for {
		event, err := conn.Recv(ctx)
		if err != nil {
			return reply{}, err
		}
		switch event.Type {
		case "error":
			return reply{}, fmt.Errorf("live error: %s", event.AsErrorEvent().Error.Message)
		case "session.closed":
			return reply{}, fmt.Errorf("session closed before the answer")
		case "session.delegation.created":
			created := event.AsDelegationCreatedEvent()
			if created.ClientEventID == commandID && created.Delegation.Target == "responses" {
				delegationID = created.Delegation.ID
			}
			continue
		case "response.event":
		default:
			continue
		}

		// Skip previous turns replayed when the sideband attaches.
		envelope := event.AsResponseEvent()
		if delegationID == "" || envelope.DelegationID != delegationID {
			continue
		}
		var update responses.ResponseStreamEventUnion
		if err := json.Unmarshal([]byte(envelope.JSON.Event.Raw()), &update); err != nil {
			return reply{}, err
		}
		switch update.Type {
		case "response.output_item.done":
			item := update.AsResponseOutputItemDone().Item
			if item.Type == "function_call" {
				call := item.AsFunctionCall()
				if call.Name != name || call.CallID == "" {
					return reply{}, fmt.Errorf("unexpected function call")
				}
				pending = append(pending, call)
			}
		case "response.failed", "response.incomplete":
			return reply{}, fmt.Errorf("the delegated response did not complete")
		case "response.output_text.done":
			result.Answer += update.AsResponseOutputTextDone().Text
		case "response.completed":
			if len(pending) == 0 {
				if result.Answer == "" {
					return reply{}, fmt.Errorf("delegated response contained no text or tool calls")
				}
				return result, nil
			}
			// Drop the preamble. The next response will incorporate the tool results.
			result.Answer = ""
			for _, call := range pending {
				value, err := find(call.Arguments)
				if err != nil {
					return reply{}, err
				}
				data, err := json.Marshal(value)
				if err != nil {
					return reply{}, err
				}
				output := responses.ResponseInputItemParamOfFunctionCallOutput(string(data))
				output.OfFunctionCallOutput.CallID = openai.String(call.CallID)
				if err := sendItem(output); err != nil {
					return reply{}, err
				}
				result.Tools = append(result.Tools, toolResult{name, call.CallID, json.RawMessage(call.Arguments), value})
			}
			pending = nil
			// Continue once, after returning every call's result.
			if err := createResponse(); err != nil {
				return reply{}, err
			}
		}
	}
}
```

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ObjectNode;
import com.openai.core.JsonValue;
import com.openai.core.ObjectMappers;
import com.openai.core.http.WebSocketWriteNotAttempted;
import com.openai.helpers.LiveSidebandConnection;
import com.openai.models.live.FunctionTool;
import com.openai.models.live.MediaSessionConfig;
import com.openai.models.live.ResponseCreateEvent;
import com.openai.models.live.ResponseItemCreateEvent;
import com.openai.models.live.ResponsesDelegationConfig;
import com.openai.models.responses.EasyInputMessage;
import com.openai.models.responses.ResponseInputContent;
import com.openai.models.responses.ResponseInputItem;
import com.openai.models.responses.ResponseInputText;
import java.io.IOException;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.TimeUnit;

public final class LiveCourseStoreToolExample {
  private static final ObjectMapper JSON = ObjectMappers.jsonMapper();

  public static MediaSessionConfig storeSession() {
    var tool =
        FunctionTool.builder()
            .name("search_catalog")
            .description("Search our store catalog by product category and price.")
            .parameters(
                FunctionTool.Parameters.builder()
                    .putAdditionalProperty("type", JsonValue.from("object"))
                    .putAdditionalProperty(
                        "properties",
                        JsonValue.from(
                            Map.of(
                                "category", Map.of("type", "string"),
                                "max_price", Map.of("type", List.of("number", "null")))))
                    .putAdditionalProperty(
                        "required", JsonValue.from(List.of("category", "max_price")))
                    .putAdditionalProperty("additionalProperties", JsonValue.from(false))
                    .build())
            .strict(true)
            .build();
    return MediaSessionConfig.builder()
        .model("gpt-live-1.1")
        .instructions(
            "You are Scout, a shopping assistant. Delegate when you know what the shopper needs. Wait for the catalog results before recommending anything.")
        .responsesDelegation(
            ResponsesDelegationConfig.builder()
                .model("gpt-6-luna")
                .instructions(
                    "Use search_catalog with the shopper's category and price limit. Recommend up to two matches from the results. Include the price and why each fits.")
                .addTool(tool)
                .build())
        .build();
  }

  public static ObjectNode search(LiveSidebandConnection connection, Path inventory, String request)
      throws Exception {
    return runTool(
        connection,
        request,
        "search_catalog",
        arguments -> {
          try {
            var price = arguments.required("max_price");
            if (!price.isNull() && !price.isNumber()) {
              throw new IllegalArgumentException("Expected a numeric max_price or null");
            }
            return LiveCourseCatalogExample.searchCatalog(
                inventory,
                arguments.required("category").asText(),
                price.isNull() ? null : price.decimalValue());
          } catch (IllegalArgumentException invalidLookup) {
            return Map.of("error", "Catalog search failed");
          }
        });
  }

  @FunctionalInterface
  interface Lookup {
    Object find(JsonNode arguments) throws IOException;
  }

  static ObjectNode runTool(
      LiveSidebandConnection connection, String request, String name, Lookup lookup)
      throws Exception {
    var input =
        ResponseItemCreateEvent.builder()
            .item(
                EasyInputMessage.builder()
                    .role(EasyInputMessage.Role.USER)
                    .contentOfResponseInputMessageContentList(
                        List.of(
                            ResponseInputContent.ofInputText(
                                ResponseInputText.builder().text(request).build())))
                    .build())
            .build();
    sendWhenReady(() -> connection.send(input));
    var requestId = UUID.randomUUID().toString();
    var requestEvent = ResponseCreateEvent.builder().eventId(requestId).build();
    sendWhenReady(() -> connection.send(requestEvent));

    String delegationId = null;
    var calls = new ArrayList<JsonNode>();
    var witness = JSON.createObjectNode();
    var tools = witness.putArray("tools");
    var answer = new StringBuilder();
    var deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(45);
    while (System.nanoTime() < deadline) {
      var incoming = connection.receiveAsync().get(45, TimeUnit.SECONDS);
      if (incoming.isErrorEvent()) {
        throw new IllegalStateException(incoming.asErrorEvent().toString());
      }
      // Attaching replays recent events. Only follow the delegation this request started.
      if (delegationId == null && incoming.isSessionDelegationCreated()) {
        JsonNode created = JSON.valueToTree(incoming.asSessionDelegationCreated());
        if (requestId.equals(created.path("client_event_id").asText())
            && "responses".equals(created.at("/delegation/target").asText())) {
          delegationId = created.at("/delegation/id").asText(null);
        }
      }
      if (delegationId == null || !incoming.isResponseEvent()) continue;
      var response = incoming.asResponseEvent();
      if (!delegationId.equals(response.delegationId().orElse(null))) continue;
      JsonNode envelope = JSON.valueToTree(response);
      var update = envelope.path("event");
      switch (update.path("type").asText()) {
        case "response.output_item.done" -> {
          var item = update.path("item");
          if ("function_call".equals(item.path("type").asText())
              && name.equals(item.path("name").asText())) {
            calls.add(item);
          }
        }
        case "response.failed", "response.incomplete" -> {
          throw new IllegalStateException("The delegated response did not complete");
        }
        case "response.output_text.delta" -> answer.append(update.path("delta").asText());
        case "response.completed" -> {
          if (!calls.isEmpty()) {
            for (var call : calls) {
              var arguments = JSON.readTree(call.path("arguments").asText());
              var result = lookup.find(arguments);
              var callId = call.required("call_id").asText();
              var output =
                  ResponseItemCreateEvent.builder()
                      .item(
                          ResponseInputItem.FunctionCallOutput.builder()
                              .callId(callId)
                              .output(JSON.writeValueAsString(result))
                              .build())
                      .build();
              sendWhenReady(() -> connection.send(output));
              var observation = tools.addObject();
              observation.put("name", name);
              observation.put("call_id", callId);
              observation.set("arguments", arguments);
              observation.set("result", JSON.valueToTree(result));
            }
            // Continue the same delegation with a fresh answer after all tool results.
            calls.clear();
            answer.setLength(0);
            sendWhenReady(() -> connection.send(ResponseCreateEvent.builder().build()));
          } else if (answer.isEmpty()) {
            throw new IllegalStateException(
                "The delegated response contained no text or tool calls");
          } else {
            return witness.put("answer", answer.toString());
          }
        }
        default -> {
          // Session events and other Responses updates do not complete a tool call.
        }
      }
    }
    throw new IllegalStateException("Timed out waiting for the delegated response");
  }

  private static void sendWhenReady(Runnable send) throws InterruptedException {
    long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(5);
    while (true) {
      try {
        send.run();
        return;
      } catch (WebSocketWriteNotAttempted.Busy busy) {
        // A busy write was never queued. Other write failures may have been sent.
        if (System.nanoTime() >= deadline) throw busy;
        Thread.sleep(10);
      }
    }
  }

}
```

```ruby
require "openai"
require "json"
require "securerandom"
require "timeout"
require_relative "../catalog/main"

def store_session
  catalog_tool = {
    type: :function,
    name: "search_catalog",
    description: "Search our store catalog by product category and maximum price in USD.",
    parameters: {
      type: "object",
      properties: {
        category: { type: "string" },
        max_price: { type: ["number", "null"] }
      },
      required: %w[category max_price],
      additionalProperties: false
    },
    strict: true
  }

  {
    model: "gpt-live-1.1",
    instructions: "You are Scout, a shopping assistant. Delegate when you know what the shopper needs. Wait for the catalog results before recommending anything.",
    delegation: {
      type: :responses,
      responses: {
        model: "gpt-6-luna",
        instructions: "Use search_catalog with the shopper's category and price limit. Recommend up to two matches from the results. Include the price and why each fits.",
        tools: [catalog_tool]
      }
    }
  }
end

def run_store_tool(connection, request, name)
  connection.send_event(
    type: "response.item.create",
    item: {
      type: "message",
      role: "user",
      content: [
        {
          type: "input_text",
          text: request
        }
      ]
    }
  )
  request_id = SecureRandom.uuid
  connection.send_event(type: "response.create", event_id: request_id)

  Timeout.timeout(45) do
    # A sideband can replay earlier turns. Follow only the delegation we started.
    started = connection.find do |event|
      if event.type == :error
        failed_id = event.error.client_event_id || event.client_event_id
        raise "Live session error" if failed_id.nil? || failed_id == request_id
      end
      event.type == :"session.delegation.created" &&
        event.client_event_id == request_id && event.delegation.target == :responses
    end
    raise "The session ended before delegation" unless started

    calls = []
    tools = []
    answer = +""
    connection.each do |event|
      raise "Live session error" if event.type == :error
      next unless event.type == :"response.event" && event.delegation_id == started.delegation.id

      update = event.event
      case update[:type]
      when "response.output_item.done"
        item = update.fetch(:item)
        next unless item[:type] == "function_call"
        raise "Unexpected tool call" unless item[:name] == name

        calls << item
      when "response.failed", "response.incomplete"
        raise "The delegated response did not complete"
      when "response.output_text.delta"
        answer << update.fetch(:delta)
      when "response.completed"
        if calls.empty?
          raise "The delegated response contained no text or tool calls" if answer.empty?

          return {
            tools: tools,
            answer: answer
          }
        end

        # A response with tool calls can include a preamble. Keep only the final answer.
        answer.clear
        calls.each do |call|
          arguments = JSON.parse(call.fetch(:arguments))
          result = yield arguments
          call_id = call.fetch(:call_id)
          connection.send_event(
            type: "response.item.create",
            item: {
              type: "function_call_output",
              call_id: call_id,
              output: JSON.generate(result)
            }
          )
          tools << {
            name: name,
            call_id: call_id,
            arguments: arguments,
            result: result
          }
        end
        calls.clear
        connection.send_event(type: "response.create")
      end
    end
  end
  raise "The session ended before the answer arrived"
end

def search_store(connection, inventory, request)
  run_store_tool(connection, request, "search_catalog") do |arguments|
    search_catalog(
      inventory,
      category: arguments.fetch("category"),
      max_price: arguments.fetch("max_price")
    )
  rescue ArgumentError, KeyError, TypeError
    { error: "Catalog search failed" }
  end
end
```


For an order lookup, get the customer ID from your application’s authenticated session. Match both the customer ID and the order number before sharing a delivery estimate.

Check the customer’s order

```typescript
import type OpenAI from "openai";
import type { FunctionTool } from "openai/resources/live/live";
import type { SidebandServerEvent } from "openai/resources/live/sideband/sideband";
import { SidebandWS } from "openai/resources/live/sideband/ws";
import type { ResponseFunctionToolCall } from "openai/resources/responses/responses";

type Order = {
  customer_id: string;
  order_number: string;
  estimated_delivery: string;
};

export const orderTool: FunctionTool = {
  type: "function",
  name: "look_up_order",
  description: "Look up a customer's delivery estimate by order number.",
  parameters: {
    type: "object",
    properties: { order_number: { type: "string" } },
    required: ["order_number"],
    additionalProperties: false,
  },
  strict: true,
};

export const orderBackendPrompt =
  "Use look_up_order to check the delivery date. Return the date to the voice assistant.";

// The caller is signed in to your application before the session is created.
export function createOrderSession(client: OpenAI, sdp: string) {
  return client.live.create({
    session: {
      model: "gpt-live-1.1",
      instructions:
        "Delegate to the backend when a caller asks for an order’s delivery date or corrects the order number during a lookup. Do not delegate if the order number is missing. Ask for it first. Wait for the lookup before giving a delivery date.",
      delegation: {
        type: "responses",
        responses: {
          model: "gpt-6-luna",
          instructions: orderBackendPrompt,
          tools: [orderTool],
        },
      },
    },
    transport: { type: "webrtc", sdp },
  });
}

// Pass the same authenticated OpenAI client and the ID from result.session.id.
export function attachOrderServer(client: OpenAI, sessionId: string) {
  return new SidebandWS(client, { session_id: sessionId });
}

// Read each message from the sideband and collect completed order calls.
export function completedOrderCall(event: SidebandServerEvent) {
  if (event.type !== "response.event") return;
  const { type, item } = event.event;
  if (
    type === "response.output_item.done" &&
    typeof item === "object" &&
    item !== null &&
    "type" in item &&
    item.type === "function_call" &&
    "name" in item &&
    item.name === orderTool.name &&
    "call_id" in item &&
    typeof item.call_id === "string" &&
    "arguments" in item &&
    typeof item.arguments === "string"
  ) {
    return {
      type: item.type,
      name: item.name,
      call_id: item.call_id,
      arguments: item.arguments,
    } satisfies ResponseFunctionToolCall;
  }
}

export function lookupDelivery(
  orders: Order[],
  customerId: string,
  orderNumber: string
) {
  const order = orders.find(
    (row) => row.customer_id === customerId && row.order_number === orderNumber
  );
  if (!order) return { error: "Order not found" };
  return {
    order_number: order.order_number,
    estimated_delivery: order.estimated_delivery,
  };
}
// Pass the completed function calls from this backend response.
export function returnOrderResults(
  connection: SidebandWS,
  calls: ResponseFunctionToolCall[],
  customerId: string,
  orders: Order[]
) {
  if (!calls.length) return;
  for (const call of calls) {
    if (call.type !== "function_call" || call.name !== orderTool.name) {
      throw new Error("Unexpected order tool call");
    }
    const { order_number } = JSON.parse(call.arguments);
    const result = lookupDelivery(orders, customerId, order_number);
    connection.send({
      type: "response.item.create",
      item: {
        type: "function_call_output",
        call_id: call.call_id,
        output: JSON.stringify(result),
      },
    });
  }
  connection.send({ type: "response.create" });
}
```

```python
import asyncio
import json
import sys
from pathlib import Path

from openai import AsyncOpenAI
from openai.resources.live.sideband import AsyncSidebandConnection
from openai.types.live.function_tool_param import FunctionToolParam

from store_tool import run_tool

order_tool: FunctionToolParam = {
    "type": "function",
    "name": "look_up_order",
    "description": "Look up a delivery estimate by order number.",
    "parameters": {
        "type": "object",
        "properties": {"order_number": {"type": "string"}},
        "required": ["order_number"],
        "additionalProperties": False,
    },
    "strict": True,
}


async def create_order_session(client: AsyncOpenAI, sdp_offer: str):
    return await client.live.create(
        session={
            "model": "gpt-live-1.1",
            "instructions": (
                "Ask for the order number if missing. Delegate delivery questions "
                "and corrected order numbers. Wait for the lookup before giving a date."
            ),
            "delegation": {
                "type": "responses",
                "responses": {
                    "model": "gpt-6-luna",
                    "instructions": "Use look_up_order to check the delivery date.",
                    "tools": [order_tool],
                },
            },
        },
        transport={"type": "webrtc", "sdp": sdp_offer},
    )


# Await each correction on the same sideband connection for this session.
async def look_up_order(
    connection: AsyncSidebandConnection, request, customer_id, orders
):
    # Take the customer ID from the signed-in session, never from the tool call.
    def lookup(arguments: dict) -> dict:
        number = arguments["order_number"]
        for order in orders:
            if order["customer_id"] == customer_id and order["order_number"] == number:
                return {
                    "order_number": number,
                    "estimated_delivery": order["estimated_delivery"],
                }
        return {"error": "Order not found"}

    async with asyncio.timeout(45):
        return await run_tool(connection, request, "look_up_order", lookup)
```

```go
func orderSession() live.MediaSessionConfigParam {
	tool := live.FunctionToolParam{
		Name:        "look_up_order",
		Description: openai.String("Look up a customer's delivery estimate by order number."),
		Strict:      openai.Bool(true),
		Parameters: map[string]any{
			"type":                 "object",
			"properties":           map[string]any{"order_number": map[string]any{"type": "string"}},
			"required":             []string{"order_number"},
			"additionalProperties": false,
		},
	}
	backend := live.ResponsesDelegationConfigParam{
		Model:        "gpt-6-luna",
		Instructions: openai.String("Use look_up_order to check the delivery date. Return the date to the voice assistant."),
		Tools:        []live.ResponsesDelegationConfigToolUnionParam{{OfFunction: &tool}},
	}
	return live.MediaSessionConfigParam{
		Model:        "gpt-live-1.1",
		Instructions: openai.String("Delegate delivery questions once the caller gives an order number. Ask for the number if missing. Wait for the lookup before giving a date."),
		Delegation: live.MediaSessionConfigDelegationUnionParam{
			OfResponses: &live.MediaSessionConfigDelegationResponsesParam{Responses: backend},
		},
	}
}

type order struct {
	customerID, number, estimatedDelivery string
}

// Pass the authenticated customer's ID from your own application.
func orderLookup(orders []order, customerID string) lookup {
	return func(arguments string) (any, error) {
		var args struct {
			Number string `json:"order_number"`
		}
		if err := json.Unmarshal([]byte(arguments), &args); err != nil {
			return nil, err
		}
		for _, row := range orders {
			if row.customerID == customerID && row.number == args.Number {
				return map[string]string{"order_number": row.number, "estimated_delivery": row.estimatedDelivery}, nil
			}
		}
		return map[string]string{"error": "Order not found"}, nil
	}
}
```

```java
import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OkHttpClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;
import com.openai.core.ClientOptions;
import com.openai.core.JsonValue;
import com.openai.core.ObjectMappers;
import com.openai.helpers.LiveSidebandConnection;
import com.openai.models.live.FunctionTool;
import com.openai.models.live.LiveCreateParams;
import com.openai.models.live.LiveCreateResponse;
import com.openai.models.live.MediaSessionConfig;
import com.openai.models.live.ResponsesDelegationConfig;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;

public final class LiveCourseOrderToolExample {
  public record Order(String customerId, String orderNumber, String estimatedDelivery) {}

  public static LiveCreateResponse createOrderSession(OpenAIClient client, String sdpOffer) {
    var lookup =
        FunctionTool.builder()
            .name("look_up_order")
            .description("Look up a customer's delivery estimate by order number.")
            .parameters(
                FunctionTool.Parameters.builder()
                    .putAdditionalProperty("type", JsonValue.from("object"))
                    .putAdditionalProperty(
                        "properties",
                        JsonValue.from(Map.of("order_number", Map.of("type", "string"))))
                    .putAdditionalProperty("required", JsonValue.from(List.of("order_number")))
                    .putAdditionalProperty("additionalProperties", JsonValue.from(false))
                    .build())
            .strict(true)
            .build();

    return client
        .live()
        .create(
            LiveCreateParams.builder()
                .session(
                    MediaSessionConfig.builder()
                        .model("gpt-live-1.1")
                        .instructions(
                            "Delegate order delivery questions when the caller provides an order number. Wait for the lookup before giving a date.")
                        .responsesDelegation(
                            ResponsesDelegationConfig.builder()
                                .model("gpt-6-luna")
                                .instructions(
                                    "Use look_up_order to find the delivery estimate and return it to the voice assistant.")
                                .addTool(lookup)
                                .build())
                        .build())
                .transport(LiveCreateParams.Transport.builder().sdp(sdpOffer).build())
                .build());
  }

  public static Map<String, String> lookupDelivery(
      List<Order> orders, String customerId, String orderNumber) {
    for (var order : orders) {
      if (order.customerId().equals(customerId) && order.orderNumber().equals(orderNumber)) {
        return Map.of("order_number", orderNumber, "estimated_delivery", order.estimatedDelivery());
      }
    }
    return Map.of("error", "Order not found");
  }

}
```

```ruby
require "openai"
require_relative "../store-tool/main"

def create_order_session(client, sdp_offer)
  order_tool = {
    type: :function,
    name: "look_up_order",
    description: "Look up a customer's delivery estimate by order number.",
    parameters: {
      type: "object",
      properties: { order_number: { type: "string" } },
      required: ["order_number"],
      additionalProperties: false
    },
    strict: true
  }

  client.live.create(
    session: {
      model: "gpt-live-1.1",
      instructions: "Delegate delivery questions when the caller provides an order number. Wait for the lookup before giving a date.",
      delegation: {
        type: :responses,
        responses: {
          model: "gpt-6-luna",
          instructions: "Use look_up_order to check the delivery date. Return the date to the voice assistant.",
          tools: [order_tool]
        }
      }
    },
    transport: {
      type: :webrtc,
      sdp: sdp_offer
    }
  )
end

def check_order(connection, request, customer_id, orders)
  run_store_tool(connection, request, "look_up_order") do |arguments|
    number = arguments.fetch("order_number")
    order = orders.find do |row|
      row[:customer_id] == customer_id && row[:order_number] == number
    end
    if order
      {
        order_number: number,
        estimated_delivery: order.fetch(:estimated_delivery)
      }
    else
      { error: "Order not found" }
    end
  end
end
```


</details>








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



<details>
  <summary>Set the initial context on the server</summary>

Pass a short description of the selected product from your application’s catalog. The server supplies that context as a developer message when it creates the session.

Start a session with page context

```typescript
import type OpenAI from "openai";
import type { LiveCreateParams } from "openai/resources/live/live";
// Build the summary from the store’s own catalog and the shopper’s selection.
export function createContextSession(
  client: OpenAI,
  sdpOffer: string,
  pageContext: string,
  settings: LiveCreateParams["session"] = {
    model: "gpt-live-1.1",
    delegation: {
      type: "responses",
      responses: {
        model: "gpt-6-luna",
        instructions:
          "Use the supplied page context to answer the shopper's request.",
      },
    },
  }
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

```python
import sys
from pathlib import Path

from openai import OpenAI


def create_context_session(client: OpenAI, sdp_offer: str, page_context: str):
    # Build this summary from your own catalog and the shopper's selection.
    return client.live.create(
        session={
            "model": "gpt-live-1.1",
            "input": [
                {
                    "type": "message",
                    "role": "developer",
                    "content": [{"type": "input_text", "text": page_context}],
                }
            ],
            "delegation": {
                "type": "responses",
                "responses": {
                    "model": "gpt-6-luna",
                    "instructions": "Use the page context to answer the shopper's question.",
                },
            },
        },
        transport={"type": "webrtc", "sdp": sdp_offer},
    )


if __name__ == "__main__":
    if len(sys.argv) != 3:
        sys.exit("Usage: context_session.py <offer.sdp> <page-context>")
    with OpenAI(max_retries=0) as client:
        offer = Path(sys.argv[1]).read_bytes().decode()
        print(create_context_session(client, offer, sys.argv[2]).model_dump_json())
```

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/openai/openai-go/v3"
	"github.com/openai/openai-go/v3/live"
	"github.com/openai/openai-go/v3/option"
)

// Build pageContext from the store's own catalog and the shopper's selection.
func createContextSession(ctx context.Context, client openai.Client, offer, pageContext string) (*live.LiveNewResponse, error) {
	backend := live.ResponsesDelegationConfigParam{
		Model:        "gpt-6-luna",
		Instructions: openai.String("Use the supplied page context to answer the shopper's request."),
	}
	return client.Live.New(ctx, live.LiveNewParams{
		Session: live.MediaSessionConfigParam{
			Model: "gpt-live-1.1",
			Delegation: live.MediaSessionConfigDelegationUnionParam{
				OfResponses: &live.MediaSessionConfigDelegationResponsesParam{Responses: backend},
			},
			Input: []live.InitialItemUnionParam{{
				OfDeveloper: &live.InitialItemDeveloperParam{
					Type:    "message",
					Content: []live.InitialItemDeveloperContentParam{{Type: "input_text", Text: pageContext}},
				},
			}},
		},
		Transport: live.LiveNewParamsTransport{Sdp: offer},
	})
}

func main() {
	if len(os.Args) != 3 {
		log.Fatal("Usage: context-session <offer.sdp> <page-context>")
	}
	offer, err := os.ReadFile(os.Args[1])
	if err != nil {
		log.Fatal(err)
	}
	client := openai.NewClient(option.WithMaxRetries(0))
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()
	session, err := createContextSession(ctx, client, string(offer), os.Args[2])
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(session.RawJSON())
}
```

```java
import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;
import com.openai.core.ObjectMappers;
import com.openai.models.live.InitialItem;
import com.openai.models.live.LiveCreateParams;
import com.openai.models.live.LiveCreateResponse;
import com.openai.models.live.MediaSessionConfig;
import com.openai.models.live.ResponsesDelegationConfig;
import java.nio.file.Files;
import java.nio.file.Path;

public final class LiveCourseContextSessionExample {
  public static LiveCreateResponse createContextSession(
      OpenAIClient client, String sdpOffer, String pageContext) {
    return client
        .live()
        .create(
            LiveCreateParams.builder()
                .session(
                    MediaSessionConfig.builder()
                        .model("gpt-live-1.1")
                        .responsesDelegation(
                            ResponsesDelegationConfig.builder()
                                .model("gpt-6-luna")
                                .instructions(
                                    "Use the supplied page context to answer the shopper's request.")
                                .build())
                        .addInput(
                            InitialItem.Developer.builder()
                                .addContent(
                                    InitialItem.Developer.Content.builder()
                                        .text(pageContext)
                                        .build())
                                .build())
                        .build())
                .transport(LiveCreateParams.Transport.builder().sdp(sdpOffer).build())
                .build());
  }

}
```

```ruby
require "openai"

# Build page_context from your own catalog and the shopper's selection.
def create_context_session(client, sdp_offer, page_context)
  client.live.create(
    session: {
      model: "gpt-live-1.1",
      input: [
        {
          type: :message,
          role: :developer,
          content: [
            {
              type: :input_text,
              text: page_context
            }
          ]
        }
      ],
      delegation: {
        type: :responses,
        responses: {
          model: "gpt-6-luna",
          instructions: "Use the supplied page context to answer the shopper's request."
        }
      }
    },
    transport: {
      type: :webrtc,
      sdp: sdp_offer
    }
  )
end
```


</details>

<details>
  <summary>Use TypeScript to share context and follow a search</summary>

Pass the open WebRTC data channel to `shareAccessory` when the shopper selects a product. To ask about a screenshot, send the image and question together before requesting an answer. This step uses Responses delegation, which the TypeScript example enables by default. If you pass your own session settings, set `delegation.type` to `responses` and choose a vision-capable model in `delegation.responses.model`.

Share the selected accessory

```typescript
// Call this when the shopper opens an accessory on the website.
export function shareAccessory(
  channel: RTCDataChannel,
  accessory: { name: string; fit: string },
  eventId: string = crypto.randomUUID()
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


Ask about a screenshot

```typescript
// The session must use Responses delegation with a vision-capable model.
export function addVisualContext(
  channel: RTCDataChannel,
  question: string,
  screenshotUrl: string
) {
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
export function requestAnswer(channel: RTCDataChannel) {
  channel.send(JSON.stringify({ type: "response.create" }));
}
```


To follow a search, start a new session with a fresh SDP offer. Pass the session settings from the web search walkthrough as the fourth argument to `createContextSession`. These settings include `{ type: "web_search" }` in `delegation.responses.tools`. The default settings for the screenshot example leave this tool off.

Use the delegation ID to match each search to its answer. Read the response ID from the completion event and retrieve search results on your server. Keep your API key on the server.

Follow the delegated search

```typescript
import type { ServerEvent } from "openai/resources/live/live";

function isObject(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null;
}

// Call this from the data channel's message handler after parsing the JSON.
export function logDelegationEvent(event: ServerEvent) {
  if (event.type === "session.delegation.created") {
    console.log("Delegation started", event.delegation.id);
  }
  if (event.type !== "response.event") return;
  const update = event.event;

  if (
    update.type === "response.output_item.done" &&
    isObject(update.item) &&
    update.item.type === "web_search_call" &&
    isObject(update.item.action) &&
    update.item.action.type === "search"
  ) {
    const { query, queries } = update.item.action;
    console.log(
      "Search queries",
      event.delegation_id,
      queries ?? (query ? [query] : [])
    );
  }

  if (
    update.type === "response.output_text.done" &&
    typeof update.text === "string"
  ) {
    console.log("Written answer", event.delegation_id, update.text);
  }
}
```


Read citations and retrieve search results

```typescript
import type OpenAI from "openai";
import type { ServerEvent } from "openai/resources/live/live";

function isObject(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null;
}

// Run on your server. Keep the API key here.
export async function readSearchResults(client: OpenAI, responseId: string) {
  const response = await client.responses.retrieve(responseId, {
    include: ["web_search_call.results"],
  });
  return response.output.flatMap((item) =>
    item.type === "web_search_call" &&
    "results" in item &&
    Array.isArray(item.results)
      ? item.results
      : []
  );
}

// Run in your browser's data channel message handler.
export function readUpdate(event: ServerEvent) {
  if (event.type !== "response.event") return;
  const update = event.event;
  if (
    update.type === "response.output_text.annotation.added" &&
    isObject(update.annotation) &&
    update.annotation.type === "url_citation"
  ) {
    return { citation: update.annotation };
  }
  if (
    update.type === "response.output_text.done" &&
    typeof update.text === "string"
  )
    return { answer: update.text };
  if (
    update.type === "response.completed" &&
    isObject(update.response) &&
    typeof update.response.id === "string"
  )
    return { responseId: update.response.id };
}
// Verify prices against the cited listings in the text results.
// Only show a photo if this response returned a matching image.
```


</details>

### Try it yourself

Use the prompt below to build your own shopping assistant with Codex. Try the same request with each tool and follow the events to see how GPT-Live and Responses work together.



**Build the shopping assistant:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run a voice shopping assistant with GPT-Live and built-in Responses delegation. Let me try the same shopping question first with web search, then with a custom tool that searches the store’s catalog. Show the actual events alongside the conversation so I can follow the handoff to Responses, see the tool call, and hear GPT-Live answer when the result comes back.

Lesson 5: https://developers.openai.com/api/training/gpt-live/5-built-in-delegation-with-responses.md
```
