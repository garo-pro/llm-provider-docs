# Shared

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## Domain Types

### All Models

- `AllModels = string or "gpt-6.3-astra" or "gpt-6-astra" or "gpt-6.2-astra" or 17 more or "gpt-5.5-pro" or "gpt-5.5-pro-2026-04-23" or "gpt-5.6-cyber" or 13 more`

  - `string`

  - `"gpt-6.3-astra" or "gpt-6-astra" or "gpt-6.2-astra" or 17 more`

    - `"gpt-6.3-astra"`

    - `"gpt-6-astra"`

    - `"gpt-6.2-astra"`

    - `"gpt-6.1-sol"`

    - `"gpt-6.2-sol"`

    - `"gpt-6.1-terra"`

    - `"gpt-6-sol"`

    - `"gpt-6-luna"`

    - `"gpt-5.6-sol"`

    - `"gpt-5.6-terra"`

    - `"gpt-5.6-luna"`

    - `"gpt-5.5"`

    - `"gpt-5.5-2026-04-23"`

    - `"gpt-5.4"`

    - `"gpt-5.4-mini"`

    - `"gpt-5.4-mini-2026-03-17"`

    - `"gpt-5.2"`

    - `"gpt-5.2-2025-12-11"`

    - `"gpt-5.2-pro"`

    - `"gpt-5.2-pro-2025-12-11"`

  - `ResponsesOnlyModel = "gpt-5.5-pro" or "gpt-5.5-pro-2026-04-23" or "gpt-5.6-cyber" or 13 more`

    - `"gpt-5.5-pro"`

    - `"gpt-5.5-pro-2026-04-23"`

    - `"gpt-5.6-cyber"`

    - `"gpt-6-cyber"`

    - `"gpt-6.2-cyber"`

    - `"gpt-rosalind-research"`

    - `"gpt-6-rosalind"`

    - `"gpt-6.2-astra-law"`

    - `"gpt-6.3-astra-law"`

    - `"gpt-6-astra-healthcare"`

    - `"gpt-6.1-sol-healthcare"`

    - `"gpt-6.2-astra-healthcare"`

    - `"gpt-6.2-sol-healthcare"`

    - `"gpt-6.3-astra-healthcare"`

    - `"gpt-6.1-terra-healthcare"`

    - `"gpt-6-luna-healthcare"`

### Comparison Filter

- `ComparisonFilter object { key, type, value }`

  A filter used to compare a specified attribute key to a given value using a defined comparison operation.

  - `key: string`

    The key to compare against the value.

  - `type: "eq" or "ne" or "gt" or 5 more (default: "eq")`

    Specifies the comparison operator: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`.

    - `eq`: equals
    - `ne`: not equal
    - `gt`: greater than
    - `gte`: greater than or equal
    - `lt`: less than
    - `lte`: less than or equal
    - `in`: in
    - `nin`: not in

    - `"eq"`

    - `"ne"`

    - `"gt"`

    - `"gte"`

    - `"lt"`

    - `"lte"`

    - `"in"`

    - `"nin"`

  - `value: string or number or boolean or array of string or number`

    The value to compare against the attribute key; supports string, number, or boolean types.

    - `string`

    - `number`

    - `boolean`

    - `array of string or number`

      - `string`

      - `number`

### Compound Filter

- `CompoundFilter object { filters, type }`

  Combine multiple filters using `and` or `or`.

  - `filters: array of ComparisonFilter or CompoundFilter`

    Array of filters to combine. Items can be `ComparisonFilter` or `CompoundFilter`.

    - `ComparisonFilter object { key, type, value }`

      A filter used to compare a specified attribute key to a given value using a defined comparison operation.

      - `key: string`

        The key to compare against the value.

      - `type: "eq" or "ne" or "gt" or 5 more (default: "eq")`

        Specifies the comparison operator: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`.

        - `eq`: equals
        - `ne`: not equal
        - `gt`: greater than
        - `gte`: greater than or equal
        - `lt`: less than
        - `lte`: less than or equal
        - `in`: in
        - `nin`: not in

        - `"eq"`

        - `"ne"`

        - `"gt"`

        - `"gte"`

        - `"lt"`

        - `"lte"`

        - `"in"`

        - `"nin"`

      - `value: string or number or boolean or array of string or number`

        The value to compare against the attribute key; supports string, number, or boolean types.

        - `string`

        - `number`

        - `boolean`

        - `array of string or number`

          - `string`

          - `number`

    - `CompoundFilter object { filters, type }`

      Combine multiple filters using `and` or `or`.

  - `type: "and" or "or"`

    Type of operation: `and` or `or`.

    - `"and"`

    - `"or"`

