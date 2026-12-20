# NoticeFox — research, strategy, legal and brand (research side)

Read this first in any session about the business rather than the code: market, pricing,
pitch, legal research, brand, investor material. It is the research half of a two-part
project memory. The code lives in the sibling folder `../noticefox/` with its own
`CLAUDE.md`. Rule of thumb: **what the product should do and why → here; how it is built
and what state the build is in → there.** A decision made here that changes what the
product promises must be handed to the tech side, and the reverse.

## The company in one paragraph

NoticeFox (noticefox.com, founder Kim Sinton) is "the action layer for legal and
administrative tasks in the AI era." AI can draft a demand letter; it cannot make one
legally real. NoticeFox generates the state-correct notice, mails it certified through a
print partner and keeps the proof. The wedge is two notices: demand letters for unpaid
invoices (freelancers, nationwide) and pay-or-quit notices for small landlords (state by
state). The long game is a ladder sold to the same customers: notices → vault and e-sign →
process serving → court e-filing → the government-paperwork rail. Goal: ship fast, show
traction, raise a pre-seed.

## Status — last updated 2026-12-09

- **Product:** core flow works end to end in test mode (see `../noticefox/CLAUDE.md`).
  Nothing is live; no real letter has been mailed.
- **Validation:** the concierge test (10 paid manual letters from r/freelance) is the first
  planned experiment. There is no record here that it has been run.
- **Legal:** 51-jurisdiction landlord research is done but agent-researched. Five launch
  states (TX FL CA NY IL) were checked against primary sources; none has had attorney
  review. This blocks launch of landlord notices.
- **Investor material:** `investor/noticefox-deck.html` (21 slides, dated December 2026) is
  current. The 14-slide NoticeRail deck is archived. No investor video exists yet.
- **Brand:** name and domain final. A vector logo exists (green line-art fox, Playfair
  Display wordmark). Palette is not reconciled across logo, deck and app (see Open items).
- **Accounts and partners:** no record of Stripe, Lob, Resend or Railway accounts being
  opened, or of any partner conversation (attorney, collection agency, rent reporting).

## What is in this folder

| Path | What it is | Claude project doc |
|---|---|---|
| `strategy/business-plan-and-gtm.md` | **The main document.** Pitch (10s/30s/90s), moats, Lean Canvas, assumptions, pivot triggers, 90-day marketing plan. Appendix A landlord competitors · B adoption wall and three-channel ladder · C escalation ladder and credit-reporting position | `claude/business-plan-and-gtm.md` |
| `strategy/mcp-idea-research.md` | Original scan of three MCP ideas, the durability rule, ranked idea list | `claude/mcp-idea-research.md` |
| `strategy/cease-and-desist-evaluation.md` | Dec 2026 evaluation of expanding into cease and desist letters: six kinds ranked, state-law effects, pricing, guardrails. Kim decided Dec 20: launch all types together | not yet in project |
| `strategy/fast-mvp-deep-dive.md` | Why the legal-notice idea won; unit economics; competitor scan | `claude/fast-mvp-deep-dive.md` |
| `legal/landlord-notice-rules.md` | Pay-or-quit rules for 51 jurisdictions with statute cites. Source for migrations 003/004 in the code repo | `claude/landlord-notice-rules.md` |
| `brand/domain-name-search.md` | ~400 names screened; how noticefox.com was picked | `claude/domain-name-search.md` |
| `brand/brand-noticefox-logos.md` | Logo exploration log, rounds 1–2, design principles, pushback | `claude/brand-noticefox-logos.md` |
| `brand/brand-noticefox-logo-final.md` | Spec of the final vector logo and how it was traced | `claude/brand-noticefox-logo-final.md` |
| `investor/noticefox-deck.html` | Current deck. Open in a browser, print to PDF | not in project |
| `investor/handoff-investor-video.md` | Brief for the investor video | `claude/handoff-investor-video.md` |
| `investor/archive/noticerail-deck.html` | First deck, old name | `claude/assets/noticerail-deck-html.md` |

