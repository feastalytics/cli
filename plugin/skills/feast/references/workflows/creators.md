# Creator sourcing

Restaurants recruit local creators to visit and post about them. A recruitment ad brings applicants in; from there it's a queue of decisions: approve the applicant, then later approve the content they made. Both decisions text the creator, so neither is a quiet status change.

### The model: the application IS the visit row

There is no separate application object. One row covers a creator's whole journey with a location, and you read the stage off its columns rather than a single status field:

- `approvalStatus` `pending_approval` → awaiting your decision, then `approved` or `denied`.
- `startTime` **null** on an approved row → they're approved but haven't booked yet. Set → scheduled.
- `preVisitConfirmationStatus` `confirmed` → they confirmed they're coming.
- `postVisitFollowUpSentAt` set → the visit is done.

**Gotcha:** denying an application stamps `postVisitFollowUpSentAt` and every content follow-up with the current time, as the way to suppress the remaining message sequence. So a denied row looks *completed* on those timestamps. Always pair a timestamp check with `approvalStatus == "approved"`.

### Setting up the program

The program lives on a **location**, not the organization: one config per `locationId`, which you get from `queryData interface.location`.

`updateInfluencerBoardConfig` is an **upsert**. There is no create tool: call it for a location with no program and it writes one, seeding a 5000-cent dining credit and leaving `landingPageConfirmed`, `passConfigured` and `reimbursementEnabled` false. Omitted fields are left alone on subsequent calls. `foodCreditAmountCents` has a floor of 2500.

**Every program is apply-only.** Creators apply, the approver reviews them, and the creator AI agent texts approved creators to book the visit. There is no scheduling mode to choose.

**The setup task and the launch check agree.** The *Design creator program* task and the launch both need a positive credit and `landingPageConfirmed: true`. Since the credit is seeded at 5000 and can't go below 2500, `landingPageConfirmed` is the one field you actually have to set.

Other fields worth knowing on the same call:

- **`maxCreatorsPerMonth`** caps how many creators the location's recruitment ads source per calendar month. When the cap is reached every recruitment campaign at the location pauses automatically until the 1st of the next month; changing or clearing the cap (`null`) reconciles the campaigns immediately, so raising it can restart paused ads.
- **`agentPaused: true`** turns the creator AI agent off for the location: no AI replies, visit reminders or content follow-ups until it is set back to `false`. Texts sent by people (including `sendText`) deliver as usual.
- **`reimbursementEnabled`** switches the board from comping the meal to reimbursing a meal the creator paid for, and `foodCreditAmountCents` becomes the reimbursement cap rather than a dining credit. It changes what creators are promised on the landing page, brief and rights agreement, so **never set it unless the client asks for it**. See *Reimbursing boards* below.

**Read the settings with `queryData`**, one row per location in `creators.creatorBoardConfig`, keyed by `configId` (the location id):

```json
{ "schemaName": "creators", "objectTypeName": "creatorBoardConfig",
  "commands": [{ "type": "filter", "filter": { "$configId": { "string": "<locationId>", "match": "EQ" } } }] }
```

No row means the location has no program; drop the filter to see every location's program at once. The row includes the location's recruitment Meta campaign, ad set and saved status (`recruitmentFacebookCampaignId`, `recruitmentFacebookAdSetId`, `recruitmentStatus`). These are the stored values: `recruitmentStatus` is what Feast last set, not a live read from Meta. A null setting means its default: `minFollowerCount` 1000, `creatorBonusAmountCents` 10000 ($100), `maxBookingDaysOut` 14 days, `minBookingHoursNotice` 24 hours, and no cap for the other limits. **Read it before writing recruitment copy**: the dining credit, creator bonus and follower minimum you're supposed to quote live here and nowhere else. It's also how you check the bonus is non-zero before calling `updateCreatorSubmission` with `decision.approvalType: "ad"`.

### Booking windows

Read windows with `queryData` on `creators.creatorAvailability` (one row per window), and write them with `setAvailability`. A location's windows:

```json
{ "schemaName": "creators", "objectTypeName": "creatorAvailability",
  "commands": [{ "type": "filter", "filter": { "$locationId": { "string": "<locationId>", "match": "EQ" } } }] }
```

