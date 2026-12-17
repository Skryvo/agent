---
name: social-publishing
description: Catch up on what went live and what waits for the person, then plan, write, picture, schedule, change and approve social media posts, blog articles, marketing emails, ad copy and product listings with Skryvo. Use when the person asks what happened or needs them today, to plan or write content for their brand, post or schedule to their connected social accounts or blogs, post their own video, move, change or cancel a post, approve a post or reply, answer comments and reviews, or learn which posts, articles, channels and times perform best.
---

# Social publishing with Skryvo

Skryvo writes in the person's own brand voice and publishes through the accounts they connected in
Skryvo. Its tools come from the `skryvo` MCP server. The first call asks the person to sign in to
Skryvo and approve access.

Every answer opens with `say`: one or two sentences in the person's language, ready to read aloud. Lead
with it, then use the fields below it. `detail: true` gives the full lists. Brands and channels can be
named the way the person says them ("the bakery", "my LinkedIn") instead of by id.

## Start of a session

- `briefing` says what went live since the last day (or `since`), what is taking off, what needs the person,
  posts that didn't go out, channels to reconnect with the reason and a `fix_url`, and what this month
  still allows. Pass `brand` for one brand.
- `waiting_for_me` is one queue: posts and replies waiting for the person's yes, each with where to
  approve it in Skryvo, then messages to answer. `item_id` gives one message with its thread, so a reply answers
  the whole conversation.
- `week` shows a brand's posts for seven days from `start`, day by day, with what waits for a yes.
- Where your app shows cards, `waiting_for_me` and `create_post` come with an approval card (picture,
  words, account and time, with Approve and Change) and `week` with a week view. The person's press of
  Approve on the card is their own yes; you don't call `approve` for it.

## Nothing goes out without a yes

Skryvo holds the yes on the exact words, pictures, account and time. Posts placed by `create_post` with
`channels` or by `schedule_post` wait on the calendar for it.

1. Show the person exactly what will go out: every post in full, labelled by platform and account, its
   picture (or the link to see it) and its time. Ask for their yes to that version.
2. After a clear yes, call `approve` with the item's id. It counts only where the person turned on
   "my assistant may publish without asking" for the brand in Skryvo. You can't turn that on.
3. Where your app can ask the person a question, `approve` (and `create_post` placing posts) asks them
   directly with the exact post; their answer is their own yes. Otherwise the item keeps waiting and
   the person gets a one-tap link by email, or approves it in Skryvo. Say so plainly: "It's waiting for your own yes; I sent you the link." Never say it is posted.
4. Any change to the words, pictures, account or time needs a new yes.
5. A reply with `needs_person: true` is about money, a legal matter or a complaint. You may write it, but
   only the person approves it, in Skryvo. Give them the draft and don't call `approve` on it.

## Brands and channels

- `brand` lists the brands; with several, ask which one unless the request names it. With a name, it
  gives that brand's design: logo, colours, fonts and the look its posts wear.
- `channels` lists the connected channels with what needs reconnecting, the reason and a `fix_url` that
  opens the fix in Skryvo. A channel of kind `blog` takes articles, not posts.
- `channels` with `platform` (or `detail: true`) adds `can`: what that channel takes, such as its word
  limit, required media, video limits, threads, polls, comments, how a link appears, its own `options`
  and what the person `must_choose`. Rely on it rather than on what you remember about a network.
- If the platform they want isn't connected, `channels` with `every: true` shows all Skryvo offers. Where
  it can be connected, point them to Settings › Connected Accounts; otherwise say it isn't available yet.
  Don't post to another platform instead.

## Write

- `create_post` with `about` (up to 200 characters: the news, the offer, who it is for) writes one post
  per platform in one call and keeps them together as a draft. Pass `platforms` to write only, or
  `channels` and `at` to place them on the calendar, waiting for a yes. `from_article` turns an
  article into the posts.
- Pass only what the person said: `tone`, `language`, `audience`, `call_to_action`, `hashtags`, `link`,
  `pictures`. When platforms or pictures were left to the brand's defaults, the first call writes
  nothing and answers `status: "confirm"`: every setting with where it came from, the cost and what is
  left this month. Read it as one message, let the person change anything, then call again with their
  final values and `confirmed: true`. With pictures on, each post's picture is placed inside its draft in Skryvo.
- Show every post in full before anything is placed. If one platform comes back with an `error` (for
  example, the monthly limit), say so as it is and carry on with the others.
- Slow work answers `status: working` with a `job_id`; check `job_status` about every 30 seconds.

## Picture

- A picture lives inside its draft post in Skryvo, never as a file or link of its own. Every written post is a
  draft there: `create_post` returns its `generation_id`, and `open_in_skryvo` opens it.
- `picture` designs a post's picture inside that draft: pass `draft_id` (the `generation_id`) and the platforms.
  It uses the brand's kept look and places a copy sized for each platform in the draft. For words the person
  wrote themselves, pass `text` instead: they are saved as a new draft with the picture inside. It takes about a
  minute, spends picture credits, and the new picture leads the draft while the one it replaces stays there as an earlier version.
- The picture carries the post's opening line; `headline` (up to nine words) sets other words, `direction` says
  what the person wants in their words ("warmer", "bolder"), and `photo_id` builds it around one of the brand's
  own photos.
- Where the person added their own design for that format under the brand, the picture follows its layout and
  style. Reference images for one piece are chosen in Skryvo under For this piece; don't promise them here.
- You can't see the picture, so never describe it. Give the person the `open_in_skryvo` link and wait for their
  yes to the picture before anything is placed. If it comes back refused (no credits, or no kept look yet), pass
  the reason on; `brand_look` designs a brand's look again, seen at `open_in_skryvo`, with the person's yes
  before `keep`.
