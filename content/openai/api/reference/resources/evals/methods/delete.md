> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## Delete an eval

**delete** `/evals/{eval_id}`

Delete an evaluation.

The Evals API shut down on November 30, 2026.
[Migrate to Promptfoo](/cookbook/examples/evaluation/moving-from-openai-evals-to-promptfoo).

### Path Parameters

- `eval_id: string`

  The ID of the evaluation to delete.

### Returns

- `deleted: boolean`

- `eval_id: string`

- `object: string`
