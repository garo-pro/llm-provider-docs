# Decisions API

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Learn how to use the Decisions API to classify information, check whether it meets your criteria, and score it on a scale you define.

## What you'll need

- An OpenAI [API key](https://platform.openai.com/api-keys?refer=developers-training-decisions-api) if you’d like to send your own requests.

## What you'll learn

- The three question types the Decisions API supports and when to use each one.
- How to turn the model’s answers into decisions in your application.
- How to evaluate the results and improve your instructions.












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

## 2. Predicate, Choice, and Score

In this lesson, you’ll learn when to use each of the three question types in the Decisions API—Predicate, Choice, and Score.

With Predicate, you can ask whether a photo shows damage. The API returned 0.05 for the vase, 0.74 for the bowl, and 1.00 for the mug. At a threshold of 0.80, the app flags only the mug for review. At 0.60, it flags the bowl too. You might choose a lower threshold if someone reviews the photos, or a higher one if your application automatically hides flagged listings.

With Choice, you give the model a set of categories and ask it to select one. You can add a short description to each category to help the model tell them apart. The API returns the selected category, a probability for each category, and a separate confidence score.

For example, you can ask which team should respond to a customer’s message. Include **Other** for messages that don’t fit any of the categories. Your application can use the confidence score to decide whether to route the message automatically to the selected team or send it for review.

With Score, you define levels on a scale. For example, you can rate the urgency of the same support request as Low, Medium, or High. You can ask both questions in one API call.

In the checkout example, the API selected Technical support and returned an urgency score of 1.99 out of 2. The model assigned a 1% probability to Medium (1) and 99% to High (2). The weighted average is 1.99. Both answers include the probabilities and a separate confidence value.



In the next lesson, we’ll look at how you can evaluate the model’s answers and use the results to improve your instructions.

### Try it yourself

You can use the Codex prompt at the end of this lesson to build three interactive applications with the Decisions API, one for each question type. The recordings and preset examples below give you a sense of how each one works.

To build them yourself, [download the ChatGPT desktop app](https://chatgpt.com/download/) and [install the OpenAI Developers plugin](codex://plugins/install/openai-developers?marketplace=openai-curated). Then open the prompt below in Codex. The plugin can help you set up your API key and run the apps locally.



**Build with the Decisions API:**

```text
[@OpenAI Developers](plugin://openai-developers@openai-curated), build and run these browser apps locally with the Decisions API. Make all API calls from the server and read the API key from the OPENAI_API_KEY environment variable. Keep the key out of the browser.

Find Waldo. Let me move and resize a frame over a crowded illustration or have it scan automatically. For each crop, use Predicate to ask, “Is Waldo visible?” Describe his round glasses, red-and-white hat, and red-and-white striped shirt in the instructions. Show a close-up of the crop alongside the scene, with the probability of “yes” and the response time.

Pictionary. Draw a jellyfish, a parachute, or an umbrella one stroke at a time. After each stroke, use Choice to guess between those three objects and a mushroom. Update all four probability bars and show how long the request took. Let me replay the sketches or draw my own.

Photo search. Start with nine photos of the Italian coast. Let me describe a photo in my own words, like “a boat at sunset” or “dinner at sunset.” Use Score to rate each photo as no match (0), partial match (1), or close match (2). Show each photo’s score and sort the photos from highest to lowest score.

Context: https://developers.openai.com/api/training/decisions-api/2-predicate-choice-and-score.md
```

## 3. Evaluating your results

Now let’s look at how you can evaluate the model’s output. Start with the kinds of inputs your application will receive and label each one with the answer you’d expect.

For Predicate, include both “yes” and “no” examples, like photos of damaged and intact products. For Choice, cover every category, including Other. For Score, include requests at each level of urgency.

Split the labeled examples into two sets. Use the first to compare different instructions and choose thresholds. Save the second, your holdout set, for the final evaluation so you can see how well those choices work on new examples.

Let’s walk through the metrics for each question type using a few illustrative predictions.

- **Predicate.** If 90% of your photos show undamaged products, a system that always says “no damage” is 90% accurate. It also misses every damaged product. Precision tells you what fraction of flagged products have damage. Recall tells you what fraction of damaged products you flagged. F1 combines precision and recall, giving both equal weight. Compare all three metrics as you adjust the threshold.
- **Choice.** Calculate F1 for each team. Macro F1 averages those scores with equal weight. Scores of 1, 0.5, 0.5, and 1 give a macro F1 of 0.75. A confusion matrix shows which teams the model mixes up. Here, the model sent two Account access requests to Technical support. As you’ll see below, you can use errors like these to refine your instructions.
- **Score.** Mean absolute error (MAE) averages the distances between model scores and human ratings. Errors of 0.2, 0.9, and 0.1 give an MAE of 0.40 points.

#### Refining your instructions

Once you’ve identified a pattern in the errors, you can use it to refine your question.

For **Predicate**, be explicit about what counts as a “yes.” If the model flags intact products in damaged boxes, you can add “Ignore damage to the packaging” to `instructions`.

For **Choice**, use the descriptions to help the model tell similar options apart. For example, include broken password reset links in the `description` for Account access and exclude sign-in issues from Technical support.

For **Score**, use the descriptions to spell out what separates one level from the next. In our example, the key difference between Medium and High is whether the customer has a workaround.

- Medium. Work is disrupted, **but there’s a workaround**.
- High. A critical task is blocked with **no workaround**.

For any of the three question types, you can also add labeled examples to `instructions`. Pick cases the model often confuses and briefly explain why you chose each label.

- “Our label printer is down. We’re using the one upstairs for now.” → Medium, because the team has a workaround.
- “Our only label printer is down and we have 50 orders waiting for pickup.” → High, because there’s no workaround and the team can’t ship orders.

After each change, rerun the same evaluation to check that you’ve fixed the original errors without introducing new ones. Along with your quality metrics, you may want to track cost and latency.

Once you’ve finished tuning your instructions and thresholds, use your holdout set for the final evaluation. As you find errors in production, keep adding those cases to your evaluation set.



That’s a wrap on the Decisions API training! You used Choice and Score to decide where to send a support request and how urgently it needed a reply. With Predicate, you saw how lowering the threshold caught more damaged items and sent more photos for review.

Try it with a decision your app makes today. Pick a few examples where you know the right answer, then use them to check how well your instructions work.

Building a voice agent? See how to [use the Decisions API during a conversation](https://developers.openai.com/api/training/gpt-live/6-built-in-delegation-with-decisions) in the GPT-Live training.