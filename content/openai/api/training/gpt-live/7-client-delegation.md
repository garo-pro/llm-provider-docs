# GPT-Live

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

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
