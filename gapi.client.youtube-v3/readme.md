# TypeScript typings for YouTube Data API v3 v3

The YouTube Data API v3 is an API that provides access to YouTube data, such as videos, playlists, and channels.
For detailed description please check [documentation](https://developers.google.com/youtube/).

## Installing

Install typings for YouTube Data API v3:

```
npm install @types/gapi.client.youtube-v3 --save-dev
```

## TypeScript 6.0+

TypeScript 6.0 changed `types` to default to `[]`. You must now explicitly list type packages in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": ["gapi", "gapi.auth2", "gapi.client", "gapi.client.youtube-v3"]
  }
}
```

## Usage

You need to initialize Google API client in your code:

```typescript
gapi.load('client', () => {
  // now we can use gapi.client
  // ...
});
```

Then load api client wrapper:

```typescript
gapi.client.load(
  'https://youtube.googleapis.com/$discovery/rest?version=v3',
  () => {
    // now we can use:
    // gapi.client.youtube
  },
);
```

```typescript
// Deprecated, use discovery document URL, see https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md#----gapiclientloadname----version----callback--
gapi.client.load('youtube', 'v3', () => {
  // now we can use:
  // gapi.client.youtube
});
```

Don't forget to authenticate your client before sending any request to resources:

```typescript
// declare client_id registered in Google Developers Console
var client_id = '',
  scope = [
    // Manage your YouTube account
    'https://www.googleapis.com/auth/youtube',

    // See a list of your current active channel members, their current level, and when they became a member
    'https://www.googleapis.com/auth/youtube.channel-memberships.creator',

    // See, edit, and permanently delete your YouTube videos, ratings, comments and captions
    'https://www.googleapis.com/auth/youtube.force-ssl',

    // View your YouTube account
    'https://www.googleapis.com/auth/youtube.readonly',

    // Manage your YouTube videos
    'https://www.googleapis.com/auth/youtube.upload',

    // View and manage your assets and associated content on YouTube
    'https://www.googleapis.com/auth/youtubepartner',

    // View private information of your YouTube channel relevant during the audit process with a YouTube partner
    'https://www.googleapis.com/auth/youtubepartner-channel-audit',
  ],
  immediate = true;
// ...

gapi.auth.authorize(
  {client_id: client_id, scope: scope, immediate: immediate},
  authResult => {
    if (authResult && !authResult.error) {
      /* handle successful authorization */
    } else {
      /* handle authorization error */
    }
  },
);
```

After that you can use YouTube Data API v3 resources: <!-- TODO: make this work for multiple namespaces -->

```typescript

/*
Inserts a new resource into this collection.
*/
await gapi.client.youtube.abuseReports.insert({ part: "part",  });

/*
Returns a list of channel activity events that match the request criteria. For example, you can retrieve events associated with a particular channel or with the authenticated user's channel. Requests that use the `channelId` filter don't require OAuth 2.0 authorization. Requests that use `mine=true` or `home=true` require authorization. For method-specific error responses, see [activities.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#activities_youtube.activities.list). For code examples, see [activities.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=activities.list).
*/
await gapi.client.youtube.activities.list({ part: "part",  });

/*
Deletes a specified caption track. If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [captions.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#captions_youtube.captions.delete). For code examples, see [captions.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=captions.delete).
*/
await gapi.client.youtube.captions.delete({ id: "id",  });

/*
Downloads a caption track. On success, the HTTP response body contains the raw binary caption file (`Content-Type: application/octet-stream`) rather than a JSON object. By default, the track is returned in its original format (`sbv` for `ASR` tracks) unless `tfmt` is specified, and in its original language unless `tlang` is specified. Calling this method requires permission to edit the video's captions. For method-specific error responses, see [captions.download errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#captions_youtube.captions.download). For code examples, see [captions.download code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=captions.download).
*/
await gapi.client.youtube.captions.download({ id: "id",  });

/*
Uploads a caption track. This method requires a media upload. Send the request to the upload URI; metadata-only requests to the metadata URI fail with `400 contentRequired`. Uploaded files must include timing information and conform to these constraints: * **Maximum file size:** 20 MiB (files over 20 MiB up to the 100 MiB upload endpoint limit fail with `503 backendError`; files over 100 MiB fail with `413 uploadTooLarge`) * **Accepted media MIME types:** `text/xml`, `application/octet-stream`, `*/*` In the `Caption` request body, specify values for `snippet.videoId`, `snippet.language`, and `snippet.name` (up to 150 UTF-8 bytes). You can optionally set `snippet.isDraft`. Setting any other `snippet` property fails with `400 invalidMetadata`. For method-specific error responses, see [captions.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#captions_youtube.captions.insert). For code examples, see [captions.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=captions.insert).
*/
await gapi.client.youtube.captions.insert({ part: "part",  });

/*
Returns a list of caption tracks that are associated with a specified video. The API response doesn't contain the actual captions; call `captions.download` to retrieve a caption track. Unauthenticated requests (using an API key) can list servable, non-draft tracks on public videos. Retrieving tracks for private or unlisted videos, or viewing draft or non-servable tracks, requires OAuth 2.0 authorization by a user with access to the video's captions (such as the video owner). Callers without that access receive `404 videoNotFound` for private or unlisted videos, and draft or non-servable tracks are omitted for public videos. For method-specific error responses, see [captions.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#captions_youtube.captions.list). For code examples, see [captions.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=captions.list).
*/
await gapi.client.youtube.captions.list({ part: "part", videoId: "videoId",  });

/*
Updates a caption track. You can change the track's draft status, upload a new caption file for the track, or both. When uploading a replacement caption file, the file must include timing information and conform to these constraints: * **Maximum file size:** 20 MiB (files over 20 MiB up to the 100 MiB upload endpoint limit fail with `503 backendError`; files over 100 MiB fail with `413 uploadTooLarge`) * **Accepted media MIME types:** `text/xml`, `application/octet-stream`, `*/*` In the `Caption` request body, specify `id` to identify the track. Only `snippet.isDraft` is writable; other `snippet` properties are ignored, and omitting `snippet.isDraft` preserves its existing value. Uploading a replacement file for an automatic speech recognition (`ASR`) track fails with `403 forbidden`. For method-specific error responses, see [captions.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#captions_youtube.captions.update). For code examples, see [captions.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=captions.update).
*/
await gapi.client.youtube.captions.update({ part: "part",  });

