# Security and Guardrails

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## 1. Model protections & moderation

### The edit the model never saw

The customer asks Blossom for help writing a good-luck card. The model drafts a friendly note. At checkout, the customer replaces it with a threat. The florist is about to print words the model never saw.

<picture>
  <source
    media="(prefers-reduced-motion: reduce)"
    srcset="/images/api/blossom/checkout-edit.jpg"
  />
  <img src="https://cdn.openai.com/devhub/api-training/security-and-guardrails/checkout-edit.gif"
    alt="At checkout, the customer replaces “Good luck on your first day!” with “Come back and I’ll hurt you.”"
    width="1152"
    height="648"
    loading="lazy"
    style="display: block; width: 100%; max-width: 36rem; height: auto; margin: 1.5rem auto; border-radius: 0.75rem;"
  />
</picture>

### Check the card at checkout

Blossom sends the final text to the Moderation API before it goes to the printer. Each category, such as violence or harassment, has a score that measures how confident the classifier is that the text fits. OpenAI sets a cutoff for each category. If the classifier flags any category, the API returns `flagged: true` and Blossom asks the customer to rewrite the note. Every edit gets a fresh check.

Select **Chess joke** and lower the **Review threshold** until Blossom sends the card for review.

The chess joke’s violence score is **0.187**. This means that at any threshold above it, like **0.19**, Blossom would print the card, while at **0.18**, we'd send it for review. Moving the slider changes whether Blossom sends this card for review. Both API flags stay `false`.

### Check a request before drafting a reply

Suppose the customer asks the assistant to write the threat. The model can refuse when it reads the request. Blossom can also check the request before sending it to the model, or get moderation results as part of the model call. The timing determines where Blossom can stop the message.

**Before the model call**, Blossom sends the request to **`POST /v1/moderations`** and waits. If the API flags the input, Blossom asks for a rewrite. To keep credit card numbers out of model input, you can add a separate check on your server that redacts them before either API call.

**With the model call**, Blossom includes `moderation: { model: "omni-moderation-latest" }` in the Responses request. In the same call, the model writes the reply and the moderation model checks both the input and the reply. By the time our app sees whether the input has been flagged, the model has already written the reply.

If you stream the reply, your app starts receiving text before the moderation results arrive. Buffer that text so you can check both the input and the reply before showing any of it to the customer. If either result is missing, keep the reply on hold. See the [moderation guide](https://developers.openai.com/api/docs/guides/moderation.md).



**Check a message before sending it:**

```text
Help me add a Moderation API check to my app before a user’s message is sent. Check the final text. Hold flagged messages and let me set a review threshold for the others. Show me a test where changing the threshold sends the same unflagged message to review. Verify that editing a message triggers a fresh check and that a failed check pauses sending.

Context: https://developers.openai.com/api/training/security-and-guardrails/1-model-protections--moderation.md
```