### Custom Tool Input Format

- `CustomToolInputFormat = Text { type }  or Grammar { definition, syntax, type }`

  The input format for the custom tool. Default is unconstrained text.

  - `Text object { type }`

    Unconstrained free-form text.

    - `type: "text" (default: "text")`

      Unconstrained text format. Always `text`.

      - `"text"`

  - `Grammar object { definition, syntax, type }`

    A grammar defined by the user.

    - `definition: string`

      The grammar definition.

    - `syntax: "lark" or "regex"`

      The syntax of the grammar definition. One of `lark` or `regex`.

      - `"lark"`

      - `"regex"`

    - `type: "grammar" (default: "grammar")`

      Grammar format. Always `grammar`.

      - `"grammar"`

### Decision Input JSON

- `DecisionInputJSON object { data, type }`

  A JSON object or an array of objects rendered as text. Nested values may be any JSON value. Limited to 32 container levels, 10,000 values, and 256 KiB of compact UTF-8 JSON.

  - `data: map[unknown] or array of map[unknown]`

    - `map[unknown]`

    - `array of map[unknown]`

      `minItems: 0`

  - `type: "input_json" (default: "input_json")`

    - `"input_json"`

### Decision Question Input Image

- `DecisionQuestionInputImage object { image_url, type, detail }`

  An image provided as a base64 data URL or a publicly accessible HTTP(S) URL. File IDs are not supported.

  - `image_url: string`

    A base64-encoded image in a data URL or a publicly accessible HTTP(S) image URL.

    `pattern: ^(data:|https?://)`, `minLength: 0`, `maxLength: 1073741824`

  - `type: "input_image" (default: "input_image")`

    - `"input_image"`

  - `detail: optional "low" or "high" or "auto" or "original" or null (default: "auto")`

    The image detail level, using the selected model's image profile. Defaults to auto.

    - `"low"`

    - `"high"`

    - `"auto"`

    - `"original"`

### Decision Question Input Part

- `DecisionQuestionInputPart = DecisionQuestionInputText or DecisionQuestionInputImage or DecisionInputJSON`

  A text, image, or JSON content part in a question instruction.

  - `DecisionQuestionInputText object { text, type }`

    - `text: string`

      `minLength: 0`, `maxLength: 10485760`

    - `type: "input_text" (default: "input_text")`

      - `"input_text"`

  - `DecisionQuestionInputImage object { image_url, type, detail }`

    An image provided as a base64 data URL or a publicly accessible HTTP(S) URL. File IDs are not supported.

    - `image_url: string`

      A base64-encoded image in a data URL or a publicly accessible HTTP(S) image URL.

      `pattern: ^(data:|https?://)`, `minLength: 0`, `maxLength: 1073741824`

    - `type: "input_image" (default: "input_image")`

      - `"input_image"`

    - `detail: optional "low" or "high" or "auto" or "original" or null (default: "auto")`

      The image detail level, using the selected model's image profile. Defaults to auto.

      - `"low"`

      - `"high"`

      - `"auto"`

      - `"original"`

  - `DecisionInputJSON object { data, type }`

    A JSON object or an array of objects rendered as text. Nested values may be any JSON value. Limited to 32 container levels, 10,000 values, and 256 KiB of compact UTF-8 JSON.

    - `data: map[unknown] or array of map[unknown]`

      - `map[unknown]`

      - `array of map[unknown]`

        `minItems: 0`

    - `type: "input_json" (default: "input_json")`

      - `"input_json"`

### Decision Question Input Text

