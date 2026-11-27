---
name: hire-overseas-talent
description: Use when the user wants to hire, staff or delegate work to remote or offshore talent (virtual assistant, executive assistant, bookkeeper, SDR, customer support, marketer, developer and similar roles), asks what an overseas hire could do for them, or wants to see candidates. Scopes the role, searches Hire Overseas's candidate pool, presents anonymized profiles, and requests an introduction.
---

# Finding overseas talent with Hire Overseas

Hire Overseas places full-time remote professionals from the Philippines, Latin America and Africa with companies abroad. The `hire-overseas` MCP server searches its candidate pool.

## 1. Scope the role before searching

A vague search gives vague matches. Get, or infer from the conversation:

- The job title and the three to five things the person will actually do each week.
- Tools they must already know (for example QuickBooks, HubSpot, Zendesk, Figma).
- Seniority, as minimum years of experience, only if the user cares.
- Region, only if the user has a reason: `ph` (Philippines), `latam` (Latin America, overlaps US hours), `africa` (overlaps European hours).

If the user is unsure what to hire for, help them list the tasks they want off their plate and turn those into one role. If they have a job description, pass it as `job_description` (text) or `job_description_url`; `scope_role` turns it into a brief. Ask at most two questions; then search. If `search_candidates` returns `clarifyingQuestions`, ask them and search again.

## 2. Search

Call `search_candidates` with `roleTitle`, a `description` built from the duties, and `skills` (or the `brief` from `scope_role`). Put detail in `description`: it drives the match more than the title does.

If results are weak, search again with a different title for the same job (for example "Executive Assistant" and "Virtual Assistant") or fewer required skills. Do not repeat an identical search.

For cost questions, use `salary_benchmark` and `savings_estimate`. They return ballparks; Hire Overseas works within the client's budget and confirms the exact rate on a call.

## 3. Present candidates

In ChatGPT and Claude the results appear as interactive cards; add a one-line summary rather than repeating every card. Elsewhere, show each candidate as a short profile: first name, country and timezone, experience, the most relevant skills, work history, and why they fit this role. Say plainly that:

- Profiles are anonymized. There is no surname, contact detail or employer name, and you cannot get them.
- These are matches on profile. Hire Overseas screens and verifies a candidate, and confirms availability and pricing, before any introduction.

Never invent details that are not in the result, and never guess a candidate's identity.

## 4. Résumés, videos and introductions need a verified work email

When the user wants a résumé, an intro video or an introduction, ask for their work email (never make one up), call `submit_email`, ask them for the 6-digit code from their inbox, then call `verify_email`. Pass the returned `lead_token` to `get_candidate_resume`, `request_intro`, `create_shortlist` and `save_search` for the rest of the conversation. `get_candidate_resume` also returns a private Hire Overseas page with the résumé PDF and intro video.

Call `request_intro` once per candidate with the `candidateRef`. Tell the user Hire Overseas replies to their email, usually within one business day. Offer `get_booking_slots` if they would rather talk now.

Offer `create_shortlist` when the user wants to share candidates with their team, and `save_search` when they want to hear about new matches. `get_request_status` reports whether a request is still pending.
