# Decisions API

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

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