- `DecisionQuestionInputText object { text, type }`

  - `text: string`

    `minLength: 0`, `maxLength: 10485760`

  - `type: "input_text" (default: "input_text")`

    - `"input_text"`

### Error Object

- `ErrorObject object { code, message, param, 2 more }`

  - `code: string or null`

  - `message: string`

  - `param: string or null`

  - `type: string`

  - `misalignment: optional object { detailed_explanation, error_type, review_target, steer }`

    - `detailed_explanation: optional string`

      The public explanation for this block.

    - `error_type: optional string or "potentially_unintended_data_transfer" or "potentially_unintended_data_access" or "potentially_unintended_destructive_activity" or "other"`

      An optional classification; clients must accept additional values.

      - `string`

      - `SafetyAlertErrorType = "potentially_unintended_data_transfer" or "potentially_unintended_data_access" or "potentially_unintended_destructive_activity" or "other"`

        An optional classification; clients must accept additional values.

        - `"potentially_unintended_data_transfer"`

        - `"potentially_unintended_data_access"`

        - `"potentially_unintended_destructive_activity"`

        - `"other"`

    - `review_target: optional string or null`

      An opaque target for explicitly continuing this review, or null when unavailable.

      `pattern: ^[A-Za-z0-9._~:-]+$`, `minLength: 1`, `maxLength: 96`

    - `steer: optional object { message }`

      An optional public continuation instruction.

      - `message: string`

        The public continuation instruction.

### Function Definition