Filter on `campaignId` instead for one campaign's windows, or drop the filter for every window in the organization.

A window's `block` is one of three shapes: `once`, with a `utcStart` and `utcEnd`; `weekly`, with start and end hour/minute, the `utcDaysOfWeek` it repeats on, and `blockUtcStart` for when the repetition begins; or `closed`, a day (or part of one) creators cannot book, with a local `localDate` (YYYY-MM-DD) and optional local `localStartTime` / `localEndTime` (HH:mm, both or neither). A closed block wins over every open window at that location.

**Everything is UTC and the restaurant will describe it in local time.** For weekly blocks `utcDaysOfWeek` is the day of week *in UTC*, so an evening local window that crosses midnight UTC lands on the **following** day: 9pm Friday New York is 02:00 Saturday UTC, and writing `Friday` there opens the wrong night. Convert the day and the time together, never just the time. This fails silently: you get a valid window on a day nobody asked for. The same applies in reverse when you read windows back: convert each window to local day and time before describing it to the restaurant.

**Set `campaignId`, not just `locationId`.** It's optional in the schema and required by the task: *Set booking windows* completes only when a window carries the first campaign's id. Without it the window books fine and the task stays open forever.

**A window carries a brief, so the time a creator books can decide their brief.** A window's brief is its `strategyId`, or when that is unset, its campaign's only live brief (none when the campaign has several). When the creator texts to book a time and their visit has no brief yet, the creator agent attaches the brief of the window that time falls in, and the pre-visit confirmation and 1-hour reminder texts link it. To run several briefs at one location (brunch, lunch, dinner), give each brief its own campaign and its own windows that don't overlap, with `strategyId` on each window. Three things undo it:

- **A brief already on the visit wins.** Booking never replaces one. An application through a landing link that carries `campaignId` gets that campaign's brief at once, so for an ad that covers several briefs, link the landing page without `campaignId`; nothing else reads it.
- **Overlapping windows with different briefs** give whichever window is found first.
- **A time set through `updateCreatorVisit` attaches no brief.** Only the creator agent's booking does, so let the creator book by text, or tell the user to pick the brief on the Creator approvals page.

**`setAvailability` replaces a whole scope, so read before you set.** The scope is one `locationId` plus one `campaignId`. `campaignId: null` is the location-wide scope: windows with no campaign, and every closed day. Each call sends the full list of blocks that scope should end up with:

1. Read the scope: the `creatorAvailability` query above filtered on `locationId`, keeping the rows whose `campaignId` matches (no `campaignId` for the null scope). Leave out rows with a `visitEventId`; those are windows made for one visit, and `setAvailability` never touches them.
2. Edit that list: change, add or drop blocks. Keep each entry to `block`, `allowOverlappingVisits` and `strategyId`.
3. Send `{ locationId, campaignId, blocks }` with the whole list. A block you send back unchanged keeps its id; a block you leave out is deleted; anything new is created. An empty `blocks` clears the scope.

```json
{ "locationId": "<locationId>", "campaignId": "<campaignId>",
  "blocks": [{ "block": { "type": "weekly", "weekly": { "utcStartHour": 16, "utcStartMinute": 0, "utcEndHour": 19, "utcEndMinute": 0, "utcDaysOfWeek": [3], "blockUtcStart": "2026-10-01T00:00:00.000Z" } }, "allowOverlappingVisits": false }] }
```

It returns the scope's rows after the write, with their ids, and `{ created, deleted, unchanged }`. Check the counts: `deleted` you did not expect means a block was left out of the list.

To close a day, read the location-wide scope (`campaignId: null`), add `{ "block": { "type": "closed", "closed": { "localDate": "2026-10-14" } } }` to it and send it back with `campaignId: null`. A closed block sent with a `campaignId` is rejected. To reopen the day, send the scope again without it. Deleting or narrowing an open window closes future slots but does not cancel visits already booked inside it; those are separate rows.

### The creative brief

`createCreativeStrategy` has two paths behind one tool, and only one of them finishes synchronously:

