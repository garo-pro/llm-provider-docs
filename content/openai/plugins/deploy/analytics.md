# Plugin analytics

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Publishing your plugin in the ChatGPT directory makes it available to users across ChatGPT and Codex. Plugin analytics shows how your user base is growing and whether installs turn into regular use. It tracks installs, weekly active users, and retention over time, along with usage of individual tools and skills.

Analytics helps you decide what to improve and measure how your plugin grows. Changes in activation and retention after an update can show whether more users get started and come back.

## Analytics tab

Plugin analytics is available under [Plugins](https://platform.openai.com/plugins) on the OpenAI Platform. The **Overview** tab gives you a snapshot of your plugin’s performance, including installs, weekly active users, and week 1 retention. You can select a metric to open its chart or select the **Analytics** tab to explore all available dashboards in detail.

- The [**Usage dashboard**](#usage-dashboard) shows how many active users your plugin has and which tools and skills they use most. It also helps you identify tools with high error rates or latency so you can improve the quality of your plugin experience.
- The [**Adoption dashboard**](#adoption-dashboard) shows how many users go from installation to first use, where they drop off during onboarding, and how many return.

Available date ranges include the last 7, 30, or 90 days and a custom range. The **Surface** filter limits the report to activity on a particular surface, such as web or mobile.

## Usage dashboard

The Usage dashboard shows how your plugin’s user base changes over time, which tools and skills users rely on most, and how reliably your tools respond.



> Illustration: Usage dashboard showing installs and weekly active users for the Deploykite sample plugin.



### Installs

**Installs** and **Uninstalls** show how many users installed or removed your plugin during the selected period. **Current installs** shows how many users still have it installed or connected, regardless of the date range.

### Weekly active users

Each point on the chart counts unique users who used a skill or called a tool in the seven days ending on that date. The **Group by → Surface** breakdown shows how usage varies across web, mobile, and other surfaces.

### Tools and skills

The charts show which tools and skills are used most often and which MCP tools have high error rates or slow response times.

- The **MCP tools** chart shows call counts, estimated unique users, success and error rates, and response times for each tool.
- The **Skills** chart shows invocations and estimated unique users for each skill.

## Adoption dashboard

The Adoption dashboard shows how users get started with your plugin and how many return in the weeks that follow.



> Illustration: Adoption dashboard showing the activation funnel, auth error rate, and weekly retention for the Deploykite sample plugin.



### Activation funnel

The funnel shows the percentage of installers who reached each step during the selected period.

- **All** includes users regardless of whether they linked an account.
- **Connected** includes account linking as an additional step before first use.

### Retention

Each row in the **Retention** table represents a _cohort_, a group of users who first used your plugin in the same week. The columns show the percentage of that group who returned in weeks 1, 2, and 4 after first use.

## Sharing and exports

Each dashboard supports chart sharing and data exports.

- **Copy chart link** creates a link to the chart for teammates who have access to the plugin.
- **Export chart image** provides options to copy the chart or download it as a PNG.
- **Export CSV** downloads metrics from all available dashboards for the selected dates and filters.

## Frequently asked questions



### How current is the data?



Metrics update daily and can take up to 24 hours to appear. The **Data through** date is the latest UTC date included in the report. Analytics is in beta, so some numbers may change.







### Can I see how users found my plugin?



The dashboards currently show activity from installation onward. More insights into discovery are coming soon.







### Why can the same user appear on more than one surface?



A user active on both web and mobile counts once in each group. The overall total counts them once.







### Can I add daily values to get a monthly total?



For unique users, adding daily counts can count the same user more than once. Consecutive points on the weekly active users chart also overlap by six days. In the CSV, the **Grain** column distinguishes daily values from totals for the selected range.







### Why might users install my plugin without connecting their account?



Users may leave before finishing sign-in if they need to reset a password, complete extra verification steps, or review unfamiliar permissions. Others may choose to connect later. Skipped or canceled sign-ins don’t count as auth errors.







### What does first successful use mean?



A user’s first skill invocation or successful tool call after installation counts as first successful use. It doesn’t measure task success.







### Why does retention show a dash?



A dash means the return period is still open or the data is incomplete. For recent cohorts, the percentage includes only users whose full return period has passed. The tooltip for each cell shows how many users it covers.







### What can cause a tool call to fail?



Tool calls can fail for several reasons, including invalid arguments, insufficient permissions or credits, timeouts, and server errors. The error rate includes failures across these categories.







### What does tool latency include?



Tool latency measures execution time from OpenAI’s perspective. It includes connection setup, network round trips, internal retries, and some response processing. It excludes the time the model takes to generate its response afterward. Failed and timed-out calls are included when a duration is recorded.







### Why might tool metrics differ from my server logs?



The dashboard counts tool call attempts, including ones that never reach your server. For the error rate, it uses calls with a recorded outcome. The dashboard counts MCP responses with `isError: true` as errors, even when the HTTP status is `200`.

Automatic retries within the same tool invocation generally count as one call. If the model makes a new tool call after a failure, it counts as a separate call.

Differences in UTC dates, tool selections, and filters can also affect the comparison.







### Can I compare my plugin’s performance with similar plugins?



Analytics currently shows metrics for your own plugin. You can compare performance across date ranges to track improvements over time.







### Can I access my analytics through an API, a plugin, or an MCP server?



API and MCP access are coming soon. In the meantime, you can download your analytics as a CSV file from either dashboard.





## Metric definitions

Unless otherwise noted, metrics use the dates and filters you select. All dates are in UTC.

### Usage metrics

| Metric                    | What it measures                                                                                                                                                       |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Current installs          | Users who still have the plugin installed or connected as of the latest update, regardless of the selected dates.                                                      |
| Installs                  | Users who installed the plugin during the selected period. Each user counts once.                                                                                      |
| Uninstalls                | Users who removed the plugin during the selected period. Each user counts once.                                                                                        |
| Uninstall rate            | Uninstalls divided by installs in the same period.                                                                                                                     |
| Weekly active users       | Users who used a skill or called a tool at least once in the seven days ending on the date shown. Each user counts once in that window.                                |
| Invocations               | Number of times the model read the skill’s instructions.                                                                                                               |
| Calls                     | Number of attempts to call a tool, including attempts where the tool didn’t run.                                                                                       |
| Unique users              | Estimated number of distinct users who used the selected skill or called the selected tool.                                                                            |
| Success rate              | Successful tool calls divided by calls with a recorded success or error.                                                                                               |
| Error rate                | Failed tool calls divided by calls with a recorded success or error. Both rates exclude canceled calls, calls marked as not executed, and calls with unknown outcomes. |
| Average latency           | Average time the tool took to run, using only calls with a recorded duration.                                                                                          |
| P50, P95, and P99 latency | Time within which 50%, 95%, or 99% of timed calls finished. For example, a P95 of 800 ms means 95% of those calls finished in 800 ms or less.                          |

### Adoption metrics

| Metric                     | What it measures                                                                                                                                                                                                                                                                                                       |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Installed                  | Users who installed the plugin in the selected period. This is the starting group for every percentage in the activation funnel.                                                                                                                                                                                       |
| Account connected          | Installers who then linked an account during the selected period.                                                                                                                                                                                                                                                      |
| First successful use       | Installers who then used a skill or made a successful tool call within the selected period. In the **Connected** view, this must happen after account linking.                                                                                                                                                         |
| Auth error rate            | Failed sign-in attempts divided by all sign-in attempts. A user can make more than one attempt.                                                                                                                                                                                                                        |
| First users                | Users who first used the plugin successfully during the week shown. The date range and surface filter apply to first use. A user who first used the plugin on mobile and returned on web still counts toward mobile retention.                                                                                         |
| Week 1, 2, and 4 retention | Share of first users who returned at least once in the specified week. Day 0 is the day of first use. Week 1 covers days 7–13, week 2 covers days 14–20, and week 4 covers days 28–34. A user can count in any of these weeks, even if they skipped an earlier week. Returns can happen after the selected date range. |