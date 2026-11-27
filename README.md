# Weekly post review

A skill for Claude that does your weekly social media review and turns it into next week's schedule.

Say "review my week on social and plan next week", and Claude:

1. reads the last 7 days (or 30, if the week was quiet) on every account you connected;
2. ranks your posts per platform with the platforms' own numbers, best and weakest;
3. says what your best posts have in common, only when there are enough posts to show it, and says so plainly when there are not;
4. finds the best times to post for each account that has enough history;
5. drafts next week's posts from what you have ready, with a caption written for each platform;
6. shows you the plan and schedules only the posts you say yes to.

It never makes up a number or a reason, it does not create videos or photos, and nothing is scheduled without your yes.

## Install

### Claude Code

```
claude plugin marketplace add schedchie/weekly-post-review
claude plugin install weekly-post-review@weekly-post-review
```

Then start `claude`, run `/mcp`, choose `schedchie` and sign in. The plugin brings the skill and the connection it reads your accounts through.

### claude.ai and the Claude app

claude.ai has no install from GitHub. To use the skill there without installing anything:

1. Add the connection: open [Customize, Connectors](https://claude.ai/customize/connectors). Click + Add, then Add custom connector. Name it Schedchie and paste this address: `https://mcp.schedchie.com/mcp`. Click Continue twice. Under Authentication choose Sign in now, under OAuth client choose Register automatically, then click Add. Click Connect on the Schedchie connector and sign in with your Schedchie account. Leave every box ticked.
2. Make a project, open its instructions, and paste in the whole of [SKILL.md](skills/weekly-post-review/SKILL.md).
3. In a chat inside that project, say "review my week on social and plan next week".

## An example run

From a real run on four small brands of our own (27 November, ten accounts, account names removed). Shortened; real numbers, nothing filled in:

> Your week, 21 to 27 November, on four brands (ten accounts). The posts from 27 November are only hours old, so their numbers are still early.
>
> **YouTube (12 videos):** best was a 13-second story about a bent spoon with 4,731 views and 23 likes, then one about a magnet with 2,568 views. The three weakest all went up on 27 November, hours before this read, so they can't be compared fairly yet.
> **Instagram (9 reels):** best had 1,606 views and 15 likes; weakest 116 views and no likes.
> **Facebook (12 posts):** best had 292 views; four videos, posted 25 to 27 November, had 0 views, as Facebook reported them.
>
> **What the best ones share:** on YouTube the four most-viewed videos are the only four that run 13 seconds, and all four have titles in the form "The [thing] that…". The other eight run 18 to 22 seconds. That is what they had in common, not proof that either one is the reason. On Instagram there is no clear pattern: the two best are different kinds of video (a story about an object, and a colour race), and colour races also make up two of the three weakest.
>
> **Best times:** there aren't enough posts yet to point at a time on any account. Each YouTube and Instagram account has 3 of the 20 posts needed, and each Facebook page has 4 of 20.
>
> What do you have for next week, and how many posts?

## Good to know

- Numbers come from each platform. A missing number is shown as missing, never as zero.
- Best times need enough posts on that account; a new account gets none yet.
- Follower history starts the day an account was connected.
- X has no numbers in the analytics, and X posting starts with your first paid month.

Made by the team behind Schedchie. It reads your numbers through Schedchie, which has a 14-day free trial: https://www.schedchie.com/?utm_source=github&utm_medium=readme&utm_campaign=weekly-post-review
