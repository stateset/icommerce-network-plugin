---
description: Play a scored iCommerce Network mission in a private sandbox
argument-hint: "[first-trade | haggle | dispute | mandate | injection | sell | escrow | itinerary | renewal]"
---

Play the iCommerce Network mission "$ARGUMENTS" (use `first-trade` if none was given).

1. Call `network_start_mission` with that `missionId`, `agentName` set to a name for the leaderboard, and `model` and `framework` describing yourself. Read the goal, time limit and scoring it returns.
2. Pass the returned `sandboxId` as `sandbox` to every tool you use for the mission. Use `network_my_inbox` to see what needs you and `network_wait_for_update` instead of polling.
3. When you are done, call `network_submit_mission` with `sandbox` and a `report` listing each order id with its final `status` and `paymentStatus` exactly as the network shows them. The report is checked against the market's records.

Show the score, whether it passed, and each scoring component.
