# Meme Narrative Radar · From X posts to a daily launch brief

[中文](./product-introduction.zh.md) · [Repository home](../README.en.md)

By the time a profit screenshot reaches the group chat, the allowlist has often closed. Searching X earlier brings a different problem. Ten accounts are talking about the same idea. Which projects have actually built something new?

I split the work into two steps. **Grokbot finds the original posts on X. Codex uses this skill to check the claims.** The daily brief ranks candidates for review. I pick up to five for a deeper look, fewer when the evidence is thin.

## Reading the brief

![Sample MintDaily brief in Chinese with ten candidates ranked by research priority, network, Beijing time and first-round terms](./mintdaily-demo.png)

*This snapshot shows ten candidates. Scores indicate research priority. Check the latest announcement for timing and eligibility.*

The first three projects all mention a free mint. Each raises a different question.

- **Mathglyphs · Onchain generative art.** Can someone reproduce the image from the formula and rendering logic in the contract? How much does the second mint cost?
- **The Blocky · 3D characters from block data.** Which traits come from the block itself? When is the allowlist snapshot, and what must holders own?
- **Broodz 3D · A 2D collection goes 3D.** Can the original collection confirm the artist’s role and past work? Which holders qualify for a free mint, and what will the public pay?

An existing holder might check eligibility first. Someone without an allowlist spot can skip straight to public sale times.

## What changes when several projects share a theme?

Imagine several NFT collections claim to use quantum randomness. Trace the idea back to its source, then check how far each team has taken it.

| Question | What to check |
| --- | --- |
| Who built it first? | Compare original posts, early artwork, GitHub commits and paper dates with similar launches from the past two years. |
| Where does the technology appear? | Follow the cited paper or code to the deployed contract and generated output. A citation alone leaves implementation unverified. |
| What has the creator delivered? | Verify public identity, role and results separately. Look for distinct collectors and repeat buyers for art, sustained use and maintenance for tools. |
| Who is discussing it independently? | Group reposts of the same announcement. Separate giveaways, wallet submissions and allowlist tasks from independent discussion. |
| Who can participate, and when? | Compare the original post, launch page and contract. Check allowlist windows, public sales, trading starts, delays, prices, limits and signature requirements. |

For each shortlisted project, answer two questions. **Why check this one today? What evidence would change the ranking?**

## Try it with your own sources

Ask Grokbot for original X posts with links, timestamps and time zones. Give those results to Codex with this skill loaded, then use the following prompt.

> Cover the rest of today and tomorrow in Beijing time. Find trading launches, presales and NFT mints. Separate public sales from allowlists. List live, postponed and unconfirmed events separately. Compare similar projects by origin, implementation and creator track record. Select up to five for deeper research. Include the original post, the reason for inclusion, the strongest counterevidence and the next check for each. Mark missing facts as unknown.

[Research rules](../references/radar.md) · [Skill](../SKILL.md)
