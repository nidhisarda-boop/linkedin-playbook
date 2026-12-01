# joblet CEO LinkedIn playbook

An internal tool for joblet.ai's CEO LinkedIn program. The team writes the posts. Claude keeps a living playbook, checks every draft against it, and learns from trending posts and from how our own posts perform.

**Live app:** https://claude.ai/artifact/H4ddm3LuNtfj8ogvJAnqVS

## Important: where this runs

`index.html` runs inside claude.ai as a published artifact. It relies on two claude.ai runtime capabilities:

- `sample` for the Claude calls (draft checks, trend analysis, results review, topic ideas)
- `db` for the shared playbook, results log and trend history

Opened anywhere else (GitHub Pages, a local file), the page loads but those features don't work. This repo is the source and version history, not a deployment. To run it standalone, replace those two capabilities with a backend that holds an Anthropic API key and a database.

## How the loop works

1. **Feed trends:** paste up to 15 trending US recruitment and AI posts. Claude explains why each landed and adds patterns to the playbook as hypotheses.
2. **Check a draft:** the team pastes a post and gets a score, pass/fail on each relevant rule, fixes, alternative hooks, and the variable the post tests. Local checks catch em dashes, unfilled placeholders, too many hashtags and links in the body.
3. **Log results:** about 48 hours after posting, enter impressions, reactions, comments and reposts.
4. **Review results:** each tested rule is scored win or loss. A rule becomes proven after 2 wins and is retired after 2 losses with no wins.

Engagement rate = (reactions + 2 × comments + 3 × reposts) / impressions.

## Data model (claude.ai artifact db)

| Path | Contents |
| --- | --- |
| `playbook/main` | `rules[]` (id, text, type do/avoid, status testing/proven/retired, wins, losses, trendHits, evidence, source) and `changelog[]` |
| `posts/{id}` | Approved draft, writer, reader, score, experiment, rules tested, results, learnedAt |
| `trends/{id}` | Batch date, post count, takeaway, per-post analysis |
| `settings/context` | Company context and CEO voice used in every prompt |

## Updating

Edit `index.html`, then republish it to the same artifact link from claude.ai so the live app and this repo stay in sync.
