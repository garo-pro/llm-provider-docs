# Request a client ID

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Sign in with ChatGPT is currently offered to a select group of commercial partners.
To join the waitlist, complete the [Sign in with ChatGPT interest form](https://openai.com/form/sign-in-with-chatgpt-interest/).

## OAuth client lifecycle

### 1. Register your client

In **OAuth apps**, select **Register app**. Register each site's exact callback
URL, then select **Submit for review**.

Staging and production use the same [issuer](https://developers.openai.com/siwc/website#before-you-begin),
`https://auth.openai.com`.
To keep staging restricted after launch, register separate clients and publish
only the production client.

### 2. Test during review

Once you have a client ID, you can [test sign-in](https://developers.openai.com/siwc/website#test-before-launch).
For a new client, each tester's account must belong to the OpenAI Platform
organization where you registered it. Sharing a ChatGPT workspace alone
doesn't grant access.

### 3. Review the decision

If OpenAI requests changes, edit and resubmit the app. Approval doesn't
change who can sign in. Organization members can keep testing the current
configuration until you publish.

### 4. Publish the client

When the production client shows **Ready to publish**, select **Publish app**
and confirm. Once publication finishes, people outside your organization
can sign in with that client.

If you later edit a published client, its current configuration stays live
until you publish the approved changes.