/*
Uploads a channel banner image to YouTube and sets it as the channel's banner. This method requires a media upload: send the image bytes as the media payload to the `/upload` URI rather than in a JSON request body (any JSON metadata payload is ignored). Uploaded images must meet the following requirements: * **Aspect ratio:** 16:9 * **Dimensions:** At least 2048x1152 pixels (recommended: 2560x1440 pixels) * **Maximum file size:** 6 MiB * **Accepted media MIME types:** `image/jpeg`, `image/png`, `application/octet-stream` (decoded image must be JPEG or PNG) For method-specific error responses, see [channelBanners.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#channelBanners_youtube.channelBanners.insert).
*/
await gapi.client.youtube.channelBanners.insert({  });

/*
Returns a collection of zero or more `channel` resources that match the request criteria. **Filters:** Every request must specify exactly one of the following filter parameters: `forHandle`, `forUsername`, `id`, `managedByMe`, or `mine`. Omitting a filter or combining multiple filters returns an HTTP 400 error. **Authorization:** Public channel data retrieved with the `id`, `forHandle`, or `forUsername` filter doesn't require authorization unless you request `part=auditDetails`. Requests that use `mine`, `managedByMe`, or `onBehalfOfContentOwner` require OAuth 2.0 authorization. Requesting `part=auditDetails` requires an OAuth 2.0 token with the `https://www.googleapis.com/auth/youtubepartner-channel-audit` scope. If the request specifies parts other than `id` and `auditDetails`, the token must also include either the `https://www.googleapis.com/auth/youtube.readonly` or `https://www.googleapis.com/auth/youtubepartner` scope. The channel owner grants access during the audit process, and that access is revoked either when an audit decision is made or two weeks after authorization. See the [channels.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#channels_youtube.channels.list) reference for error messages this method returns. For code examples, see [channels.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=channels.list).
*/
await gapi.client.youtube.channels.list({ part: "part",  });

/*
Modifies a channel's metadata, including `brandingSettings`, `localizations`, and `status`. Requires OAuth 2.0 authorization. **Request body properties:** Include `id` in the request body to identify the channel being updated, along with any writable properties for the parts listed in the `part` parameter: * `id` (required) * `brandingSettings.channel.country` * `brandingSettings.channel.defaultLanguage` * `brandingSettings.channel.description` * `brandingSettings.channel.keywords` * `brandingSettings.channel.trackingAnalyticsAccountId` * `brandingSettings.channel.unsubscribedTrailer` * `localizations.(key).title` * `localizations.(key).description` * `status.selfDeclaredMadeForKids` When `part` includes `brandingSettings`, the API overwrites all existing values for writable `brandingSettings.channel` properties. Omitting a writable property clears its existing value, except omitting `brandingSettings.channel.defaultLanguage` sets the default language to `"en"`. The API ignores values supplied for `brandingSettings.channel.title`. It ignores `brandingSettings.image` only when accompanied by `brandingSettings.channel` properties; a `part=brandingSettings` request with only `brandingSettings.image` returns an HTTP 400 error. Use [`channelBanners.insert`](https://developers.google.com/youtube/data/reference/rest/v3/channelBanners/insert) to update the channel banner directly. See the [channels.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#channels_youtube.channels.update) reference for error messages this method returns. For code examples, see [channels.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=channels.update).
*/
await gapi.client.youtube.channels.update({ part: "part",  });

/*
Deletes a channel section. For method-specific error responses, see [channelSections.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#channelSections_youtube.channelSections.delete). For code examples, see [channelSections.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=channelSections.delete).
*/
await gapi.client.youtube.channelSections.delete({ id: "id",  });

/*
Adds a channel section to the authenticated user's channel. A channel can create a maximum of 10 channel sections. In the request body, provide a `channelSection` resource. You must specify `snippet.type`. Depending on `snippet.type`, you must also specify `contentDetails.playlists` (for `singlePlaylist` or `multiplePlaylists`) or `contentDetails.channels` (for `multipleChannels`), and you should specify `snippet.title` (for `multiplePlaylists` or `multipleChannels`). You can set values for `snippet.type`, `snippet.title`, `snippet.position`, `contentDetails.playlists`, and `contentDetails.channels`. For method-specific error responses, see [channelSections.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#channelSections_youtube.channelSections.insert). For code examples, see [channelSections.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=channelSections.insert).
*/
await gapi.client.youtube.channelSections.insert({ part: "part",  });

/*
Returns a list of `channelSection` resources that match the API request criteria. Requests that use the `channelId` or `id` filter don't require OAuth 2.0 authorization for public channels. Requests that use `mine=true` or `onBehalfOfContentOwner` require authorization. For method-specific error responses, see [channelSections.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#channelSections_youtube.channelSections.list). For code examples, see [channelSections.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=channelSections.list).
*/
await gapi.client.youtube.channelSections.list({ part: "part",  });

/*
Updates a channel section. In the request body, provide a `channelSection` resource. You must specify `id` and `snippet.type`. Depending on `snippet.type`, you must also specify `contentDetails.playlists` (for `singlePlaylist` or `multiplePlaylists`) or `contentDetails.channels` (for `multipleChannels`), and you should specify `snippet.title` (for `multiplePlaylists` or `multipleChannels`). You can set values for `snippet.type`, `snippet.title`, `snippet.position`, `contentDetails.playlists`, and `contentDetails.channels`. Omitting `snippet.title` clears the section's existing title. Omitting `contentDetails.playlists` or `contentDetails.channels` doesn't preserve existing values, so you must still provide them when required by `snippet.type`. Omitting `snippet.position` preserves the section's existing position. For method-specific error responses, see [channelSections.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#channelSections_youtube.channelSections.update). For code examples, see [channelSections.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=channelSections.update).
*/
await gapi.client.youtube.channelSections.update({ part: "part",  });

/*
Deletes a comment. Only the comment's author can call this method to delete a comment. Channel owners and moderators can hide unwanted comments by calling `comments.setModerationStatus` with `moderationStatus` set to `rejected`. For error details, see [comments.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#comments_youtube.comments.delete). For code examples, see [comments.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=comments.delete).
*/
await gapi.client.youtube.comments.delete({ id: "id",  });

/*
Creates a reply to an existing comment. To add a top-level comment to a video or a post, use `commentThreads.insert`. Comments on posts are in a pilot phase with access limited to select launch partners (approved Google Cloud projects). Broader public API access is planned for General Availability in 2027. Provide a `comment` resource in the request body that sets `snippet.parentId` (required) to the ID of the parent comment and `snippet.textOriginal` (required) to the reply text. For error details, see [comments.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#comments_youtube.comments.insert). For code examples, see [comments.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=comments.insert).
*/
await gapi.client.youtube.comments.insert({ part: "part",  });

