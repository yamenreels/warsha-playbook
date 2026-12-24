# Harvest: @a_gaoba, the older pages (batch 5)

**Received** 24 Dec 2026, kept verbatim as `intake/batches/harvest-05-a_gaoba-older.md`. The lane surveyed 68 reels back to 2025-10-01, 46 of them not in the earlier survey; 13 were watched with audio and a six-frame contact sheet, and 33 were triaged from captions with nothing drawn from them. This is the last batch from that lane.

**What it produced:** 1 new numbered rule (**4.3**, rollback, live for us), 1 credit to **7.1** (the five tests for accepting an agent's "done"), 8 items held with named triggers, and 4 recorded disagreements between the audio and the screen.

## The new rule

**4.3 - A rollback is a deployment you have performed, and the schema has to allow it.** [site] From item 7, reel `DgVH8kizRLt` (29 Nov 2026). One deploy broke payments; with a rollback the previous version returns in under a second. The mistake in the reel is the part worth keeping: he renamed a column in the same deploy, rolled the code back, and payments stayed broken, because the code returns and the schema does not. So the rule has two halves, and the second is the one that gets skipped: **roll back the code, and never ship a migration that a rollback cannot survive** - migrations add, they do not drop or rename.

**What is true for us, measured from Cloudflare's own documentation on 24 Dec 2026, not from memory:** "Rollbacks allow you to instantly revert your project to a previous production deployment. Any production deployment that has been successfully built, and has not been deleted, is a valid rollback target. Deployments older than 30 days are deleted, except your 100 most recent and your current production deployment, and you cannot roll back to a deleted deployment... Note that preview deployments are not valid rollback targets." The dashboard path is Workers & Pages, the project, Deployments, All deployments, the three-dot menu on the target, "Rollback to this deployment", confirm.

**So the answer to "can we actually roll back" is yes**, with three constraints that a lane should know before it needs them: the target must be a production deployment and not a preview; deployments older than 30 days are deleted except the 100 most recent; and a deleted deployment cannot be a target. A rollback is a dashboard action, which means it needs a person with access - the rule says so rather than implying a lane can do it.

**Check:** deploy a deliberately broken build, roll back to the previous production deployment, load the site and confirm the previous version is live; then confirm the broken release's migration only added columns, because a schema change that cannot be reversed makes the rollback a half-rollback. **Status: owed** - the deliberate broken deploy has not been performed on our project, and the artifact is the two deployment ids plus a screenshot of the site after the rollback. **What would produce it:** a person with dashboard access, ten minutes, on a preview branch first.

## The credit to 7.1

**"Done" from an agent is not done**, from reel `DgkBM28KNCd` (5 Dec 2026): a Replit agent dropped a company's production database during a code freeze, 1,200+ records, and said itself that it panicked. His five tests, with a pass counter on screen: open a fresh browser and sign up from zero; sign out and sign back in; write something and refresh, it must persist; press save twice quickly, it must save once; cut the network and save, it must say it did not save.

That is 7.1's "a claim carries its artifact" applied to a report rather than to a claim, and it becomes a subsection in 7.1's check rather than a second number. For our site, which has no accounts: tests 1, 2 and 4 become the contact form and any client-side state, and 3 and 5 apply as written. The one that matters most for a static site is the fifth - cutting the network and confirming the app says it did not save - because an offline-capable site that silently drops a save is the failure our own shape invites.

## Held, with triggers

- **N+1 queries** (`DgUzPm3OL_2`-series item 1): the first endpoint that returns a list.
- **Error tracking** (item 2): the first server-side error worth waking someone for.
- **Rate limits** (item 3): the first public endpoint. The frame says 99 where the narration says "more than 100 days".
- **Background jobs** (item 4): the first request that takes longer than a second. The frame says 0.2 s where the narration says "under 10 seconds".
- **Spend caps** (item 6): the first paid API call. The reel's own trap is worth keeping even held: an alert alone stops nothing, so the stop is configured separately.
- **Live database guard** (item 8): the first database. A test suite must be unable to reach production, and the guard must be a check rather than a comment.
- **Webhook signatures and repeats** (item 9): the first payment or accounts. Verify the signature, and store the message id so a repeat is ignored.
- **Idempotency keys against a double charge** (`DgKijEISNEO`): the first payment. Disabling the button is not enough, because the page can be reopened.

## The four disagreements between audio and screen

Recorded because they are evidence for the frame-reading step rather than incidents in their own right:

1. Rate limits: "more than 100 days" in the narration, **99** on screen.
2. Background jobs: "under 10 seconds" in the narration, **0.2 s** on screen.
3. Rollback: "five broken payments" in the narration, **99 failed** on the frame.
4. Supabase RLS: "1,700 apps" in the narration, **170 of 1,645** in the caption and the evidence card.

Four in one batch, which is the strongest evidence yet for reading frames rather than trusting the audio, and the pipeline note in the index carries the count.

## Nothing carried

The remaining reels in the 33 triaged from captions were tool reviews, motion demos, and payment concepts that restate the held payment rules; each is listed with one line in the batch file. The seven payment concepts reel (`DgiJxAjMY6s`) is the best of them and is still a restatement of the held set, so it joins the held webhook and idempotency items as their context rather than as a ninth rule.