The logo files themselves (`noticefox-logo.svg`, the `nf-NN-*.png` concepts) are **not** in
this folder; they were delivered in another chat. Add them under `brand/assets/` when found.
Architecture and build briefs are tech documents and live in `../noticefox/docs/`.

## Settled positions and the reason for each

Do not reopen these without new evidence. If you do, record it in the Decision log.

- **Durability rule.** An MCP business lasts only where it owns a rail (no API exists), a
  trust or compliance layer, or an aggregation. A wrapper around someone's API does not.
- **Why notices.** Buildable in weeks, no licence or partnership needed to start,
  per-transaction margin from the first sale, and nobody else does the compliance layer.
  The regulations.gov idea died because the comment-filing API was shut down in Aug 2025.
- **Competitors mail; none takes on compliance.** Mailsnail, PostalForm, Letter Pilot and the
  property apps all disclaim state-specific correctness. That work is the moat.
- **Three moats:** customer vault, 51-jurisdiction compliance library, evidence chain and trust.
- **Pricing.** $19.99 certified with evidence pack, $14.99 certified, $2.49 first-class
  follow-up, $50 pack → $65 credit, $34.99 full service where a state needs several timed
  mailings, free kit plus optional donation where we cannot legally serve by mail. COGS for
  a certified letter is about $9–10.50. Never sell "N letters for $N"; certified postage
  makes that a loss. Target ≥35% contribution margin and CAC below first-pack margin.
- **One engine, three doors.** The wall is not $20; it is asking a landlord to install an MCP
  and trust a stranger. So the web wizard acquires (free value before signup, account
  created at checkout), SMS retains (first for US landlords; WhatsApp later for
  international), and MCP is distribution to agents plus the investor story.
- **Sequence of segments.** Freelancers first for marketing (nationwide, emotional trigger, no
  state law). Landlords are the repeat-revenue engine and launch second.
- **Not building yet:** lease generation (attacks free incumbents, adds template liability),
  e-sign (later, on existing documents, self-hosted DocuSeal or Documenso).
- **Escalation ladder is the repeat-revenue engine:** letter → firmer letter → attorney
  letter (partner) → BBB / state AG / CFPB complaint for business debtors → small-claims
  packet → collection-agency referral. Landlord path ends in filing prep and process server.
- **Name.** NoticeFox. "NoticeRail" was the placeholder; noticerail.com was taken.

## Legal positions (the source of the code's guardrails)

NoticeFox is not a law firm. Nothing here is legal advice, and none of it has been reviewed
by an attorney. State that plainly whenever this material is reused.

- **UPL:** templates plus the user's own facts, no advice, no novel legal argument,
  "not a law firm" everywhere. Precedent model: JusticeDirect (free tool, paid mailing,
  separate attorney tier).
- **FDCPA:** first-party debts only, attested on every letter. Third-party collection is
  refused permanently, not "later".
- **Threat language:** only remedies the sender attests they intend, phrased "intend / may".
  Never state that credit reporting will happen (UDAP and FDCPA exposure).
- **Credit reporting:** partner, never become the furnisher. Landlords via the rent-reporting
  ecosystem; others via referral to a licensed collection agency.
- **Service of process:** certified mail is valid for this notice in some states and not in
  others. Where it is not (CA, NY and the other "prepare-only" rows), say so on the first
  screen, give the notice, instructions and a proof-of-service form, and do not charge for
  mailing. Honesty about this is a trust feature, not a limitation to hide.
- **Final notices:** never send the last letter of a sequence without the landlord
  confirming the rent is still unpaid.
- **Research status must travel with the data:** every state row is either checked against
  primary sources or marked unreviewed, and unreviewed notices carry a DRAFT banner.

## Numbers to use consistently

Unit economics above. First 90 days, mid case: 600 letters, $17 blended price, $10 COGS,
about $10.2K GMV and $4.2K contribution on roughly $3.5K spend. Seed-conversation targets:
500+ letters a month, 35%+ margin, 30%+ repeat-pack rate. Market and comparables figures in
the plan and deck (60M+ freelancers, 11M landlords, TAM/SAM/SOM, Clio $1.8B, Harvey $1.2B,
Legora, Filevine, DISCO) are directional and were gathered in Aug 2026: re-verify each
against a current source before it goes in front of an investor.