/*
Returns a list of comments that match the API request parameters. This method returns public comments without user authorization, plus the authenticated author's own held comments when authorized. It doesn't return `heldForReview` or `likelySpam` comments to channel owners or moderators; use [`commentThreads.list`](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) with `moderationStatus=heldForReview` instead. For error details, see [comments.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#comments_youtube.comments.list). For code examples, see [comments.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=comments.list).
*/
await gapi.client.youtube.comments.list({ part: "part",  });

/*
Expresses the caller's opinion that one or more comments should be flagged as spam.
*/
await gapi.client.youtube.comments.markAsSpam({ id: "id",  });

/*
Sets the moderation status of one or more comments. Channel owners and comment managers can set `moderationStatus` to `heldForReview`, `published`, or `rejected`, and can set `banAuthor` to `true`. Channel moderators can set `moderationStatus` only to `heldForReview` or `rejected`, and when setting `banAuthor` to `true`, can't ban channel owners, comment managers, or other moderators. For error details, see [comments.setModerationStatus errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#comments_youtube.comments.setModerationStatus). For code examples, see [comments.setModerationStatus code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=comments.setModerationStatus).
*/
await gapi.client.youtube.comments.setModerationStatus({ id: "id", moderationStatus: "moderationStatus",  });

/*
Modifies a comment. Comments on posts are in a pilot phase with access limited to select launch partners (approved Google Cloud projects). Broader public API access is planned for General Availability in 2027. Provide a `comment` resource in the request body with `id` (required), and set `snippet.textOriginal`, `snippet.viewerRating` (`like` or `dislike`), or both. Setting only `snippet.viewerRating` to `none` isn't supported. Editing the text of a GIF comment isn't allowed. For error details, see [comments.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#comments_youtube.comments.update). For code examples, see [comments.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=comments.update).
*/
await gapi.client.youtube.comments.update({ part: "part",  });

/*
Creates a new top-level comment. To add a reply to an existing comment, use the [`comments.insert`](https://developers.google.com/youtube/data/reference/rest/v3/comments/insert) method instead. To add a comment to a post, set the `snippet.postId` property. Comments on posts are in a pilot phase with access limited to select launch partners (approved Google Cloud projects). Broader public API access is planned for General Availability in 2027. In the request body, specify `snippet.topLevelComment.snippet.textOriginal` (1 to 10,000 characters after trimming whitespace) and either `snippet.videoId` (for a video comment) or `snippet.postId` (for a post comment, approved projects only). For method-specific error responses, see [commentThreads.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#commentThreads_youtube.commentThreads.insert). For code examples, see [commentThreads.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=commentThreads.insert).
*/
await gapi.client.youtube.commentThreads.insert({ part: "part",  });

/*
Returns a list of comment threads that match the API request parameters. Retrieving comment threads for a post is in a pilot phase with access limited to select launch partners (approved Google Cloud projects). Broader public API access is planned for General Availability in 2027. Requests for public comment threads (`moderationStatus=published` on public videos, posts, or channels) can use an API key without OAuth 2.0 authorization; the listed OAuth scope applies only to authorized requests. Requests that set `moderationStatus=heldForReview`, retrieve comments on members-only videos, or include unlisted video comments in `allThreadsRelatedToChannelId` require OAuth 2.0 authorization. For method-specific error responses, see [commentThreads.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#commentThreads_youtube.commentThreads.list). For code examples, see [commentThreads.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=commentThreads.list).
*/
await gapi.client.youtube.commentThreads.list({ part: "part",  });

/*
Returns a list of application languages that the YouTube website supports. This method doesn't require OAuth 2.0 authorization and doesn't define method-specific errors. For general API errors, see [Error messages](https://developers.google.com/youtube/data/reference/rest/v3/errors#general). For code examples, see [i18nLanguages.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=i18nLanguages.list).
*/
await gapi.client.youtube.i18nLanguages.list({ part: "part",  });

/*
Returns a list of content regions that the YouTube website supports. This method doesn't require OAuth 2.0 authorization and doesn't define method-specific errors. For general API errors, see [General errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#general). For code examples, see [i18nRegions.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=i18nRegions.list).
*/
await gapi.client.youtube.i18nRegions.list({ part: "part",  });

/*
Binds a YouTube broadcast to a stream or removes an existing binding between a broadcast and a stream. A broadcast can bind to only one stream at a time, while a stream can bind to multiple broadcasts. For method-specific error responses, see [liveBroadcasts.bind errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveBroadcasts_youtube.liveBroadcasts.bind). For code examples, see [liveBroadcasts.bind code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveBroadcasts.bind).
*/
await gapi.client.youtube.liveBroadcasts.bind({ id: "id", part: "part",  });

/*
Deletes a broadcast. If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [liveBroadcasts.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveBroadcasts_youtube.liveBroadcasts.delete). For code examples, see [liveBroadcasts.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveBroadcasts.delete).
*/
await gapi.client.youtube.liveBroadcasts.delete({ id: "id",  });

/*
Creates a broadcast. In the `LiveBroadcast` request body, specify values for the required properties `snippet.title`, `snippet.scheduledStartTime`, and `status.privacyStatus`. You can also set `snippet.description`, `snippet.categoryId`, `snippet.scheduledEndTime`, `status.selfDeclaredMadeForKids`, and writable `contentDetails` properties. Omitted optional properties are assigned default values (for example, `contentDetails.enableEmbed`, `contentDetails.enableDvr`, and `contentDetails.recordFromStart` default to `true`, while `contentDetails.enableAutoStart` and `contentDetails.enableAutoStop` default to `false`). For method-specific error responses, see [liveBroadcasts.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveBroadcasts_youtube.liveBroadcasts.insert). For code examples, see [liveBroadcasts.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveBroadcasts.insert).
*/
await gapi.client.youtube.liveBroadcasts.insert({ part: "part",  });

/*
Inserts an ad cuepoint into a broadcast, replacing the Content-Owner-only [`liveCuepoints.insert`](https://developers.google.com/youtube/partner/reference/rest/v1/liveCuepoints/insert) method without requiring Content Owner authorization. In the `Cuepoint` request body, `cueType` is required (`cueTypeAd`), and `durationSecs`, `insertionOffsetTimeMs`, and `walltimeMs` are optional (`insertionOffsetTimeMs` and `walltimeMs` are mutually exclusive). For method-specific error responses, see [liveBroadcasts.insertCuepoint errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveBroadcasts_youtube.liveBroadcasts.insertCuepoint).
*/
await gapi.client.youtube.liveBroadcasts.insertCuepoint({  });

