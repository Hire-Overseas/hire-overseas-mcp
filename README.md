# Hire Overseas MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hire-overseas-hire-overseas-mcp-03c66ee4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hire-overseas-hire-overseas-mcp-03c66ee4)

Let your AI assistant find remote talent for you. This connects Claude, ChatGPT, Cursor and other MCP clients to [Hire Overseas](https://www.hireoverseas.com)'s pool of remote professionals in the Philippines, Latin America and Africa.

**Server URL:** `https://api.hireoverseas.com/mcp` (Streamable HTTP, no account or key needed)

Ask things like:

- "Find me a bookkeeper in the Philippines who knows QuickBooks and Xero."
- "I need an SDR with B2B SaaS cold-calling experience who can work US hours."
- "Show me executive assistants in Latin America with 5+ years of experience."
- "What does a senior bookkeeper in the Philippines cost, and how much would I save versus a US hire?"
- "Here's our job description — who fits?"

## Tools

| Tool | What it does |
| --- | --- |
| `search_candidates` | Up to 5 anonymized profiles for a role in a few seconds. Accepts a job description (text or link) and a structured brief; asks clarifying questions when the request is thin. In ChatGPT and Claude the results show as interactive candidate cards. |
| `scope_role` | Turns a few sentences or a job description into a structured brief, the questions it leaves open, and a monthly ballpark. |
| `salary_benchmark` | Monthly ballpark for a role by seniority, region and hours. |
| `savings_estimate` | Annual savings versus a fully loaded US hire. |
| `submit_email` / `verify_email` | Confirm a work email with a 6-digit code to unlock Hire Overseas résumés, intro videos and introductions for 30 days. |
| `get_candidate_resume` | A teaser without an email; with a verified email, the candidate's Hire Overseas résumé (first name and last initial; no contact details or employer names) and a private candidate page link. |
| `request_intro` | Asks Hire Overseas to introduce you to a candidate. |
| `get_booking_slots` | Open times for a call with Hire Overseas, with booking links. |
| `create_shortlist` | A shareable Hire Overseas page of up to 12 candidates for your team. |
| `save_search`, `list_saved_searches`, `delete_saved_search` | A weekly email when new matching candidates join; unsubscribe anytime. |
| `get_request_status` | Whether an introduction request is still pending. |

## Tool reference

Transport: MCP Streamable HTTP at `https://api.hireoverseas.com/mcp`. No account or key required. Tools return JSON as text, plus structured content and an interactive candidate card view for search results.

| Tool | Class | Side effects |
| --- | --- | --- |
| `search_candidates`, `scope_role`, `salary_benchmark`, `savings_estimate`, `get_candidate_resume`, `get_booking_slots`, `get_request_status`, `list_saved_searches` | Read | None. |
| `submit_email` | Write | Emails a 6-digit code to the address given. |
| `verify_email` | Write | Records the verified work email as a Hire Overseas lead. |
| `request_intro` | Write | Creates one introduction request and notifies the Hire Overseas team. Nothing is sent to the candidate, and no payment is involved. |
| `create_shortlist` | Write | Creates a private shortlist page (expires after 60 days). |
| `save_search` / `delete_saved_search` | Write | Starts or stops a weekly email to your verified address. |

No tool moves money. `delete_saved_search` only deletes your own saved search.

## Errors and limits

Errors come back as a tool result with `isError: true` and an `error` message. Anonymous callers are limited to 10 requests a minute and 100 a day per IP address; over the limit, tools return an error with `retryAfterSeconds`. Identical searches within 10 minutes return the cached result. Candidate references are only valid on this server.

## Privacy

Profiles show a first name, country, timezone, skills, experience and work history by job title and industry. They never include a surname, contact details, links or employer names. Hire Overseas résumés and intro videos open after you confirm a work email; résumés show the first name and last initial with the same details removed. We use your work email only to follow up about candidates and calls you book. Hire Overseas screens and verifies each candidate, and confirms availability and pricing, before making an introduction.

Full notice: [api.hireoverseas.com/mcp/privacy](https://api.hireoverseas.com/mcp/privacy)

## Connecting

Install Hire Overseas from the Claude or ChatGPT directory, or add `https://api.hireoverseas.com/mcp` as a remote Streamable HTTP MCP server in any MCP-compatible client.

## Limits

Use is limited to 60 requests a minute and 2,000 a day per address. Searches return at most 5 profiles.

## Contact

[hireoverseas.com](https://www.hireoverseas.com)