- `FunctionDefinition object { name, description, parameters, strict }`

  - `name: string`

    The name of the function to be called. Must be a-z, A-Z, 0-9, or contain underscores and dashes, with a maximum length of 64.

  - `description: optional string`

    A description of what the function does, used by the model to choose when and how to call the function.

  - `parameters: optional FunctionParameters`

    The parameters the functions accepts, described as a JSON Schema object. See the [guide](/api/docs/guides/function-calling) for examples, and the [JSON Schema reference](https://json-schema.org/understanding-json-schema/) for documentation about the format.

    Omitting `parameters` defines a function with an empty parameter list.

  - `strict: optional boolean or null (default: false)`

    Whether to enable strict schema adherence when generating the function call. If set to true, the model will follow the exact schema defined in the `parameters` field. Only a subset of JSON Schema is supported when `strict` is `true`. Learn more about Structured Outputs in the [function calling guide](/api/docs/guides/function-calling).

### Function Parameters

- `FunctionParameters = map[unknown]`

  The parameters the functions accepts, described as a JSON Schema object. See the [guide](/api/docs/guides/function-calling) for examples, and the [JSON Schema reference](https://json-schema.org/understanding-json-schema/) for documentation about the format.

  Omitting `parameters` defines a function with an empty parameter list.

### Metadata

- `Metadata = map[string]`

  Set of 16 key-value pairs that can be attached to an object. This can be
  useful for storing additional information about the object in a structured
  format.

  Keys are strings with a maximum length of 64 characters. Values are strings
  with a maximum length of 512 characters.

### Reasoning

- `Reasoning object { context, effort, experimental, 3 more }`

  Configuration options for
  [reasoning models](/api/docs/guides/reasoning).

  - `context: optional "auto" or "current_turn" or "all_turns" or null`

    Controls which reasoning items are rendered back to the model on later turns.
    If omitted or set to `auto`, the model determines the context mode. The
    `gpt-5.6` model family defaults to `all_turns`; earlier models default to
    `current_turn`.

    When returned on a response, this is the effective reasoning context mode
    used for the response.

    - `"auto"`

    - `"current_turn"`

    - `"all_turns"`

  - `effort: optional ReasoningEffort or null (default: "medium")`

    Controls how much the model reasons. Lower effort can reduce latency and
    reasoning token use. Supported values and defaults depend on the model
    and API. Values can include `none`, `minimal`, `low`, `medium`, `high`,
    `xhigh`, and `max`.

    The schema lists `medium` as the default. If you omit this field, the
    model's default can be `none`. If you need `medium`, set it explicitly
    when supported. A client that inserts `medium` can enable reasoning and
    cause the API to reject a custom `temperature` or `top_p`.

    When creating a response, use `reasoning.effort`. In Chat Completions,
    use `reasoning_effort`. The same model can accept `max` on Responses
    and reject it on Chat Completions. Chat Completions can reject an
    explicit `null`. See the
    [reasoning effort examples](/api/docs/guides/reasoning#reasoning-effort).

    - `"none"`

    - `"minimal"`

    - `"low"`

    - `"medium"`

    - `"high"`

    - `"xhigh"`

    - `"max"`

  - `experimental: optional object { persistent }`

    Experimental reasoning capabilities.

    - `persistent: optional object { deadline }`

      To enable persistent reasoning, set `deadline` to `"24h"`, enable the `clock` tool, and omit `reasoning.effort` or set it to null. Tool results and mid-turn instructions keep the existing deadline. A new user turn after a final answer starts another 24 hours.

      - `deadline: "24h"`

        Allow up to 24 hours for the turn, including time spent waiting for tools. The `reasoning_deadline` item records the exact UTC cutoff.

        - `"24h"`

  - `generate_summary: optional "auto" or "concise" or "detailed" or null`

    **Deprecated:** use `summary` instead.

    A summary of the reasoning performed by the model. This can be
    useful for debugging and understanding the model's reasoning process.
    One of `auto`, `concise`, or `detailed`.

    - `"auto"`

    - `"concise"`

    - `"detailed"`

  - `mode: optional string or "standard" or "pro"`

    Controls the reasoning execution mode for the request. Some models
    support only `standard`. With those models, omit `reasoning.mode`
    to use the default. See
    [reasoning modes](/api/docs/guides/reasoning#reasoning-mode).

    When returned on a response, this is the effective execution mode.

    - `string`

    - `"standard" or "pro"`

      Controls the reasoning execution mode for the request. Some models
      support only `standard`. With those models, omit `reasoning.mode`
      to use the default. See
      [reasoning modes](/api/docs/guides/reasoning#reasoning-mode).

      When returned on a response, this is the effective execution mode.

      - `"standard"`

      - `"pro"`

  - `summary: optional "auto" or "concise" or "detailed" or null`

    A summary of the reasoning performed by the model. This can be
    useful for debugging and understanding the model's reasoning process.
    One of `auto`, `concise`, or `detailed`.

    Summary formats vary by model. Use `auto` to select the most detailed supported summary.

    - `"auto"`

    - `"concise"`

    - `"detailed"`

### Reasoning Effort

- `ReasoningEffort = "none" or "minimal" or "low" or 4 more`

  Controls how much the model reasons. Lower effort can reduce latency and
  reasoning token use. Supported values and defaults depend on the model
  and API. Values can include `none`, `minimal`, `low`, `medium`, `high`,
  `xhigh`, and `max`.

  The schema lists `medium` as the default. If you omit this field, the
  model's default can be `none`. If you need `medium`, set it explicitly
  when supported. A client that inserts `medium` can enable reasoning and
  cause the API to reject a custom `temperature` or `top_p`.

  When creating a response, use `reasoning.effort`. In Chat Completions,
  use `reasoning_effort`. The same model can accept `max` on Responses
  and reject it on Chat Completions. Chat Completions can reject an
  explicit `null`. See the
  [reasoning effort examples](/api/docs/guides/reasoning#reasoning-effort).

  - `"none"`

  - `"minimal"`

  - `"low"`

  - `"medium"`

  - `"high"`

  - `"xhigh"`

  - `"max"`

### Response Format JSON Object

- `ResponseFormatJSONObject object { type }`

  JSON object response format. An older method of generating JSON responses.
  Using `json_schema` is recommended for models that support it. Note that the
  model will not generate JSON without a system or user message instructing it
  to do so.

  - `type: "json_object"`

    The type of response format being defined. Always `json_object`.

    - `"json_object"`

### Response Format JSON Schema

- `ResponseFormatJSONSchema object { json_schema, type }`

  JSON Schema response format. Used to generate structured JSON responses.
  Learn more about [Structured Outputs](/api/docs/guides/structured-outputs).

  - `json_schema: object { name, description, schema, strict }`

    Structured Outputs configuration options, including a JSON Schema.

    - `name: string`

      The name of the response format. Must be a-z, A-Z, 0-9, or contain
      underscores and dashes, with a maximum length of 64.

    - `description: optional string`

      A description of what the response format is for, used by the model to
      determine how to respond in the format.

    - `schema: optional map[unknown]`

      The schema for the response format, described as a JSON Schema object.
      Learn how to build JSON schemas [here](https://json-schema.org/).

    - `strict: optional boolean or null (default: false)`

      Whether to enable strict schema adherence when generating the output.
      If set to true, the model will always follow the exact schema defined
      in the `schema` field. Only a subset of JSON Schema is supported when
      `strict` is `true`. To learn more, read the [Structured Outputs
      guide](/api/docs/guides/structured-outputs).

  - `type: "json_schema"`

    The type of response format being defined. Always `json_schema`.

    - `"json_schema"`

### Response Format Text

- `ResponseFormatText object { type }`

  Default response format. Used to generate text responses.

  - `type: "text"`

    The type of response format being defined. Always `text`.

    - `"text"`

### Response Format Text Grammar

- `ResponseFormatTextGrammar object { grammar, type }`

  A custom grammar for the model to follow when generating text.
  Learn more in the [custom grammars guide](/api/docs/guides/function-calling#context-free-grammars).

  - `grammar: string`

    The custom grammar for the model to follow.

  - `type: "grammar"`

    The type of response format being defined. Always `grammar`.

    - `"grammar"`

### Response Format Text Python

- `ResponseFormatTextPython object { type }`

  Configure the model to generate valid Python code. See the
  [custom grammars guide](/api/docs/guides/function-calling#context-free-grammars) for more details.

  - `type: "python"`

    The type of response format being defined. Always `python`.

    - `"python"`

### Responses Model

- `ResponsesModel = string or "gpt-6.3-astra" or "gpt-6-astra" or "gpt-6.2-astra" or 17 more or "gpt-5.5-pro" or "gpt-5.5-pro-2026-04-23" or "gpt-5.6-cyber" or 13 more`

  - `string`

  - `"gpt-6.3-astra" or "gpt-6-astra" or "gpt-6.2-astra" or 17 more`

    - `"gpt-6.3-astra"`

    - `"gpt-6-astra"`

    - `"gpt-6.2-astra"`

    - `"gpt-6.1-sol"`

    - `"gpt-6.2-sol"`

    - `"gpt-6.1-terra"`

    - `"gpt-6-sol"`

    - `"gpt-6-luna"`

    - `"gpt-5.6-sol"`

    - `"gpt-5.6-terra"`

    - `"gpt-5.6-luna"`

    - `"gpt-5.5"`

    - `"gpt-5.5-2026-04-23"`

    - `"gpt-5.4"`

    - `"gpt-5.4-mini"`

    - `"gpt-5.4-mini-2026-03-17"`

    - `"gpt-5.2"`

    - `"gpt-5.2-2025-12-11"`

    - `"gpt-5.2-pro"`

    - `"gpt-5.2-pro-2025-12-11"`

  - `ResponsesOnlyModel = "gpt-5.5-pro" or "gpt-5.5-pro-2026-04-23" or "gpt-5.6-cyber" or 13 more`

    - `"gpt-5.5-pro"`

    - `"gpt-5.5-pro-2026-04-23"`

    - `"gpt-5.6-cyber"`

    - `"gpt-6-cyber"`

    - `"gpt-6.2-cyber"`

    - `"gpt-rosalind-research"`

    - `"gpt-6-rosalind"`

    - `"gpt-6.2-astra-law"`

    - `"gpt-6.3-astra-law"`

    - `"gpt-6-astra-healthcare"`

    - `"gpt-6.1-sol-healthcare"`

    - `"gpt-6.2-astra-healthcare"`

    - `"gpt-6.2-sol-healthcare"`

    - `"gpt-6.3-astra-healthcare"`

    - `"gpt-6.1-terra-healthcare"`

    - `"gpt-6-luna-healthcare"`