/*
Returns a list of YouTube broadcasts that match the API request parameters. For method-specific error responses, see [liveBroadcasts.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveBroadcasts_youtube.liveBroadcasts.list). For code examples, see [liveBroadcasts.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveBroadcasts.list).
*/
await gapi.client.youtube.liveBroadcasts.list({ part: "part",  });

/*
Changes the status of a YouTube live broadcast and initiates any processes associated with the new status. Verify that the bound stream's [`status.streamStatus`](https://developers.google.com/youtube/data/reference/rest/v3/liveStreams#LiveStream.FIELDS.status) property is `active` before moving a broadcast to the `testing` or `live` state. For method-specific error responses, see [liveBroadcasts.transition errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveBroadcasts_youtube.liveBroadcasts.transition). For code examples, see [liveBroadcasts.transition code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveBroadcasts.transition).
*/
await gapi.client.youtube.liveBroadcasts.transition({ broadcastStatus: "broadcastStatus", id: "id", part: "part",  });

/*
Updates a broadcast. In the `LiveBroadcast` request body, specify `id` to identify the broadcast. Other property behavior depends on the `part` parameter: * `snippet`: Requires `snippet.scheduledStartTime`; omitted `title`, `description`, `categoryId`, and `scheduledEndTime` values preserve their existing values. * `status`: Omitting `status.privacyStatus` preserves its existing value. You can't modify `status.selfDeclaredMadeForKids` in an update. * `contentDetails`: Requires `monitorStream.enableMonitorStream` (and `monitorStream.broadcastStreamDelayMs` when `enableMonitorStream` is `true`). Omitting `enableClosedCaptions` and `closedCaptionsType` disables captions before testing; once `testing` or `live` starts, omitting them fails if captions are enabled on the broadcast and succeeds if captions are already disabled. `360` broadcasts must resend `projection: "360"` after testing starts. Omitted `enableEmbed`, `enableDvr`, `recordFromStart`, `enableAutoStart`, `enableAutoStop`, `latencyPreference`, and `availabilityConfig` values preserve their existing values. * `monetizationDetails`: Available for YouTube Partner Program (YPP) channels; requires `adsMonetizationStatus` (and `cuepointSchedule` with `enabled` when `adsMonetizationStatus` is `on`), except for pause-only updates specifying only `cuepointSchedule.pauseAdsUntil`. For method-specific error responses, see [liveBroadcasts.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveBroadcasts_youtube.liveBroadcasts.update). For code examples, see [liveBroadcasts.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveBroadcasts.update).
*/
await gapi.client.youtube.liveBroadcasts.update({ part: "part",  });

/*
Removes a permanent ban that prevents a specific user from contributing to a live chat, enabling the user to rejoin the chat. The API request must be authorized by the channel owner or a moderator of the live chat associated with the ban. Temporary bans can't be removed with this method. If the specified user isn't banned, the method succeeds with an HTTP `204 No Content` status code. For method-specific error responses, see [liveChatBans.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatBans_youtube.liveChatBans.delete). For code examples, see [liveChatBans.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatBans.delete).
*/
await gapi.client.youtube.liveChatBans.delete({ id: "id",  });

/*
Bans a specific user from participating in a live chat. The API request must be authorized by the channel owner or a moderator of the live chat associated with the ban. Standard moderators can't ban the channel owner, themselves, or any other moderator. Managing moderators can issue `temporary` (but not `permanent`) bans against standard moderators, and can't ban the channel owner, themselves, or another managing moderator. In the `liveChatBan` request body, specify values for `snippet.liveChatId`, `snippet.type` (`permanent` or `temporary`), and `snippet.bannedUserDetails.channelId`. You can optionally set `snippet.banDurationSeconds` for `temporary` bans (defaults to `300`, maximum `86400`). For method-specific error responses, see [liveChatBans.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatBans_youtube.liveChatBans.insert). For code examples, see [liveChatBans.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatBans.insert).
*/
await gapi.client.youtube.liveChatBans.insert({ part: "part",  });

/*
Deletes a chat message. The request must be authorized by the channel owner, a moderator of the live chat, or the author of the message. Poll messages can't be deleted with this method; use [liveChatMessages.transition](https://developers.google.com/youtube/data/reference/rest/v3/liveChatMessages/transition) to close an active poll. If successful, this method returns an HTTP `204` (`No Content`) response. For method-specific error responses, see [liveChatMessages.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatMessages_youtube.liveChatMessages.delete). For code examples, see [liveChatMessages.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatMessages.delete).
*/
await gapi.client.youtube.liveChatMessages.delete({ id: "id",  });

/*
Adds a text message or a poll to a live chat. Provide a `liveChatMessage` resource in the request body with these required properties: * `snippet.liveChatId`: The live chat ID for the target broadcast. * `snippet.type`: Either `textMessageEvent` or `pollEvent`. * For `textMessageEvent`, include `snippet.textMessageDetails.messageText`. * For `pollEvent` (requires channel owner or content manager authorization, with at most one active poll per chat), include `snippet.pollDetails.metadata` with: * `questionText`: Poll question text (up to 100 characters). * `options`: Between 2 and 4 items displayed in the order listed, each setting `optionText` (up to 35 characters). Do not set `tally` or `snippet.pollDetails.status`. For method-specific error responses, see [liveChatMessages.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatMessages_youtube.liveChatMessages.insert). For code examples, see [liveChatMessages.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatMessages.insert).
*/
await gapi.client.youtube.liveChatMessages.insert({ part: "part",  });

/*
Lists live chat messages for a specific chat. To reduce polling and avoid exceeding your quota, use [liveChatMessages.streamList](https://developers.google.com/youtube/data/reference/rest/v3/liveChatMessages/streamList) to receive new messages pushed from the server as they become available. On your first request, the API returns recent chat history ordered from oldest to newest. Use `nextPageToken` from the response as the `pageToken` parameter in your next request to retrieve subsequent messages after waiting at least `pollingIntervalMillis` milliseconds. Public live chats can be read with an API key or OAuth 2.0 authorization. Private, members-only, or paygated live chats, and viewing active poll tallies as the channel owner or a voter, require OAuth 2.0 authorization. For method-specific error responses, see [liveChatMessages.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatMessages_youtube.liveChatMessages.list). For code examples, see [liveChatMessages.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatMessages.list).
*/
await gapi.client.youtube.liveChatMessages.list({ liveChatId: "liveChatId", part: "part",  });