- **`awareness`**: assembled from a fixed template and saved before the call returns. `generationStatus` comes back `complete`.
- **`cta`**: handed to a background LLM. Pass `"wait": true` and the call holds up to 20 seconds; if `generationStatus` still reads `"generating"`, **re-read it with `queryData` on `creators.creativeStrategy` every few seconds until `generationStatus` reads `complete` or `failed`** before using the brief or quoting anything from it:

  ```json
  { "schemaName": "creators", "objectTypeName": "creativeStrategy",
    "commands": [{ "type": "filter", "filter": { "$strategyId": { "string": "<strategyId>", "match": "EQ" } } }],
    "args": { "fields": ["strategyId", "title", "generationStatus", "failureReason"] } }
  ```

  Drop `fields` to get the whole brief (`briefMarkdown`, `concepts`). The `jobId` and `jobType` that come back track the same run through `getJob`; reach for that only when the strategy reads `failed` and you want the job's `errorMessage`.

`updateCreativeStrategy` is the revision step. Two things to get right: omitting `strategyId` **creates a new strategy** instead of editing the one you meant, and a field you send replaces the stored one whole (fields you leave out keep their stored values), so read first (the same `creativeStrategy` query without `fields`), apply your edits to the full `concepts` array, and send the whole thing back. Generating into a strategy that isn't a draft is rejected rather than silently overwritten.

### Recruitment creatives and the recruitment ad

The ads that bring applicants in are tool-drivable end to end:

The images are a statics studio set: one image per layout of a creator recruitment format, with the brand's name, logo and city, the food credit and bonus from the location's `creatorBoardConfig`, and hooks written for the restaurant.

1. `createRecruitmentCreatives` with `{ "locationId": "...", "campaignId": "...", "photoUrls": [...] }`. `campaignId` is the recruitment campaign: the set takes that campaign's brand (its site's name and logo, which matters when two brands share a location), and the tool resolves the campaign's recruitment offer and returns its `offerId`. `photoUrls` picks the photos (food, no people); each must be an organization photo upload (`getMediaUploadUrl` scope `organizationFilePublic`, `sourceUrl` copies one from a link), and a photo still being read refuses the call with `PRECONDITION_FAILED`, so call again after about a minute. Leave `photoUrls` out to use the brand's labelled food photos. `formatId` picks the series (`static_local_creators` by default, or `static_creator_invitation`). Set the credit and bonus on the location's `creatorBoardConfig` first: the images print them.
2. The call returns `projectId`, `pieceIds`, `versionId` and `offerId`, and the set renders in the background for about a minute. Read it with `queryData` `content.staticVersion` filtered on `versionId`: `renderStatus` reaches `ready` (or `failed` with `errorMessage`), `checks` lists what the layout and vision checks found, and `renders` holds each image's private file key (`jpgKey`). A file key is not a link: hand the `jpgKey`s to the chat agent, which texts them as images, to show the user the draft.
3. Changes: send `requestStaticEdit` a note on the piece (or call `createRecruitmentCreatives` again with other photos; the same settings return the same version, `force: true` makes a new one), then read the new version's keys the same way and show it again.
4. Once the user is happy, `approveStatic` with `{ "pieceId": "..." }` (the newest finished version by default). It refuses a version with an error check: fix it with `requestStaticEdit`, or pass `allowErrors: true` when the user accepts it. It returns the images' creative library keys in order.
5. Publish through the `recruitment` template in `ads.md` with the approved keys as `libraryAsset` creatives, declaring the **`linkRecruitmentOffer` effect** with the `locationId` and `staticVersionId` set to the approved version (no `offerId` or `creativeIds` needed); the publish is refused without the effect. The effect links the location's creator board (which the sourcing cap and dashboard spend read), records the set on it, and texts the program's approver that sourcing is live.
6. Copy rules for the ad live in `ad-copy-creator.md` (`recruitmentAdCopy`; conflating it with guest copy is the classic failure).

**The user's own graphics** publish as they are, without the studio: upload each with `getMediaUploadUrl` scope `creativeLibrary`, pass the keys as `libraryAsset` creatives to the `recruitment` template, and declare `linkRecruitmentOffer` with just the `locationId`.

Never publish older recruitment images or raw photos in place of the set. There is no tool listing older recruitment images; they predate the studio.

