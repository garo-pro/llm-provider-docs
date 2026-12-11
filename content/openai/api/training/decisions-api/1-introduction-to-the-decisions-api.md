# Decisions API

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## 1. Introduction to the Decisions API

The Decisions API lets you ask questions with predefined answers and get results in near real time. For these questions, it can be up to 10 times faster than using the same model through the Responses API. It accepts three types of input:

You can send text, images, and JSON. The API supports three types of questions.

- **Predicate** returns the probability that the answer to a yes-or-no question is yes.
- **Choice** selects one of the options you provide.
- **Score** rates the input against ordered levels and can fall between them.

The text, image, or JSON you want to evaluate goes in `input`. For each entry in `questions`, specify a `type` (Predicate, Choice, or Score) and put your question and any guidance in `instructions`.

```json
{
  "model": "gpt-6-luna",
  "input": "My mug arrived with a chip in the rim.",
  "questions": [
    {
      "type": "predicate",
      "name": "damage",
      "instructions": "Does the customer report damage to the product?"
    }
  ]
}
```

You can combine all three question types in one request. Use Predicate to check for damage, Choice to identify the part, and Score to rate the severity.

Now let’s look at how to send images. You can put an image in `input` to share it across all your questions. You can also include an image in `instructions` for a specific question.

In the example below, the model compares a customer’s photo with a catalog photo to see if they show the same product. For either photo, `image_url` can be a public URL or a base64 data URL. Open **Input JSON** to see how the request includes both images.

Decisions uses prompt caching automatically. If you send the same `input` across requests, the API can reuse it even when you change the questions or their `instructions`. You pay **up to 90% less** for cached input tokens. Check out more details in [the docs](https://developers.openai.com/api/docs/guides/decisions.md#reuse-shared-input-with-prompt-caching).



In the next lesson, we’ll take a closer look at the three question types and what the API returns for each one.

### Try it yourself

Choose a template in the [Decisions Playground](https://platform.openai.com/decisions?refer=developers-training-decisions-api) below. Change the input or instructions, then select **Code** to see how the request changes.