/*
Transitions the status of a live chat poll message to close an active poll. Setting `status` to `closed` ends an active poll and returns the final results when `part` includes `snippet`. Before calling this method, confirm that `snippet.pollDetails.status` is `active`. The request must be authorized by the channel owner or content manager. For method-specific error responses, see [liveChatMessages.transition errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatMessages_youtube.liveChatMessages.transition).
*/
await gapi.client.youtube.liveChatMessages.transition({  });

/*
Removes a moderator from a live chat. Removal applies to all live chats on the channel that owns the live chat. Requests must be authorized by the owner of the live chat's channel or a user with channel-level comment management permissions (such as a YouTube Studio Manager or Editor). This method removes either a standard or managing moderator, and succeeds with HTTP 204 if the target user is already not a moderator. For method-specific error responses, see [liveChatModerators.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatModerators_youtube.liveChatModerators.delete). For code examples, see [liveChatModerators.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatModerators.delete).
*/
await gapi.client.youtube.liveChatModerators.delete({ id: "id",  });

/*
Adds a standard moderator to a live chat. The moderator role applies to all live chats on the channel that owns the live chat. Requests must be authorized by the owner of the live chat's channel or a user with channel-level comment management permissions (such as a YouTube Studio Manager or Editor). In the request body, provide a `liveChatModerator` resource with values for the following required properties: * `snippet.liveChatId` * `snippet.moderatorDetails.channelId` Adding a user who is already a standard or managing moderator succeeds without changing their role and returns the moderator resource. For method-specific error responses, see [liveChatModerators.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatModerators_youtube.liveChatModerators.insert). For code examples, see [liveChatModerators.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatModerators.insert).
*/
await gapi.client.youtube.liveChatModerators.insert({ part: "part",  });

/*
Lists standard moderators for a live chat. Requests must be authorized by the owner of the live chat's channel or a user with channel-level comment management permissions (such as a YouTube Studio Manager or Editor). Managing moderators and inactive channels are omitted from results. For method-specific error responses, see [liveChatModerators.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveChatModerators_youtube.liveChatModerators.list). For code examples, see [liveChatModerators.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveChatModerators.list).
*/
await gapi.client.youtube.liveChatModerators.list({ liveChatId: "liveChatId", part: "part",  });

/*
Deletes a video stream. A stream can't be deleted if it is bound to an active, pre-live, or persistent broadcast. For method-specific error responses, see [liveStreams.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveStreams_youtube.liveStreams.delete). For code examples, see [liveStreams.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveStreams.delete).
*/
await gapi.client.youtube.liveStreams.delete({ id: "id",  });

/*
Creates a video stream. The stream enables you to send your video to YouTube, which can then broadcast the video to your audience. Specify the following properties in the `LiveStream` request body: * **Required:** `snippet.title`, `cdn.frameRate`, `cdn.ingestionType`, and `cdn.resolution`. * **Optional writable properties:** `snippet.description` and `contentDetails.isReusable` (defaults to `true`). Every populated part in the request body must be included in the `part` query parameter. For method-specific error responses, see [liveStreams.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveStreams_youtube.liveStreams.insert). For code examples, see [liveStreams.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveStreams.insert).
*/
await gapi.client.youtube.liveStreams.insert({ part: "part",  });

/*
Returns a list of video streams that match the API request parameters. For method-specific error responses, see [liveStreams.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveStreams_youtube.liveStreams.list). For code examples, see [liveStreams.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveStreams.list).
*/
await gapi.client.youtube.liveStreams.list({ part: "part",  });

/*
Updates a video stream. If the properties that you want to change can't be updated, create a new stream with the desired settings. Specify the following properties in the `LiveStream` request body: * **Required:** `id` and `snippet.title` (`snippet` must be included in the `part` query parameter). * **Writable properties:** `snippet.title` and `snippet.description`. Omitting `snippet.description` clears its existing value. Both `cdn` and `contentDetails` are optional in the request body. If you include either object (with its corresponding part in `part`), its properties must match the existing stream because `cdn.frameRate`, `cdn.ingestionType`, `cdn.resolution`, and `contentDetails.isReusable` can't be changed after creation. If you include `contentDetails` for a non-reusable stream, explicitly set `contentDetails.isReusable` to `false` because it defaults to `true`. For method-specific error responses, see [liveStreams.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#liveStreams_youtube.liveStreams.update). For code examples, see [liveStreams.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=liveStreams.update).
*/
await gapi.client.youtube.liveStreams.update({ part: "part",  });

/*
Retrieves a list of members that match the request criteria for a channel. The request must be authorized for a channel-memberships-enabled YouTube channel by the channel owner or by a user who selected that channel during OAuth consent and can view its revenue reports or manage its settings. Access is restricted to allowlisted projects; reach out to your YouTube Partner Manager to request access. For method-specific error responses, see [members.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#members_youtube.members.list).
*/
await gapi.client.youtube.members.list({ part: "part",  });

/*
Returns the approved pricing levels offered by the channel that authorized the API request. This method applies only to the authorized, channel-memberships-enabled YouTube channel (or a channel delegated during OAuth consent where the caller holds monetization read permission). Approved levels are returned in implicit display order (from lowest to highest price) with the following outcomes: * If channel memberships are enabled or paused and the channel has approved pricing levels, the API returns the list of levels. * If channel memberships are enabled or paused with no approved pricing levels, the API returns an empty list. * If channel memberships aren't enabled (or the authenticated account has no channel), the API returns a `400 channelMembershipsNotEnabled` error. For method-specific error responses, see [membershipsLevels.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#membershipsLevels_youtube.membershipsLevels.list).
*/
await gapi.client.youtube.membershipsLevels.list({ part: "part",  });

/*
Deletes a playlist thumbnail image. Deleting images from podcast playlists isn't supported (`403 forbidden`); undesignate the playlist as a podcast before deleting its image. For method-specific error responses, see [playlistImages.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistImages_youtube.playlistImages.delete).
*/
await gapi.client.youtube.playlistImages.delete({  });