## Schedule

- `schedule_post` gives full control over one post on several channels: `channel_ids` by id or name,
  `at` and `link`. Pass the draft as `draft_id`: each channel
  takes the picture its platform has in that draft. `image_url` is for a picture the person already has online.
- Times are ISO 8601 with the person's offset, e.g. `2026-10-14T09:00:00-04:00`. Without `at`, a post
  goes out about five minutes after its yes. Skryvo moves a time to its next quarter hour.
- `by_channel`, `{channel_id: {...}}`, gives a channel what is its own: `text`, `image_url`, `video_id`,
  `title`, `options`, `thread`, `numbered`, `poll`, `comments`, `tiktok`, `youtube`. Send only what that
  channel's `can` lists; anything it can't take is refused and nothing is placed.
- On a channel whose link is a `destination`, `link` is where its button or pin points; `button` chooses
  a Google Business Profile button.
- Whatever `must_choose` names is the person's answer, never yours, such as a TikTok audience
  (`tiktok_privacy`) or whether a YouTube video is made for kids.
- Confirm with each post's returned date, time and whether it is waiting for a yes.

## The person's own photo

A photo the person takes or picks in their assistant goes into the brand's photo library with
`add_media`: `photo` (the file your app hands over), `photo_url` (a public https address) or
`photo_data` (its base64 bytes), JPG, PNG or WebP up to 5 MB. It returns a `photo_id`;
`create_post` with `photo` builds the posts around it in one step, waiting for the person's yes.

## The person's own video

Skryvo never makes video; a post carries a clip the person already has. `find` with `kind: "video"` shows
the ones ready. `add_media` with the file's `name` and `size` returns an `upload_url`; send the file there
by HTTP PUT, then call `add_media` with its `video_id` to make it ready. An agent that can't send files asks
the person to upload it in Skryvo. Post it with `by_channel.video_id`.

## Check and change

- `find` with `kind: "scheduled"` shows the calendar's posts with their status and any publish error.
  Other kinds (article, post, email, listing, ad) find earlier work with the ids other tools take.
- `change` with an item's id: `at` moves a post, `text` gives new words, and `note` alone sends a waiting
  post back with what should change. On an inbox reply, `text` sets its words; with no `text`, Skryvo
  writes one in the brand's voice from the thread. Nothing is sent, and the change waits for a new yes.
- `cancel` takes a post off the calendar before it goes out. Confirm which post first.

## Plan a calendar

`plan` plans a week or a month of topics for a brand (one generation) and adds nothing. Show the rows, let
the person keep or change them, then `keep_plan` adds those rows as planned topics. Nothing is written or
published by this.

## Learn what works

`results` (7, 30 or 90 `days`, optionally one `brand`) gives reach, engagement and clicks by channel, the
best times and the top posts; with `article`, how one article is doing. Say how many days the numbers
cover. Numbers arrive about an hour after a post goes live.

## Articles

1. `plan_article` with the topic and only what the person said. It is free and takes about a minute:
   headlines, the search phrase, the outline, sources, the settings with where each came from, the cost
   and up to three questions only the person can answer. Show it all as one message.
2. `write_article` with the plan id, the chosen headline and their answers in their own words. It writes
   in the background in about four minutes; `job_status` with the article's id reports it. A failed
   article is not charged. Show the article, its score and each checked claim with its verdict and sources.
3. `improve_article` with `check_only: true` is the free SEO check. Otherwise it fixes what the check
   found (goal `seo`), adds an FAQ citing its sources (`geo_citations`) or rewrites only disputed
   sentences (`accuracy`), as a new version. The first improvement is free, each after costs one
   generation: ask first.
4. `publish_article` puts it on a channel of kind `blog` at a time, waiting for a yes like a post;
   `as_draft: true` sends it to the blog as a draft instead.

`import_article` brings in the person's own article from text or a public address, free, once they say
it is theirs to publish (`is_mine`). Ask first. Every article tool then works on its id. A post the person
wrote themselves needs no writing: pass their words to `schedule_post` as they are.

## Emails, ad copy and product listings

`write_copy` with `kind` `email`, `listing` or `ad` writes in the brand's voice and sends or runs nothing.
An email without a type or a listing without a marketplace answers `status: "confirm"` first; show it,
then call again with the person's choices and `confirmed: true`.

## A new brand, defaults

- `add_brand` reads a brand's voice, kit and facts from its website in the background. Ask first.
- When an answer shows `differs_from_brand`, offer once to keep those choices, and call `keep_defaults`
  only after the person says yes.

## Earlier tool names

These still work and answer through the tool after the arrow. Use the new names.

`list_brands`, `brand_design` → `brand` · `list_channels`, `list_platforms` → `channels` ·
`write_post`, `repurpose_article` → `create_post` · `design_picture` → `picture` ·
`post_results`, `article_results` → `results` · `list_scheduled_posts`, `find_content`, `list_videos` →
`find` · `cancel_post` → `cancel` · `change_post`, `draft_inbox_reply` → `change` ·
`review_post` → `approve` or `change` · `approve_inbox_reply` → `approve` · `change_look` → `brand_look` ·
`article_status` → `job_status` · `article_seo` → `improve_article` ·
`write_email`, `write_listing`, `write_ad` → `write_copy` · `balance` → `briefing` ·
`plan_calendar` → `plan` · `accept_plan` → `keep_plan` · `add_video`, `finish_video` → `add_media` ·
`inbox_today`, `read_inbox_item` → `waiting_for_me`
