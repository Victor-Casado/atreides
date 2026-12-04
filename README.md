# Atreides

Atreides is a Scrabble bot I built for the SpacetimeDB hackathon, where it was the top-performing bot. In that game, players win letters in auctions and cash in words for points.

This repo holds one piece of the bot: the word policy in TypeScript, with its tests. The rest of the bot, including its config, is not here.

## What the word policy does

[`atreides/src/word_policy.ts`](atreides/src/word_policy.ts) decides when to submit a word and when to bid on a letter auction.

- It submits strong words early instead of holding them.
- When the bot is behind its target score, it lowers the score a word needs as the letter bag empties.
- When the letter bag is down to its last few tiles and the match's current auction is open, it submits any word worth more than the minimum, to clear the rack.
- When its balance runs low, it can accept a lower-scoring word to cash in.
- It bids only on the auction the match is currently running, even if the local clock disagrees with the server about when that auction closes.

## Running the tests

[`word_policy.test.ts`](atreides/src/word_policy.test.ts) has 7 tests and uses Node's built-in test runner. The policy reads its thresholds from `config.ts` in the full bot, so the tests need that file next to `word_policy.ts`:

```sh
npx tsx --test atreides/src/word_policy.test.ts
```

Without `config.ts`, the run stops with `Cannot find module './config.js'`.