/*
Uploads a custom thumbnail image and adds it to a playlist. This method requires a media upload to the upload URI (`/upload/youtube/v3/playlistImages`); metadata-only requests fail. Uploaded images must conform to these constraints: * **Maximum file size:** 50 MiB * **Accepted aspect ratio:** 1:1 (square), within 5% tolerance * **Accepted media MIME types:** `image/jpeg`, `image/png`, `application/octet-stream` (decoded image must be JPEG or PNG) In the `PlaylistImage` request body, specify `snippet.playlistId` and `snippet.type` (must be `hero`). Do not specify `id`, `snippet.width`, or `snippet.height`, which fail with `400 invalidFieldSpecified`. If an image of that type already exists on the playlist, the request fails with `409 imageTypeAlreadyExists`; call `playlistImages.update` instead. The playlist's channel must be eligible for custom thumbnails, or the request fails with `403 forbidden`. For method-specific error responses, see [playlistImages.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistImages_youtube.playlistImages.insert).
*/
await gapi.client.youtube.playlistImages.insert({  });

/*
Returns a collection of playlist images that match the API request parameters. Only standard playlists (`PL` prefix) are supported; other playlist types fail with `400 playlistTypeUnsupported`. Unauthenticated requests (using an API key) can list images for public playlists. Retrieving images for private playlists requires OAuth 2.0 authorization; unauthorized requests for private playlists return `404 notFound`. For method-specific error responses, see [playlistImages.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistImages_youtube.playlistImages.list).
*/
await gapi.client.youtube.playlistImages.list({  });

/*
Updates the thumbnail image for an existing playlist. This method requires a media upload to the upload URI (`/upload/youtube/v3/playlistImages`); metadata-only requests fail. Uploaded images must conform to these constraints: * **Maximum file size:** 50 MiB * **Accepted aspect ratio:** 1:1 (square), within 5% tolerance * **Accepted media MIME types:** `image/jpeg`, `image/png`, `application/octet-stream` (decoded image must be JPEG or PNG) In the `PlaylistImage` request body, specify `id` (the playlist image ID returned by `playlistImages.list` or `playlistImages.insert`). Do not specify `snippet` (fails with `400 snippetNotAllowed`) and do not pass a `part` query parameter (fails with `400 unexpectedPart`). The image must already exist on the playlist, or the request fails with `404 playlistImageNotFound`; call `playlistImages.insert` to add a new image. The playlist's channel must be eligible for custom thumbnails, or the request fails with `403 forbidden`. For method-specific error responses, see [playlistImages.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistImages_youtube.playlistImages.update).
*/
await gapi.client.youtube.playlistImages.update({  });

/*
Deletes a playlist item. If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [playlistItems.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistItems_youtube.playlistItems.delete). For code examples, see [playlistItems.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlistItems.delete).
*/
await gapi.client.youtube.playlistItems.delete({ id: "id",  });

/*
Adds a resource to a playlist. In the `PlaylistItem` request body, specify values for `snippet.playlistId` and `snippet.resourceId` (with `kind` set to `youtube#video` and `videoId` set to the video ID). You can optionally set `snippet.position` if the playlist uses manual sorting. All other request body fields (including `contentDetails.note`, `contentDetails.startAt`, and `contentDetails.endAt`) are ignored; call `playlistItems.update` after inserting to set `contentDetails.note`. For method-specific error responses, see [playlistItems.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistItems_youtube.playlistItems.insert). For code examples, see [playlistItems.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlistItems.insert).
*/
await gapi.client.youtube.playlistItems.insert({ part: "part",  });

/*
Returns a collection of playlist items that match the API request parameters. You can retrieve all of the playlist items in a specified playlist or retrieve one or more playlist items by their unique IDs. Retrieving items in a public or unlisted playlist doesn't require OAuth 2.0 authorization. Retrieving items in a private playlist or using `onBehalfOfContentOwner` requires authorization. For method-specific error responses, see [playlistItems.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistItems_youtube.playlistItems.list). For code examples, see [playlistItems.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlistItems.list).
*/
await gapi.client.youtube.playlistItems.list({ part: "part",  });

/*
Modifies a playlist item. For example, you can update the item's position in the playlist or its `contentDetails.note`. In the `PlaylistItem` request body, specify values for `id`, `snippet.playlistId`, and `snippet.resourceId` (with `kind` set to `youtube#video` and `videoId` set to the video ID). You can set `snippet.position` (for manually sorted playlists) and `contentDetails.note` (up to 280 characters, when `contentDetails` is included in `part`). If the playlist uses manual sorting and the request omits `snippet.position`, the item moves to position `0`. If `part` includes `contentDetails` and the request omits `contentDetails.note`, any existing note is cleared. All other request body fields (including deprecated `contentDetails.startAt` and `contentDetails.endAt`) are ignored. For method-specific error responses, see [playlistItems.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlistItems_youtube.playlistItems.update). For code examples, see [playlistItems.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlistItems.update).
*/
await gapi.client.youtube.playlistItems.update({ part: "part",  });

/*
Deletes a playlist. If successful, this method returns an HTTP `204 No Content` response with an empty body. Only standard user playlists (`PL` prefix) can be deleted; other playlist types fail with `400 playlistOperationUnsupported`. For method-specific error responses, see [playlists.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlists_youtube.playlists.delete). For code examples, see [playlists.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlists.delete).
*/
await gapi.client.youtube.playlists.delete({ id: "id",  });

/*
Creates a playlist. In the `Playlist` request body, specify `snippet.title` (required). You can also set `snippet.description`, `snippet.defaultLanguage`, `status.privacyStatus` (defaults to `private` when omitted), and `localizations` (requires `snippet.defaultLanguage` and `localizations` in `part`). Every resource part included in the request body must also be listed in the `part` parameter. You can't set `status.podcastStatus` when creating a playlist; use [`playlists.update`](https://developers.google.com/youtube/data/reference/rest/v3/playlists/update) after uploading a square playlist image. For method-specific error responses, see [playlists.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlists_youtube.playlists.insert). For code examples, see [playlists.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlists.insert).
*/
await gapi.client.youtube.playlists.insert({ part: "part",  });

/*
Returns a collection of playlists that match the API request parameters. For example, you can retrieve all playlists that the authenticated user owns, or retrieve one or more playlists by their unique IDs. Unauthenticated requests (using an API key) can retrieve public playlists using `channelId`, or public and unlisted playlists using `id`. Retrieving private playlists, listing unlisted playlists using `channelId`, using `mine=true`, or specifying `onBehalfOfContentOwner` requires OAuth 2.0 authorization. For method-specific error responses, see [playlists.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlists_youtube.playlists.list). For code examples, see [playlists.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlists.list).
*/
await gapi.client.youtube.playlists.list({ part: "part",  });

