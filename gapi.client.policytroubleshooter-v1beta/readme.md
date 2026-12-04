# TypeScript typings for Policy Troubleshooter API v1beta

For detailed description please check [documentation](https://cloud.google.com/iam/).

## Installing

Install typings for Policy Troubleshooter API:

```
npm install @types/gapi.client.policytroubleshooter-v1beta --save-dev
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
      "gapi.client.policytroubleshooter-v1beta"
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
  'https://policytroubleshooter.googleapis.com/$discovery/rest?version=v1beta',
  () => {
    // now we can use:
    // gapi.client.policytroubleshooter
  },
);
```

```typescript
// Deprecated, use discovery document URL, see https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md#----gapiclientloadname----version----callback--
gapi.client.load('policytroubleshooter', 'v1beta', () => {
  // now we can use:
  // gapi.client.policytroubleshooter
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

After that you can use Policy Troubleshooter API resources: <!-- TODO: make this work for multiple namespaces -->

```typescript
/*
Checks whether a member has a specific permission for a specific resource, and explains why the member does or does not have that permission. # IAM Permissions To troubleshoot allow policies for a resource, the caller requires the following [IAM](https://cloud.google.com/iam/docs/) permission on the target resource specified in `access_tuple.full_resource_name` and on its ancestor resources (project, folder, and organization), which is included in the Security Reviewer role (`roles/iam.securityReviewer`): - `..getIamPolicy` (for example, `resourcemanager.projects.getIamPolicy` or `resourcemanager.organizations.getIamPolicy`) If the role binding contains certain elements (such as custom roles, conditions, or Google Groups), additional read permissions may be required. For more information, see [Required permissions for Policy Troubleshooter](https://cloud.google.com/policy-intelligence/docs/troubleshoot-access#required-permissions).
*/
await gapi.client.policytroubleshooter.iam.troubleshoot({});
```

For provenance information see [Provenance section on NPM](https://www.npmjs.com/package/@maxim_mazurok/gapi.client.policytroubleshooter-v1beta#Provenance:~:text=none-,Provenance,-Built%20and%20signed)
