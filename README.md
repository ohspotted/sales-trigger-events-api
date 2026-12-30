<p align="center">
  <a href="https://www.ohspotted.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sales-trigger-events-api"><img src="images/banner.png" alt="Sales Trigger Events API by OhSpotted" width="100%"></a>
</p>

# Sales Trigger Events API

[![Get API key](https://img.shields.io/badge/OhSpotted-Get%20an%20API%20key-111827)](https://www.ohspotted.com/signup?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **OhSpotted Sales Trigger Events API** turns the changes on your target accounts into sales triggers: a company hires, grows, repositions or posts something new, and you hear about it the next morning.

- **Read New Trigger Events** — The signals found on every page of the list since each was added, newest first: the same as The Tea in the app, your own news (keywords, quiet pages) and the new decision makers included.
- **Trigger Events of One Account** — The signals found on one page since the account added it, newest first.
- **Mark an Account as Seen** — Send paused, muted and/or seen.

Use it for account-based selling, outbound timing, customer success and keeping your pipeline warm.

| Endpoint | Request | Cost |
|---|---|---|
| [Read New Trigger Events](#read-new-trigger-events) | `GET /signals` | No credit |
| [Trigger Events of One Account](#trigger-events-of-one-account) | `GET /targets/{id}/signals` | No credit |
| [Mark an Account as Seen](#mark-an-account-as-seen) | `PATCH /targets/{id}` | No credit |

## Table of contents

- [How it works](#how-it-works)
- [Read New Trigger Events](#read-new-trigger-events)
- [Trigger Events of One Account](#trigger-events-of-one-account)
- [Mark an Account as Seen](#mark-an-account-as-seen)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Use cases](#use-cases)
- [Why OhSpotted?](#why-ohspotted)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related repositories](#related-repositories)
- [Support](#support)

## How it works

1. **[Create an OhSpotted account](https://www.ohspotted.com/signup?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api)** and copy your API key from [your account](https://www.ohspotted.com/app?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api#api).
2. **Call `https://www.ohspotted.com/api/v1`** with the header `Authorization: Bearer YOUR_API_KEY`.
3. **Use the result** in your app, or read the morning's changes in OhSpotted's daily email.

```bash
export OHSPOTTED_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

## Read New Trigger Events

The signals found on every page of the list since each was added, newest first: the same as The Tea in the app, your own news (keywords, quiet pages) and the new decision makers included. For a period, with the post radars' posts and who engaged too, use GET /signals/export.

`GET https://www.ohspotted.com/api/v1/signals` · **No credit** · [API reference](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api)

### Request parameters

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | — | Signals returned, newest first |
| `unread` | query | integer (`0`, `1`) | — | 1 (or true) for the signals not seen yet only; 0 (the default) for all of them |

### Python example

```python
import os

import requests

API_KEY = os.environ["OHSPOTTED_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

response = requests.get(
    "https://www.ohspotted.com/api/v1/signals",
    headers=HEADERS,
    params={
        "limit": "50",
        "unread": "1",
    },
    timeout=120,
)
response.raise_for_status()

data = response.json()
print(data)
```

### TypeScript example

```typescript
type ReadNewTriggerEvents = {
  signals?: {
    id?: string;
    target_id?: string;
    target_name?: string;
    target_url?: string;
    kind?: string;
    importance?: number;
    before?: string;
    after?: string;
    link?: string;
    occurred_at?: string;
    unread?: boolean;
  }[];
  unread_total?: number;
  radar_unread_total?: number;
};

const headers = { Authorization: `Bearer ${process.env.OHSPOTTED_API_KEY!}`, "Content-Type": "application/json" };

const params = new URLSearchParams({
  "limit": "50",
  "unread": "1",
});

const response = await fetch(`https://www.ohspotted.com/api/v1/signals?${params}`, { headers });
if (!response.ok) throw new Error(`HTTP ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ReadNewTriggerEvents;
console.log(data);
```

### Output example

Example response from the API reference, abridged.

```json
{
  "signals": [
    {
      "id": "0b8f6a1e-3c1d-4f43-8f5e-7a9a2d6c4e10",
      "target_id": "5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1",
      "target_name": "Globex",
      "target_url": "https://www.linkedin.com/company/globex",
      "kind": "headcount_changed",
      "importance": 3,
      "before": "1,001-5,000 employees",
      "after": "5,001-10,000 employees",
      "link": "https://www.linkedin.com/company/globex",
      "occurred_at": "2026-12-01T07:12:00.000Z",
      "unread": true
    }
  ],
  "unread_total": 1,
  "radar_unread_total": 2
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `signals[]` | object[] |  |
| `signals[].id` | string |  |
| `signals[].target_id` | string | The target it was found on |
| `signals[].target_name` | string | That page's name; null before a read |
| `signals[].target_url` | string | That page's canonical address |
| `signals[].kind` | string | What changed. new_post: A new post (after: its start; link: the post). position_changed: A new position (before and after: the positions). headline_changed: A n |
| `signals[].importance` | integer | 1: small news. 2: worth a look. 3: the kind of change you want to hear about quickly. |
| `signals[].before` | string | The previous value, when there is one |
| `signals[].after` | string | The new value, or what is new (a post's start) |
| `signals[].link` | string | Where to see it |
| `signals[].occurred_at` | string | When it happened if the page says it, else when it was noticed |
| `signals[].unread` | boolean | Found after the account last looked at the target |
| `unread_total` | integer | Unread signals of what is read (the page, or the whole list), whatever limit and unread leave out |
| `radar_unread_total` | integer | Unread posts of the list's post radars (GET /radars/posts), so one call counts everything new |

## Trigger Events of One Account

The signals found on one page since the account added it, newest first. A signal is a change between two daily reads: nothing is found between them, and a change made and undone between two reads is never seen.

`GET https://www.ohspotted.com/api/v1/targets/{id}/signals` · **No credit** · [API reference](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api)

### Request parameters

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | ✅ | id returned when the page was added |
| `limit` | query | integer | — | Signals returned, newest first |
| `unread` | query | integer (`0`, `1`) | — | 1 (or true) for the signals not seen yet only; 0 (the default) for all of them |

### Python example

```python
import os

import requests

API_KEY = os.environ["OHSPOTTED_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

response = requests.get(
    "https://www.ohspotted.com/api/v1/targets/5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1/signals",
    headers=HEADERS,
    params={
        "limit": "50",
    },
    timeout=120,
)
response.raise_for_status()

data = response.json()
print(data)
```

### TypeScript example

```typescript
type TriggerEventsOfOneAccount = {
  signals?: {
    id?: string;
    target_id?: string;
    target_name?: string;
    target_url?: string;
    kind?: string;
    importance?: number;
    before?: string;
    after?: string;
    link?: string;
    occurred_at?: string;
    unread?: boolean;
  }[];
  unread_total?: number;
  radar_unread_total?: number;
};

const headers = { Authorization: `Bearer ${process.env.OHSPOTTED_API_KEY!}`, "Content-Type": "application/json" };

const params = new URLSearchParams({
  "limit": "50",
});

const response = await fetch(`https://www.ohspotted.com/api/v1/targets/5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1/signals?${params}`, { headers });
if (!response.ok) throw new Error(`HTTP ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TriggerEventsOfOneAccount;
console.log(data);
```

### Output example

Example response from the API reference, abridged.

```json
{
  "signals": [
    {
      "id": "0b8f6a1e-3c1d-4f43-8f5e-7a9a2d6c4e10",
      "target_id": "5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1",
      "target_name": "Globex",
      "target_url": "https://www.linkedin.com/company/globex",
      "kind": "headcount_changed",
      "importance": 3,
      "before": "1,001-5,000 employees",
      "after": "5,001-10,000 employees",
      "link": "https://www.linkedin.com/company/globex",
      "occurred_at": "2026-12-01T07:12:00.000Z",
      "unread": true
    }
  ],
  "unread_total": 1,
  "radar_unread_total": 2
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `signals[]` | object[] |  |
| `signals[].id` | string |  |
| `signals[].target_id` | string | The target it was found on |
| `signals[].target_name` | string | That page's name; null before a read |
| `signals[].target_url` | string | That page's canonical address |
| `signals[].kind` | string | What changed. new_post: A new post (after: its start; link: the post). position_changed: A new position (before and after: the positions). headline_changed: A n |
| `signals[].importance` | integer | 1: small news. 2: worth a look. 3: the kind of change you want to hear about quickly. |
| `signals[].before` | string | The previous value, when there is one |
| `signals[].after` | string | The new value, or what is new (a post's start) |
| `signals[].link` | string | Where to see it |
| `signals[].occurred_at` | string | When it happened if the page says it, else when it was noticed |
| `signals[].unread` | boolean | Found after the account last looked at the target |
| `unread_total` | integer | Unread signals of what is read (the page, or the whole list), whatever limit and unread leave out |
| `radar_unread_total` | integer | Unread posts of the list's post radars (GET /radars/posts), so one call counts everything new |

## Mark an Account as Seen

Send paused, muted and/or seen. A paused page isn't read and costs nothing; a muted page is still read and its signals are kept, but it isn't in the daily email. seen: true marks every signal found on the page so far as seen. A page paused because it is beyond the plan can't be resumed (target_limit), nor one our team paused (paused_by_team), and resuming needs the credits of one read (no_credits).

`PATCH https://www.ohspotted.com/api/v1/targets/{id}` · **No credit** · [API reference](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api)

### Request parameters

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | ✅ | id returned when the page was added |
| `paused` | body | boolean | — | true to pause, false to resume |
| `muted` | body | boolean | — | true to leave it out of the email |
| `seen` | body | boolean | — | true to mark its signals as seen; false is refused |

### Python example

```python
import os

import requests

API_KEY = os.environ["OHSPOTTED_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

response = requests.patch(
    "https://www.ohspotted.com/api/v1/targets/5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1",
    headers=HEADERS,
    json={'seen': True},
    timeout=120,
)
response.raise_for_status()

data = response.json()
print(data)
```

### TypeScript example

```typescript
type MarkAnAccountAsSeen = {
  id?: string;
  kind?: string;
  url?: string;
  name?: string;
  headline?: string;
  status?: string;
  pause_reason?: string;
  muted?: boolean;
  waiting_first_read?: boolean;
  unavailable?: boolean;
  unread_signals?: number;
  latest_signal?: unknown;
  last_read_at?: string;
  added_at?: string;
};

const headers = { Authorization: `Bearer ${process.env.OHSPOTTED_API_KEY!}`, "Content-Type": "application/json" };

const response = await fetch("https://www.ohspotted.com/api/v1/targets/5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1", {
  method: "PATCH",
  headers,
  body: JSON.stringify({
  "seen": true
}),
});
if (!response.ok) throw new Error(`HTTP ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MarkAnAccountAsSeen;
console.log(data);
```

### Output example

Example response from the API reference, abridged.

```json
{
  "id": "5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1",
  "kind": "company",
  "url": "https://www.linkedin.com/company/globex",
  "name": "Globex",
  "headline": "Industrial automation",
  "status": "active",
  "pause_reason": null,
  "muted": false,
  "waiting_first_read": false,
  "unavailable": false,
  "unread_signals": 1,
  "latest_signal": {
    "id": "0b8f6a1e-3c1d-4f43-8f5e-7a9a2d6c4e10",
    "target_id": "5c1f2f7e-8f0b-4c7e-9a4d-0e51c1a6d2f1",
    "target_name": "Globex",
    "target_url": "https://www.linkedin.com/company/globex",
    "kind": "headcount_changed",
    "importance": 3,
    "before": "1,001-5,000 employees",
    "after": "5,001-10,000 employees",
    "link": "https://www.linkedin.com/company/globex",
    "occurred_at": "2026-12-01T07:12:00.000Z",
    "unread": true
  },
  "last_read_at": "2026-12-01T07:00:00.000Z",
  "added_at": "2026-11-20T09:30:00.000Z"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Id of this entry of the list |
| `kind` | string |  |
| `url` | string | The page's canonical address |
| `name` | string | From the latest read; null before it |
| `headline` | string | Headline, tagline or job's company |
| `status` | string |  |
| `pause_reason` | string | Why a paused page is paused: you, no credits left, beyond what the plan reads, or our team |
| `muted` | boolean | Left out of the daily email |
| `waiting_first_read` | boolean | The first read isn't done yet |
| `unavailable` | boolean | The page can't be read any more |
| `unread_signals` | integer | Signals found since the account last looked |
| `latest_signal` | object |  |
| `last_read_at` | string |  |
| `added_at` | string |  |

## Code examples in other languages

Ready-to-run examples live in [`examples/`](examples); each reads your key from `OHSPOTTED_API_KEY`.

| Language | `trigger-events` | `account-events` | `mark-account-seen` |
|---|---|---|---|
| cURL (Bash) | [trigger_events.sh](examples/curl/trigger_events.sh) | [account_events.sh](examples/curl/account_events.sh) | [mark_account_seen.sh](examples/curl/mark_account_seen.sh) |
| PHP | [trigger_events.php](examples/php/trigger_events.php) | [account_events.php](examples/php/account_events.php) | [mark_account_seen.php](examples/php/mark_account_seen.php) |
| C# | [TriggerEvents.cs](examples/csharp/TriggerEvents.cs) | [AccountEvents.cs](examples/csharp/AccountEvents.cs) | [MarkAccountSeen.cs](examples/csharp/MarkAccountSeen.cs) |
| Go | [trigger_events.go](examples/go/trigger_events.go) | [account_events.go](examples/go/account_events.go) | [mark_account_seen.go](examples/go/mark_account_seen.go) |
| Java | [TriggerEventsExample.java](examples/java/TriggerEventsExample.java) | [AccountEventsExample.java](examples/java/AccountEventsExample.java) | [MarkAccountSeenExample.java](examples/java/MarkAccountSeenExample.java) |
| Ruby | [trigger_events.rb](examples/ruby/trigger_events.rb) | [account_events.rb](examples/ruby/account_events.rb) | [mark_account_seen.rb](examples/ruby/mark_account_seen.rb) |
| Node.js | [trigger_events.mjs](examples/nodejs/trigger_events.mjs) | [account_events.mjs](examples/nodejs/account_events.mjs) | [mark_account_seen.mjs](examples/nodejs/mark_account_seen.mjs) |

## Use cases

- **Outbound timing** — Contact an account the week it starts hiring or changes its positioning.
- **Account-based marketing** — Follow your target accounts and react to their news.
- **Customer success** — Spot changes at your customers before they become churn.

## Why OhSpotted?

- **Follow pages, not feeds** — add a company page or a job post once; OhSpotted reads it every day and keeps only what changed.
- **Signals you can act on** — hiring started or stopped, headcount changed, jobs opened or closed, new posts, a new tagline or description, each with the value before and after.
- **Ranked by importance** — every signal is rated 1 (small news), 2 (worth a look) or 3 (the kind of change you want to hear about quickly).
- **Unread tracking built in** — read only what's new with `unread=1`, then mark it as seen.
- **The API is free to call** — credits only pay for the daily reads: 3 a day for a company page, 1 for a job post. Requests are counted per month: 200 on the free plan, 5,000 with a credit pack, 50,000 on Spotter and 500,000 on Signals.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

## FAQ

### How do I authenticate?

[Create an OhSpotted account](https://www.ohspotted.com/signup?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api), copy your API key from [your account](https://www.ohspotted.com/app?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api#api) and send it as `Authorization: Bearer YOUR_API_KEY` with every request to `https://www.ohspotted.com/api/v1`. Keys start with `spt_`.

### How much does it cost?

`GET /signals`: No credit, `GET /targets/{id}/signals`: No credit, `PATCH /targets/{id}`: No credit. The API itself isn't billed: what uses credits is reading the pages you follow, once a day (3 credits a day for a company page, 1 for a job post). The free plan includes 120 credits a month and 2 pages; the Spotter plan follows up to 200. See [OhSpotted pricing](https://www.ohspotted.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api).

### Which signals make good sales triggers?

Hiring started (`hiring_on`), new jobs (`job_opened`), headcount changes (`headcount_changed`), a new tagline or description, and new posts. Start with importance 3.

### Can I keep accounts out of the daily email?

Yes: send `muted: true` with `PATCH /targets/{id}`. The page is still read and its signals are kept.

### How often are pages read?

Once a day, never in real time. A signal is a change between two daily reads, so a change made and undone between two reads is never seen.

### What happens right after I follow a page?

The first read happens shortly after, usually within minutes, and only takes the starting picture. Signals are what changes after it.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use OhSpotted from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@ohspotted/sdk`](https://www.npmjs.com/package/@ohspotted/sdk) | `npm install @ohspotted/sdk` |
| Python | [`ohspotted`](https://pypi.org/project/ohspotted/) | `pip install ohspotted` |
| Go | [`ohspotted-go`](https://pkg.go.dev/github.com/ohspotted/ohspotted-go) | `go get github.com/ohspotted/ohspotted-go` |
| .NET | [`OhSpotted`](https://www.nuget.org/packages/OhSpotted) | `dotnet add package OhSpotted` |
| Ruby | [`ohspotted`](https://rubygems.org/gems/ohspotted) | `gem install ohspotted` |
| PHP | [`ohspotted/sdk`](https://packagist.org/packages/ohspotted/sdk) | `composer require ohspotted/sdk` |
| Java | [`ohspotted-java`](https://github.com/ohspotted/ohspotted-java) | build from source, see its README |
| CLI | [`@ohspotted/cli`](https://www.npmjs.com/package/@ohspotted/cli) | `npm install -g @ohspotted/cli` |
| MCP server | [`@ohspotted/mcp`](https://www.npmjs.com/package/@ohspotted/mcp) | `npx -y @ohspotted/mcp` |

## Related repositories

- [Company Monitoring API](https://github.com/ohspotted/company-monitoring-api)
- [Company Change Tracking API](https://github.com/ohspotted/company-change-tracking-api)
- [Hiring Signals API](https://github.com/ohspotted/hiring-signals-api)
- [All OhSpotted repositories](https://github.com/ohspotted)

## Support

- 📚 Read the [API reference](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api).
- ✉️ Write to [contact@ohspotted.com](mailto:contact@ohspotted.com).
- 🔑 [Get your API key](https://www.ohspotted.com/signup?utm_source=github&utm_medium=referral&utm_campaign=sales-trigger-events-api).

---

<p align="center">
  <a href="https://www.ohspotted.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sales-trigger-events-api">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="OhSpotted" height="28">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.ohspotted.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sales-trigger-events-api">OhSpotted</a>. Examples are released under the MIT license.</sub>
</p>