## Open items

1. **Watermark decision.** The code's working tree now renders previews without a watermark
   and offers Download ("sell the mailing and the proof, not the PDF"). The plan (Appendix B)
   and deck slides 5 and 17 still say watermarked. Decide, then fix whichever side is wrong.
   If unwatermarked stands, revisit the free-kit versus paid distinction and the abuse risk.
2. **Brand palette.** Logo is green `#0F4633`; logo exploration used red `#BF3418` + green
   `#0F4F3E`; the deck is navy + cream + orange `#f26b1d`; the app is indigo `#3F51B5`. Pick one.
3. **"Notice Fox" or "NoticeFox".** Logo and deck use two words; code and docs use one.
4. **Attorney review** of all templates and the 51-state table. Budget and find counsel.
5. **Run the concierge test** and record the result here, including a null result.
6. **Stale lines in the plan:** its header still says "working name"; §2.3 calls landlord
   notices v1.1 although the build covers all 51; `legal/landlord-notice-rules.md` is titled
   "5 launch states" but holds all 51.
7. **Partners:** attorney network, BBB process, rent-reporting channel, collection-agency
   referral, Lob versus Click2Mail.
8. **Later SKUs researched but not built:** NY 5-day certified late-rent notice (RPL
   § 235-e(d), fully sendable), Iowa second notice (§ 648.3), friendly late-rent reminder,
   cure-or-quit, non-renewal.
9. **Watch:** Virginia's 14-day period sunsets 7/1/2027; x402 / agent payments; PostalForm.
10. **Cease and desist expansion** (`strategy/cease-and-desist-evaluation.md`, rev. 2 Dec 20 2026): one combined launch of debt-collector stop letter, statutory pre-suit notices (CA CLRA, MA 93A, TX DTPA) and personal harassment letters with a free protective-order kit; IP/defamation/non-compete to attorney tier only. Needs two new state tables and attorney review before launch. Counsel should also check the ladder's AG/BBB complaint rung against state extortion law.

## How to work in this folder

- Give a source link for every market, legal or competitor claim, and say whether it was
  checked against a primary source. Use web search for anything that can change (prices,
  statutes, funding, competitors); the documents here date from Aug 2026.
- Never present the legal research as verified or as advice.
- Edit documents in place for corrections; add dated appendices for new thinking, as the
  business plan does. Do not delete superseded reasoning: move it to an `archive/` folder.
- Keep the Claude project in step: when a document here changes, write the same content to
  its project path in the table above, and the reverse. This file is mirrored in the project
  as `claude/CLAUDE-research.md`.
- This folder is confidential. The compliance table is the asset the plan calls the moat.
  Keep any remote private.
- Kim likes candour: push back when a brief conflicts with evidence, and say so plainly.

## Keeping this file useful

At the end of any session that changes the thinking: update **Status** with the date, move
answered questions out of **Open items**, and add one line to the **Decision log** with the
reason. If the change affects what the product does, add it to `../noticefox/CLAUDE.md` as
well. Keep this file under about 200 lines.

## Decision log

- 2026-08-26 Chose the legal-notice wedge over court e-filing, shipping, agent memory and regulations.gov.
- 2026-08-26 Web wizard first, MCP as distribution, SMS for retention.
- 2026-08-27 Name NoticeFox; noticefox.com registered.
- 2026-08-29 Credit reporting through partners only; threat language limited to attested intent.
- 2026-08-30 Landlord research extended to 51 jurisdictions; unreviewed rows flagged; prepare-only states get a free kit; multi-step states get paid full service; confirmation before any final notice.
- 2026-08-31 Final logo traced to vector (green fox, Playfair Display).
- 2026-12-09 Research separated from the code repo into this folder.
- 2026-12-20 Cease and desist expansion: all self-serve types launch together, harassment letters added with a protective-order path, UPL handled by warnings plus a required no-legal-advice checkbox (design rule that the user picks the letter type stays).