**Finding a location's set later**, with no ids at hand: `queryData` `creators.creatorBoardConfig` filtered on `configId` = the location, pivot `staticProject`, pivot `staticPiece`. The `set` piece's `pieceId` is what `requestStaticEdit` and `approveStatic` take, `currentVersionId` is the newest finished version, `approvedVersionId` the approved one. `content.staticVersion` filtered on `pieceId` lists the versions with `renderStatus`, `checks` and the images' file keys in `renders`. The board's `recruitmentStaticVersionId` is the version whose images are on the live ad.

### The decision loop

1. The approval queue is `creators.creatorVisitApplication` with `approvalStatus` `pending_approval`, across every location: run the *Pending applications* query under *Everything else* below for names and handles, the *Instagram stats* query beside it for **follower counts**, which are usually the deciding factor, and the *engagement* queries after it for engagement rate and recent reel views. Each application carries the brief assigned to the visit as `strategyId`, null when no brief is assigned. Read the briefs' titles and campaigns in one call:

   ```json
   { "schemaName": "creators", "objectTypeName": "creativeStrategy",
     "commands": [{ "type": "filter", "filter": { "$strategyId": { "strings": ["<strategyId>", "<strategyId>"] } } }],
     "args": { "fields": ["strategyId", "title", "campaignId"] } }
   ```

   **Check `strategyId` before approving**: the approval text links whatever brief the visit carries at that moment. A null brief is fine when the location's windows carry briefs (see the windows section above): the creator gets the brief of the time they book, and approval just says you'll reach out to book. When the windows carry no brief, a null brief means the creator never gets one, so have the user pick one on the Creator approvals page first; no tool sets a visit's brief directly.