/*
Modifies a playlist. For example, you can change a playlist's title, description, or privacy status. In the `Playlist` request body, specify `id` and `snippet.title` (required). You can also set `snippet.description`, `snippet.defaultLanguage`, `status.privacyStatus`, `status.podcastStatus` (enabling requires a square playlist image), and `localizations` (requires `snippet.defaultLanguage` and `localizations` in `part`). Every resource part included in the request body must also be listed in the `part` parameter. Omitting `snippet.description`, `snippet.defaultLanguage`, or `localizations` clears their existing values (including when `localizations` is omitted from `part`). Omitting `status.privacyStatus` or `status.podcastStatus` preserves their existing values. Only standard user playlists (`PL` prefix) and legacy favorites playlists (`FL` prefix) can be updated; other playlist types fail with `400 playlistOperationUnsupported`. For method-specific error responses, see [playlists.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#playlists_youtube.playlists.update). For code examples, see [playlists.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=playlists.update).
*/
await gapi.client.youtube.playlists.update({ part: "part",  });

/*
Retrieves a list of search resources
*/
await gapi.client.youtube.search.list({ part: "part",  });

/*
Deletes a subscription. If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [subscriptions.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#subscriptions_youtube.subscriptions.delete). For code examples, see [subscriptions.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=subscriptions.delete).
*/
await gapi.client.youtube.subscriptions.delete({ id: "id",  });

/*
Adds a subscription for the authenticated user's channel. In the `Subscription` request body, `snippet.resourceId.channelId` is required to identify the channel to subscribe to (omitting it or passing an invalid channel ID returns `404 publisherNotFound`), and `part` must include `snippet`. If specified, `snippet.channelId` must match the authenticated user's channel ID. The authenticated user must have a verified email address. YouTube doesn't persist `contentDetails.activityType`; new subscriptions always include all public activity. For method-specific error responses, see [subscriptions.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#subscriptions_youtube.subscriptions.insert). For code examples, see [subscriptions.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=subscriptions.insert).
*/
await gapi.client.youtube.subscriptions.insert({ part: "part",  });

/*
Returns subscription resources that match the API request criteria. Requests that use `channelId` to retrieve public subscriptions don't require OAuth 2.0 authorization. Requests that use `id`, `mine`, `mySubscribers`, or `myRecentSubscribers` require OAuth 2.0 authorization. For method-specific error responses, see [subscriptions.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#subscriptions_youtube.subscriptions.list). For code examples, see [subscriptions.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=subscriptions.list).
*/
await gapi.client.youtube.subscriptions.list({ part: "part",  });

/*
Lists Super Chat and Super Sticker events for a channel's live streams. Initial requests without a `pageToken` return up to `maxResults` (default `5`, maximum `50`) recent events from the previous 30 days, ordered from newest to oldest, and set `nextPageToken` to poll for newer events. Continuation requests with a `pageToken` select the oldest unreturned events newer than the token timestamp from the 50 most recent events so pages advance chronologically, while items within each page are ordered from newest to oldest. If more than 50 events newer than the token exist, older unreturned events are skipped. Removed events and events from blocked users are omitted. For method-specific error responses, see [superChatEvents.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#superChatEvents_youtube.superChatEvents.list). For code examples, see [superChatEvents.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=superChatEvents.list).
*/
await gapi.client.youtube.superChatEvents.list({ part: "part",  });

/*
POST method.
*/
await gapi.client.youtube.tests.insert({ part: "part",  });

/*
Deletes a resource.
*/
await gapi.client.youtube.thirdPartyLinks.delete({ linkingToken: "linkingToken", type: "type",  });

/*
Inserts a new resource into this collection.
*/
await gapi.client.youtube.thirdPartyLinks.insert({ part: "part",  });

/*
Retrieves a list of resources, possibly filtered.
*/
await gapi.client.youtube.thirdPartyLinks.list({ part: "part",  });

/*
Updates an existing resource.
*/
await gapi.client.youtube.thirdPartyLinks.update({ part: "part",  });

/*
Uploads a custom video thumbnail to YouTube and sets it for a video, including YouTube Shorts. When uploading a custom thumbnail for a YouTube Short, call this method only after the video finishes processing (when [`processingDetails.processingStatus`](https://developers.google.com/youtube/data/reference/rest/v3/videos#Video.FIELDS.processing_details) is `succeeded`). If called before video processing is complete, the custom thumbnail might not be applied to the Short. This method requires a media upload: send the raw binary image data as the media payload to the `/upload` URI. No JSON metadata body (`ThumbnailDetails`) is accepted; the empty **Request body** section applies only to JSON metadata, not the binary media upload. Uploaded files must meet the following requirements: * **Maximum file size:** 50 MiB (2 MiB for `Movies` category videos; minimum 4 bytes). Uploads larger than 50 MiB return HTTP 413 `uploadTooLarge`; uploads smaller than 4 bytes or larger than 2 MiB for `Movies` videos return HTTP 400 `invalidImage`. * **Accepted media MIME types:** `image/jpeg`, `image/png`, `application/octet-stream` For method-specific error responses, see [thumbnails.set errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#thumbnails_youtube.thumbnails.set). For code examples, see [thumbnails.set code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=thumbnails.set).
*/
await gapi.client.youtube.thumbnails.set({ videoId: "videoId",  });

/*
Retrieves a list of reasons that can be used to report abusive videos. For error responses, see [videoAbuseReportReasons.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videoAbuseReportReasons_youtube.videoAbuseReportReasons.list). For code examples, see [videoAbuseReportReasons.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videoAbuseReportReasons.list).
*/
await gapi.client.youtube.videoAbuseReportReasons.list({ part: "part",  });

/*
Returns a list of categories that can be associated with YouTube videos. Requests don't require OAuth 2.0 authorization; an API key is sufficient. For error responses, see [videoCategories.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videoCategories_youtube.videoCategories.list). For code examples, see [videoCategories.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videoCategories.list).
*/
await gapi.client.youtube.videoCategories.list({ part: "part",  });

/*
Retrieves a batch of video statistics for the specified video IDs. This method isn't atomic; invalid, missing, or inaccessible video IDs are omitted from `items` rather than failing the batch. **Authorization:** Public video queries work with an API key. OAuth 2.0 authorization is required for non-public videos and `onBehalfOfContentOwner`. **Quota impact:** A call to this method uses the dedicated Video Batch Get Stats quota bucket (`1` unit per call, with default limits of `10,000` calls per day and `600` calls per minute per project). For error responses, see [YouTube Data API errors](https://developers.google.com/youtube/data/reference/rest/v3/errors).
*/
await gapi.client.youtube.videos.batchGetStats({  });

