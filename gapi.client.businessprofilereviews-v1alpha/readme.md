# TypeScript typings for Business Profile Reviews API v1alpha

The Business Profile Reviews API provides access to the reviews of business locations on Google, their review summaries, and the owners' replies to reviews. Projects that have a quota of 0 after enabling the API need to request Business Profile API access at https://developers.google.com/my-business/content/prereqs#request-access.
For detailed description please check [documentation](https://developers.google.com/my-business/).

## Installing

Install typings for Business Profile Reviews API:

```
npm install @types/gapi.client.businessprofilereviews-v1alpha --save-dev
```

## TypeScript 6.0+

TypeScript 6.0 changed `types` to default to `[]`. You must now explicitly list type packages in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": [
      "gapi",
      "gapi.auth2",
      "gapi.client",
      "gapi.client.businessprofilereviews-v1alpha"
    ]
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
  'https://businessprofilereviews.googleapis.com/$discovery/rest?version=v1alpha',
  () => {
    // now we can use:
    // gapi.client.businessprofilereviews
  },
);
```

```typescript
// Deprecated, use discovery document URL, see https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md#----gapiclientloadname----version----callback--
gapi.client.load('businessprofilereviews', 'v1alpha', () => {
  // now we can use:
  // gapi.client.businessprofilereviews
});
```

After that you can use Business Profile Reviews API resources: <!-- TODO: make this work for multiple namespaces -->

```typescript
/*
Returns the review summary for the specified location. For a location that is not verified, the summary has an average rating and a review count of 0.
*/
await gapi.client.businessprofilereviews.locations.getReviewSummary({
  name: 'name',
});

/*
Returns paginated list of reviews for multiple locations across an account.
*/
await gapi.client.businessprofilereviews.locations.searchReviews({});
```

For provenance information see [Provenance section on NPM](https://www.npmjs.com/package/@maxim_mazurok/gapi.client.businessprofilereviews-v1alpha#Provenance:~:text=none-,Provenance,-Built%20and%20signed)
