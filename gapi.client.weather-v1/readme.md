# TypeScript typings for Weather API v1

weather.googleapis.com API.
For detailed description please check [documentation](https://developers.google.com/maps/documentation/weather).

## Installing

Install typings for Weather API:

```
npm install @types/gapi.client.weather-v1 --save-dev
```

## TypeScript 6.0+

TypeScript 6.0 changed `types` to default to `[]`. You must now explicitly list type packages in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": ["gapi", "gapi.auth2", "gapi.client", "gapi.client.weather-v1"]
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
  'https://weather.googleapis.com/$discovery/rest?version=v1',
  () => {
    // now we can use:
    // gapi.client.weather
  },
);
```

```typescript
// Deprecated, use discovery document URL, see https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md#----gapiclientloadname----version----callback--
gapi.client.load('weather', 'v1', () => {
  // now we can use:
  // gapi.client.weather
});
```

Don't forget to authenticate your client before sending any request to resources:

```typescript
// declare client_id registered in Google Developers Console
var client_id = '',
  scope = [
    // See, edit, configure, and delete your Google Cloud data and see the email address for your Google Account.
    'https://www.googleapis.com/auth/cloud-platform',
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

After that you can use Weather API resources: <!-- TODO: make this work for multiple namespaces -->

```typescript
/*
Returns the current weather conditions at a given location.
*/
await gapi.client.weather.currentConditions.lookup({});

/*
Returns public weather alerts for a given location.
*/
await gapi.client.weather.publicAlerts.lookup({});
```

For provenance information see [Provenance section on NPM](https://www.npmjs.com/package/@maxim_mazurok/gapi.client.weather-v1#Provenance:~:text=none-,Provenance,-Built%20and%20signed)