/*
Deletes a YouTube video. If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [videos.delete errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videos_youtube.videos.delete). For code examples, see [videos.delete code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videos.delete).
*/
await gapi.client.youtube.videos.delete({ id: "id",  });

/*
Retrieves the ratings that the authorized user gave to a list of specified videos. For general error responses, see [General errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#general). For code examples, see [videos.getRating code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videos.getRating).
*/
await gapi.client.youtube.videos.getRating({ id: "id",  });

/*
Uploads a video to YouTube and optionally sets the video's metadata. This method requires a media upload using the Upload URI; metadata-only requests fail with `400 badRequest`. Uploaded files must conform to these constraints: * **Maximum file size:** `256 GiB` (about 275 GB) * **Accepted media MIME types:** `video/*`, `application/octet-stream` Every part included in the `Video` request body must also appear in the `part` query parameter. No request body properties are required: omitted `snippet.title` defaults to the `Slug` HTTP header or `"unknown"`, omitted `snippet.categoryId` uses the default category, and omitted `status.privacyStatus` defaults to `public`. Writable parts are `brandPartner`, `localizations`, `paidProductPlacementDetails`, `recordingDetails`, `snippet`, and `status`. Within those parts, fields marked `Output only.` on the [`Video`](https://developers.google.com/youtube/data/reference/rest/v3/videos#Video) resource can't be set. **Quota impact:** A call to this method uses the dedicated Video Uploads [quota bucket](https://developers.google.com/youtube/data/determine_quota_cost) (`1` unit per call, with default limits of `100` uploads per day and `100` per minute per project). For method-specific error responses, see [videos.insert errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videos_youtube.videos.insert). For code examples, see [videos.insert code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videos.insert).
*/
await gapi.client.youtube.videos.insert({ part: "part",  });

/*
Returns a list of videos that match the API request parameters. **Authorization:** Public video queries using `id` or `chart` work with an API key. OAuth 2.0 authorization is required for `myRating`, private videos, the `brandPartner` part, owner-only parts (`fileDetails`, `processingDetails`, and `suggestions`), and `onBehalfOfContentOwner`. For method-specific error responses, see [videos.list errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videos_youtube.videos.list). For code examples, see [videos.list code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videos.list).
*/
await gapi.client.youtube.videos.list({ part: "part",  });

/*
Adds a like or dislike rating to a video or removes a rating from a video. Rating a video through the API doesn't affect the video's public like or dislike count; it records the authenticated user's personal rating and updates the user's Likes playlist. If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [videos.rate errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videos_youtube.videos.rate). For code examples, see [videos.rate code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videos.rate).
*/
await gapi.client.youtube.videos.rate({ id: "id", rating: "rating",  });

/*
Reports a video for containing abusive content. If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [videos.reportAbuse errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videos_youtube.videos.reportAbuse).
*/
await gapi.client.youtube.videos.reportAbuse({  });

/*
Updates a video's metadata. In the `Video` request body, `id` is required, and every part included in the body must also appear in the `part` query parameter. When `part` includes `snippet` and `snippet` is updated, both `snippet.title` and `snippet.categoryId` are required. Updating `snippet.title` is blocked while a Title Test & Compare experiment is active. Writable parts are `brandPartner`, `localizations`, `paidProductPlacementDetails`, `recordingDetails`, `snippet`, and `status`. Within those parts, fields marked `Output only.` on the [`Video`](https://developers.google.com/youtube/data/reference/rest/v3/videos#Video) resource can't be set. When updating a part, omitted properties such as `snippet.description` and `snippet.tags` are cleared, `snippet.defaultAudioLanguage` resets to `"en-US"`, `status.embeddable` and `status.publicStatsViewable` reset to `false`, `status.license` resets to `youtube`, and including `brandPartner` in `part` with an empty or omitted `brandPartner` object removes an existing brand partner link. Omitting `status.privacyStatus`, `status.selfDeclaredMadeForKids`, `status.containsSyntheticMedia`, `snippet.defaultLanguage`, or `recordingDetails.recordingDate` preserves the existing value, except that updating `status` on forced-private or members-only videos requires sending the current `status.privacyStatus` value to avoid a `403 forbiddenPrivacySetting` error. For method-specific error responses, see [videos.update errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videos_youtube.videos.update). For code examples, see [videos.update code snippets](https://developers.google.com/youtube/data/code_samples/code_snippets?method=videos.update).
*/
await gapi.client.youtube.videos.update({ part: "part",  });

/*
Returns the trainability status of a video. Calling this method doesn't require authentication, an API key, or YouTube Data API quota units. Authenticated requests are also accepted. If the requested video isn't found or isn't accessible, the API returns HTTP 200 with `permitted` set to `["None"]`. For method-specific error responses, see [videoTrainability.get errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#videoTrainability_youtube.videoTrainability.get).
*/
await gapi.client.youtube.videoTrainability.get({  });

/*
Uploads a watermark image to YouTube and sets it for a channel. Every request must include both an uploaded image and an `InvideoBranding` JSON request body (`timing` is required), sent to the upload URI (`/upload/youtube/v3/watermarks/set`). Requests sent to the metadata-only URI without image media fail. Uploaded images must meet the following requirements: * **Aspect ratio:** Square (1:1) * **Dimensions:** 150x150 pixels to 1920x1920 pixels * **Maximum file size:** 1 MiB (uploads between 1 MiB and 10 MiB are rejected with HTTP 400 `badRequest`; uploads over 10 MiB fail with HTTP 413 `uploadTooLarge`) * **Accepted media MIME types:** `image/jpeg`, `image/png`, `application/octet-stream` If successful, this method returns an HTTP `204 No Content` response with an empty body. For method-specific error responses, see [watermarks.set errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#watermarks_youtube.watermarks.set).
*/
await gapi.client.youtube.watermarks.set({ channelId: "channelId",  });

/*
Deletes a channel's API-configured watermark image. This method only removes a watermark configured through the YouTube Data API; it does not remove a watermark set in YouTube Studio. If successful, this method returns an HTTP `204 No Content` response with an empty body. Calling this method for a channel without an API-configured watermark returns HTTP 404 `notFound`. For method-specific error responses, see [watermarks.unset errors](https://developers.google.com/youtube/data/reference/rest/v3/errors#watermarks_youtube.watermarks.unset).
*/
await gapi.client.youtube.watermarks.unset({ channelId: "channelId",  });
```

For provenance information see [Provenance section on NPM](https://www.npmjs.com/package/@maxim_mazurok/gapi.client.youtube-v3#Provenance:~:text=none-,Provenance,-Built%20and%20signed)
