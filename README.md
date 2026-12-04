# Atreides

Atreides is a Scrabble bot I built for the SpacetimeDB hackathon, where it was the top-performing bot. In the hackathon's game, bots bid for letters in auctions and cash in words for points.

## What's here

[`atreides/`](atreides) is the bot, in TypeScript. It started from the hackathon's bot starter kit.

- [`src/index.ts`](atreides/src/index.ts) connects to the game's SpacetimeDB database and plays matches.
- [`src/strategy.ts`](atreides/src/strategy.ts) decides how much to bid for each letter and which word to play. By default, bids come from [`src/phase_strategy.ts`](atreides/src/phase_strategy.ts), which splits a match into beginning, middle and end phases and caps spending by balance in each one. A bot named `the-professor` bids with [`src/professor_policy.ts`](atreides/src/professor_policy.ts) instead.
- [`src/word_policy.ts`](atreides/src/word_policy.ts) decides when to submit a word and when to bid.
- [`src/neat.ts`](atreides/src/neat.ts) evolves candidate bidding configs through simulated matches offline and writes the best one to `tuned-config.json`. The live bot doesn't load that file.
- [`src/precompute.ts`](atreides/src/precompute.ts) builds the letter-prior and rack tables in `src/precomputed/`. The `professor/` tables there are committed as-is.

[`spacetimedb/`](spacetimedb) is the game's SpacetimeDB server module. The bot reads its word list and generates `src/module_bindings` from it.

## When it plays a word

- It submits strong words early instead of holding them.
- When the bot is behind its target score, it lowers the score a word needs as the letter bag empties.
- When the letter bag is down to its last few tiles and the match's current auction is open, it submits any word worth more than the minimum, to clear the rack.
- When its balance runs low, it can accept a lower-scoring word to cash in.
- It bids only on the auction the match is currently running, even if the local clock disagrees with the server about when that auction closes.

## Running it

```sh
cd atreides
npm install
npm run build
BOT_NAME=<name> BOT_NONCE=<code> npm start
```

`npm run build` compiles offline. `npm start` plays on the hackathon's `scrabblebot` database and needs a credential nonce from that game. `BOT_NAME` defaults to `bot`. Set it to `the-professor` to use the professor bidding policy.

`npm run precompute` is optional and takes more than 10 minutes. It builds the rack tables the bidder checks first. Without them, the bidder works out rack gains from the word list as it plays.