2. `updateCreatorVisit` with `{ "eventId": "...", "status": "approved" | "denied" }`. **This texts the creator immediately**: approved sends their booking link and creative brief, denied sends a decline. A denial is reversible: approving a denied row later sends a "we changed our mind" text and re-arms the scheduled texts. Approval also **consumes the location's monthly creator sourcing allowance**, and recruitment auto-pauses once that limit is reached, so an approval is both a message and a spend. Confirm with the user before working through a queue; don't batch-approve on your own initiative. **Preview first with `dryRun: true`**: it returns the exact creator text(s) the same call would send and writes nothing, so show the user that before the real call. Approving a row that isn't actionable is a no-op and comes back with `changed: false` rather than texting twice.

   The same tool is how you reschedule and how you record what happened. `startTime` set to a date texts the creator a confirmation and alerts the approver; `null` clears the time and texts the creator asking for a new one. `startTime` is rejected while the row is `pending_approval` and in any call that passes `status: "approved"`, so approve first, then set the time in a second call (`status: "pending_approval"` clears the time itself; don't pass `startTime` with it). `status` also accepts `confirmed`, `visited`, `missed`, `issue` and `cancelled`; of these only `cancelled` texts the creator. `locationId` moves the visit to another location with a creator program and texts no one, so tell the creator yourself. `notes` sets staff notes shown on the scanner, never sent to the creator. Pass `sideEffects: false` to make any update silent (same field writes, but no creator text, no allowance spend, no post-approval automation), which is what you want when correcting a record after the fact rather than making the decision now.
3. The creator books, visits, and submits content on their own; none of that is driven from here.
4. The content review queue is `creators.creatorSubmission` with `status` `submitted` (and `revision_requested`, which is waiting on the creator), newest first:

   ```json
   { "schemaName": "creators", "objectTypeName": "creatorSubmission",
     "commands": [{ "type": "filter", "filter": { "$status": { "strings": ["submitted", "revision_requested"] } } }],
     "args": { "order": { "field": "submittedAt", "direction": "DESC" } } }
   ```

   A submission carries `visitEventId` and `userId` but not the creator's name, handles or the visit's location: read those from `creatorVisitApplication` filtered on `eventId` (`{ "$eventId": { "strings": [<visitEventIds>] } }`) with the `influencer` join from the *Pending applications* query.
5. `updateCreatorSubmission` with `{ "submissionId": "...", "decision": { "status": ..., "approvalType": ... } }`. `status` is `approved`, `rejected`, `revision_requested`, or `under_review`. **Approving texts the creator too**, unless you send `skipApprovalText: true` (use that only for silent record corrections). `revision_requested` always texts: it sends your `feedbackMessage` verbatim plus a resubmit link, so write it as something the creator will read, not an internal note. **Always send `approvalType` explicitly when approving**, because an omitted one means `"ad"`: `"ad"` means the content may run in paid ads, stamps the board's bonus on the submission and marks it pending (paid later through `createInfluencerPayout`), and is rejected when the board's bonus is zero; `"organic"` is for content only on their own channels, and earns no payout. Re-approving an approved submission is rejected, except upgrading an `organic` approval to `ad`.

### Paying the bonus

Over the MCP server `createInfluencerPayout` is not available: the client pays creator bonuses in the dashboard, so point them there. On the CLI it remains available, as follows.

`createInfluencerPayout` with `{ "eventId": "..." }` charges the organization's card and starts the creator's bonus on its way. **Never call it on your own initiative**: every call needs the client's explicit, fresh approval to pay this specific creator; a standing instruction doesn't count. The endpoint enforces its own preconditions (a submission approved with `approvalType: "ad"`, no payout already active for the visit: one per visit). The amount defaults to the bonus stamped on the submission when it was approved (falling back to the board config), grossed up to cover the Stripe fee; pass `amountCents` only when the client explicitly asks to pay this one creator a different amount. It applies to this payout only, is written back to the submission so reporting matches what was paid, and leaves the board config unchanged. A visit whose only attempts are FAILED or REFUNDED may be retried, which voids the earlier attempt's open invoice first. After the charge, Stripe webhooks carry it to the creator with no further action from you. Follow progress in `queryData` `creators.creatorPayout`, joined to the visit on `visitEventId`.

### Reimbursing boards

On a board with `reimbursementEnabled`, the creator pays for the meal and uploads a receipt with their submission, and the client pays them back by their own means (up to the `foodCreditAmountCents` cap). `updateCreatorSubmission` with `{ "submissionId": "...", "reimbursementPaid": { "note": "..." } }` **moves no money**: it only records that the client already sent it. **Call it only after the client tells you the money has gone out.** The submission must be approved with its reimbursement pending; a submission with no receipt was never on a reimbursing board and is rejected. Read the receipt total (`receiptTotalCents`) and `reimbursementStatus` off the `creatorSubmission` row before recording anything. A call may carry both a `decision` and `reimbursementPaid`: the decision is applied first and the reimbursement is checked against the decided submission, so approving and recording the reimbursement in one call works. If either part is refused, nothing is saved and no text is sent.

### Conversations

`listCreatorConversations` is the "who is waiting on a reply" queue: every creator's SMS thread with `hasUnread` (their last message came in after ours and nobody has marked it read, so a human needs to answer), the last message body, time and direction, the creator's handles, `visitLocationIds` (every location they have a visit at, in any status), and a derived `visitStatus` chip that's more reliable than reading raw columns.

`getConversation` with `{ "participant": { "type": "creator", "creator": { "userId": "..." } } }` loads the full thread behind a row plus the creator's activity in the organization (the application, the decision, the visit and its outcome, submissions and their decisions, payouts, the agent's escalations and pending replies), newest first. Texts come inline (`receivedText.text`, `sentText.text`: body, direction, status, and whether the agent, an automation or a person sent it); every other event is a `ref` `{ "object", "id" }` to read with `queryData` (`creators.creatorVisitApplication`, `creators.creatorSubmission`, `creators.creatorPayout`). Pass `eventTypes: ["receivedText","sentText"]` for the messages alone, page with `cursor`, and `describeSchema ConversationEvent` lists every kind. It is a 404 when the creator has no application in the organization or no phone number on file. Read it before characterizing an exchange or drafting a reply; the queue's last-message snippet is not enough context to speak for a whole conversation.

**Replying is `sendText` with `{ "to": { "type": "creator", "userId": "..." }, "message": "..." }`.** It is a real SMS, sent immediately, with no undo and no scheduling. **Show the user the exact text and get their go-ahead before sending**; drafting is yours, sending is theirs to approve. Use `type: "creator"` for a creator thread even if the person also holds a guest pass. One recipient per call; there is no bulk form. Creator messages are sent verbatim (no handlebars). Sending also dismisses any reply the AI agent has staged for that creator and re-runs the agent with your message in context, so it doesn't talk over you. Marking a conversation read is the one thing that stays in the dashboard.

