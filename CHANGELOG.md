# Changelog

## Merced (0.01), 2026-12-30

The first version, built into XBOX AI.

### Model and data
- xboxLM language model and matching tokenizer.
- 202 help articles: mods, BIOSes and which revisions they fit, error codes, repairs, FTP, drives, RAM, and Xbox history.
- 989 Xbox games, 933 with a description.

### In the app
- Duke, the agent, answering from live console readings, the library, the game list and XBINS releases.
- A topic picker that works alongside the model to choose what to look up.
- Follow-up questions about the last thing asked.
- Console diagnostics.
- A use-at-your-own-risk notice to accept on first start.

### Known limits
- All 165 questions used for tuning are routed to the right topic. New wording will do worse: the last batch tried
  before tuning on it got 35 of 40.
- Some answers are weak even when the topic is right.
- Speed has been measured in an emulator, not on real hardware.

## Withdrawn

### San Diego (0.02), 2026-12-30
An early build published to test updating from the console. Its release was removed; Merced replaces it.
