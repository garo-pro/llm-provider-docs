# Decisions API

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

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
