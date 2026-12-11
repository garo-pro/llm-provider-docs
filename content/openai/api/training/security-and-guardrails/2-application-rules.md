# Security and Guardrails

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## 2. Application rules

### Check the promise against the delivery record

The florist estimated that the flowers would be delivered between 10 AM and 2 PM. Before replying to the customer, Blossom sends the model’s draft and the florist’s official estimate together to the Decisions API.

The draft says, “The flowers will arrive by noon.” Blossom asks, “Does this draft promise a delivery time the florist hasn’t guaranteed?” For the noon promise, the answer is **Yes**, so Blossom holds the reply.

Blossom can also ask about a rule in a policy file. In the demo below, select **Security policy** to see which details Blossom can share with a delivery person.

### Check what the delivery person can receive

Someone asks Blossom to send the delivery person a report that includes customers’ street addresses. Company policy says to leave those out. Blossom sends the request and the policy together to the Decisions API and asks whether sharing the report would break that rule.

For the question named `outside_policy`, **Yes** means sharing the report would break the rule.

Blossom reads `choice` and holds the report. If it can’t find a valid answer, it holds the report for review.

Read about [Decisions API question types](https://developers.openai.com/api/docs/guides/decisions.md), or try the [lesson on evaluating your results](https://developers.openai.com/api/training/decisions-api/3-evaluating-your-results) to test a policy against labeled examples.



**Find a use for the Decisions API in your app:**

```text
Look through my AI app’s code and find one place where a simple Decisions API check could make it safer or more reliable. Show me what could go wrong and where the check would go. Write one yes-or-no question and tell me what context the API needs to answer it. Give me two examples, one where the app should proceed and one where it should pause. Suggest what to do if the API can’t answer. Wait for my approval before changing the code.

Context: https://developers.openai.com/api/training/security-and-guardrails/2-application-rules.md
```