### Everything else: queryData

The `creators` schema exposes `creatorVisitApplication` (one application/visit), `creator` (the person, one row shared across all their applications), `creatorBoardConfig` (a location's program settings, above), `creatorPayout` (one initiated bonus payout, joined to the visit on `visitEventId`) and `creatorPostLink` (one creator post tied to a visit, see *Views from the program's posts* below). Use it for anything the tools above don't answer: no-shows, per-location counts, repeat creators, follower counts, payout history. It also exposes three **nosql** objects: `creativeStrategy` (creator briefs), `creatorAvailability` (booking windows) and `creatorSubmission` (content submissions). `describeData` marks them `"type": "nosql"`. They take only `filter` commands, and only on columns with `isFilterable: true`; `join`, `pivot` and `aggregate` are rejected, and they have no links, so reach a related object with a second `queryData` call on its id. `order`, `fields`, `limit` and `cursor` work as usual. Instagram stats (follower count, private and verified flags, profile picture) live in the `social` schema as `instagramAccount`, reached from `creator` by the `instagramAccount` link.

`creator` only returns creators who applied to this organization, and `social.instagramAccount` only their accounts and the organization's own. To go from an application to its creator, follow the `influencer` link, then the creator's `instagramAccount` link. Pivoting gives one creator row per visit, so count people with `COUNT_DISTINCT` on `influencerId`. A `join` returns the linked columns prefixed `dest_`.

Pending applications with names and handles (the approval queue):

```json
{ "schemaName": "creators", "objectTypeName": "creatorVisitApplication",
  "commands": [
    { "type": "filter", "filter": { "type": "and", "filters": [
      { "$approvalStatus": { "string": "pending_approval", "match": "EQ" } },
      { "type": "or", "filters": [ { "$status": { "match": "NULL" } }, { "$status": { "string": "cancelled", "match": "NEQ" } } ] } ] } },
    { "type": "join", "name": "influencer", "fields": ["firstName", "lastName", "instagramHandle", "tiktokHandle", "youtubeHandle"] } ],
  "args": { "limit": 1000, "order": { "field": "createdAt", "direction": "DESC" } } }
```

Their Instagram stats: the same filter, then pivot to the creator and join the account. Match the rows to the applications on `influencerId = userId`.

```json
{ "schemaName": "creators", "objectTypeName": "creatorVisitApplication",
  "commands": [
    { "type": "filter", "filter": { "type": "and", "filters": [
      { "$approvalStatus": { "string": "pending_approval", "match": "EQ" } },
      { "type": "or", "filters": [ { "$status": { "match": "NULL" } }, { "$status": { "string": "cancelled", "match": "NEQ" } } ] } ] } },
    { "type": "pivot", "name": "influencer" },
    { "type": "join", "name": "instagramAccount", "fields": ["followerCount", "isPrivate", "isVerified", "profilePicUrl", "scrapedAt"] } ],
  "args": { "limit": 1000 } }
```

A creator with null `dest_followerCount` has no Instagram handle, or the scrape found no account. Drop the `approvalStatus` filter to see the stats of every applicant, approved or denied.

Their engagement, from their posts. `interface.socialPost` holds every post by a creator who applied, with its latest likes, comments and views. Aggregate it per `username`, using the `dest_username` values from the query above:

```json
{ "schemaName": "interface", "objectTypeName": "socialPost",
  "commands": [
    { "type": "filter", "filter": { "type": "and", "filters": [
      { "$platform": { "string": "instagram", "match": "EQ" } },
      { "$username": { "strings": ["<username>", "<username>"] } } ] } },
    { "type": "aggregate", "aggregate": {
      "aggregate": { "$likeCount": "AVG", "$commentsCount": "AVG", "$mediaId": "COUNT" },
      "groupBy": { "$username": "EXACT" } } } ],
  "args": { "limit": 1000 } }
```

Reel views over the last 30 days: the same filter plus reels posted since 30 days ago, summed.

