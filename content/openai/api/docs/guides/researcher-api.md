# OpenAI Researcher API

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

OpenAI’s Researcher API gives eligible researchers access to public web URLs returned by ChatGPT search for independent research under Article 40(12) of the EU Digital Services Act. For more information about what organizations are eligible and what type of information is covered, see [the program web page.](https://openai.com/researcher-program/)

The API returns two lists of URLs.

- **Citations** are the unique URLs cited in the generated answer.
- **Sources** are the unique URLs returned by successful web searches for your query, including pages the answer didn’t cite.

A URL can appear in both lists. Researchers receive both lists of URLs without any model-generated answer or summary.

## Before you begin

To apply for the OpenAI Researcher API, you’ll need an OpenAI account and access to an API organization. Only approved projects can use the Researcher API. Your use of the Researcher API, and any data accessed or otherwise obtained through the Researcher API, is subject to the [Researcher API Terms of Use.](https://www.openai.com/researcher-program/terms-of-use/)

## 1. Create a dedicated research project

Sign in to the [OpenAI API Platform](https://platform.openai.com/). If you’re an organization owner, create a dedicated project for your research. Otherwise, ask an organization owner to create one and add you as a project member.

Save both IDs for your application.

- **Organization ID**: Open [Settings → Organization → General](https://platform.openai.com/settings/organization/general) and copy your organization ID.
- **Project ID**: Select your research project and open Settings → Project → General. Copy your project ID, which begins with `proj_`.

[Learn how to create and manage API projects.](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)

## 2. Apply for access and wait for approval

Sign in to ChatGPT and complete the [Researcher API application](https://chatgpt.com/regulatory/dsa-researcher-intake). Under **Project Information**, enter the organization ID and project ID from step 1. OpenAI will email you a decision. If approved, follow the instructions in the email to set up access.

## 3. Create an API key

Once you&apos;ve received confirmation that your project has access, select your approved research project and open API keys.

Select **Create new secret key** and create a key owned by you. Service account keys are not supported. Save your key securely and never share it.

If you receive a generated answer or a web search tool call instead of the two URL lists, stop making requests and verify that you're using the correct API key and project. Standard API charges may apply.

## 4. Send your first search request

Set your API key and approved project ID as environment variables.

For macOS or Linux, run the following commands in your terminal.

```bash
export OPENAI_API_KEY="your_api_key_here"
export OPENAI_PROJECT_ID="your_project_id_here"
```

[Learn how to configure your API key.](https://developers.openai.com/api/docs/quickstart.md#create-and-export-an-api-key)

In your HTTP client, send a POST request to `https://api.openai.com/v1/responses`. Replace the placeholders in the headers with the values you set above.

This example sets `store` to `true` so you can retrieve the response in step 7. Anyone with permission to read saved responses in the project can access your query and the URL lists. If you prefer to skip saving or your project doesn’t allow it, set `store` to `false` and skip step 7.

**Request headers**

```text snippet=reference reason="Researcher API request headers"
Authorization: Bearer <OPENAI_API_KEY>
OpenAI-Project: <OPENAI_PROJECT_ID>
Content-Type: application/json
```

**Request body**
```json
{
  "model": "chat-latest",
  "input": "Find the official NASA mission page and launch date for Voyager 1.",
  "tools": [{"type": "web_search"}],
  "tool_choice": "required",
  "store": true
}
```

## 5. Understand your results

Before analyzing your results, check that the response’s `status` is `completed`. An incomplete response may include sources but no citations. If the status is `incomplete`, check `incomplete_details.reason` and keep these results separate from completed searches.

The top-level `id` field contains the response ID. Parse the JSON string in `output[0].content[0].text` to read the `citations` and `sources` lists.

Here&apos;s an abbreviated example of the parsed results.
```json
{
  "citations": [
    "https://science.nasa.gov/mission/voyager/voyager-1/"
  ],
  "sources": [
    "https://science.nasa.gov/mission/voyager/voyager-1/",
    "https://science.nasa.gov/mission/voyager/"
  ]
}
```

The number of citations and sources can vary between searches.

## 6. Specify a search location

You can optionally specify an approximate location to study how results vary by geography.

To search from Dublin, Ireland, replace the entire `tools line in step 4` with the block below, including the final comma.

```json
"tools": [{
  "type": "web_search",
  "user_location": {
    "type": "approximate",
    "country": "IE",
    "city": "Dublin"
  }
}],
```

## 7. Retrieve a saved response

When you set `store` to `true`, save the response ID returned with your request. You can use it to [retrieve the original results](https://developers.openai.com/api/reference/resources/responses/methods/retrieve) without running another search.

## Usage limits and access duration

Your access confirmation will specify your project&apos;s usage limits and expiration date. Contact the program team before your access expires if you need an extension.