```json
{ "schemaName": "interface", "objectTypeName": "socialPost",
  "commands": [
    { "type": "filter", "filter": { "type": "and", "filters": [
      { "$platform": { "string": "instagram", "match": "EQ" } },
      { "$username": { "strings": ["<username>", "<username>"] } },
      { "$mediaProductType": { "string": "REELS", "match": "EQ" } },
      { "$postedAt": { "datetime": "<ISO-8601, 30 days ago>", "match": "GTE" } } ] } },
    { "type": "aggregate", "aggregate": {
      "aggregate": { "$viewCount": "SUM", "$mediaId": "COUNT" },
      "groupBy": { "$username": "EXACT" } } } ],
  "args": { "limit": 1000 } }
```

How to read them:

- **Engagement rate** = (average `likeCount` + average `commentsCount`) ÷ `followerCount` × 100. It is the number the dashboard's approvals page shows, give or take: the page averages likes and comments together over posts with visible likes. Among creators Feast has read, the middle half sits between about 1% and 8%, with a median near 3%.
- **Hidden likes.** A null average `likeCount` means the creator hides likes, not that nobody likes their posts. Report average comments instead and say engagement can't be calculated. Never treat a null count as 0.
- **Views are reels only.** Instagram reports views for reels, not photos or carousels. A creator missing from the views result posted no reels in the window, or Instagram withheld their views; say their reach is unmeasured, not zero. Instagram's discovery API also misses reels that were never shared to the profile grid, so check the profile before saying a creator posts no reels.
- **No posts at all** (missing from the first result) means Feast could not read the account: it is personal or private, or the handle is wrong. The follower count from the stats query may still be there.
- `mediaId` in the results is the post count. The first query covers every post Feast has stored for the creator, which can reach back further than their latest few.

### Views from the program's posts

For "how many views did our creator posts get", start from `creators.creatorPostLink`, not from `socialPost` by username: a creator's username reaches every post they ever made, and this object holds only the posts tied to this organization's visits (every link a creator submitted, plus posts tied to a visit without a submission). It is the list the dashboard's creator Content card counts. Its views are on `interface.socialPost`, through a link per network: `instagramPost` for Instagram and `tiktokPost` for TikTok. **Filter `network` before pivoting**, or the other network's rows can match by accident. Run it once per network:

```json
{ "schemaName": "creators", "objectTypeName": "creatorPostLink",
  "commands": [
    { "type": "filter", "filter": { "$network": { "string": "instagram", "match": "EQ" } } },
    { "type": "pivot", "name": "instagramPost" },
    { "type": "aggregate", "aggregate": {
      "aggregate": { "$viewCount": "SUM", "$organicViewCount": "SUM", "$mediaId": "COUNT" } } } ],
  "args": { "limit": 10 } }
```

For TikTok, filter `"tiktok"` and pivot `tiktokPost`. Add `visitEventId`, `influencerId` or `linkedAt` to the first filter to narrow it to one visit, one creator or a time range; add `"groupBy": { "$username": "EXACT" }` for a per-creator split.

How to read it:

- **Two view numbers.** `viewCount` includes paid delivery when a post ran as an ad; `organicViewCount` is the organic-only count, set where the post looked boosted. Report organic reach as `organicViewCount` where set and `viewCount` otherwise, and never add the two together. When the sums differ a lot, say the gap is ad delivery.
- A pivot returns each post once, so a post linked by two submissions is not double counted. `mediaId` in the result is the number of posts with a stored row.
- **Missing posts.** A TikTok share link (`tiktok.com/t/...`) that Feast has not resolved yet reaches nothing until the nightly sync resolves it, and a private or deleted post never does. Compare against a plain count of `creatorPostLink` rows per network and say how many posts are not counted.
- **Freshness.** Counts are the latest read (`fetchedAt` on `socialPost`). Instagram counts refresh about weekly while the creator has had a visit in the last 60 days, then stop. Views over time are `interface.socialPostSnapshot` filtered on the posts' `mediaId`.
- Null views mean Instagram withheld them (photos, hidden counts), not zero.

> **Not exposed:** marking a creator conversation read, setting or changing a visit's brief directly (the booked window sets it; see the windows section), the dashboard's launch-program button itself (its bookkeeping rides the recruitment publish effect, see above), and publishing a creator's submitted content as a partnership ad.
