# TypeScript typings for Policy Troubleshooter API v3beta

For detailed description please check [documentation](https://cloud.google.com/iam/).

## Installing

Install typings for Policy Troubleshooter API:

```
npm install @types/gapi.client.policytroubleshooter-v3beta --save-dev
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
      "gapi.client.policytroubleshooter-v3beta"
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
  'https://policytroubleshooter.googleapis.com/$discovery/rest?version=v3beta',
  () => {
    // now we can use:
    // gapi.client.policytroubleshooter
  },
);
```

```typescript
// Deprecated, use discovery document URL, see https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md#----gapiclientloadname----version----callback--
gapi.client.load('policytroubleshooter', 'v3beta', () => {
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
Checks whether a principal has a specific permission for a specific resource, and explains why the principal does or doesn't have that permission. # IAM Permissions Policy Troubleshooter analyzes a principal's access based on the policies that the caller has permission to view: - **Allow policies:** Requires `..getIamPolicy` on the target resource specified in `access_tuple.full_resource_name` and on its ancestor resources (for example, `resourcemanager.projects.getIamPolicy` or `resourcemanager.organizations.getIamPolicy`). These permissions are included in the Security Reviewer role (`roles/iam.securityReviewer`). If the role binding contains certain elements (such as custom roles, conditions, service account principal sets, or Google Groups), additional read permissions may be required. - **Deny policies:** Requires `iam.denypolicies.get` and `iam.denypolicies.list` on the target resource and its ancestor resources. These permissions are included in the Deny Reviewer role (`roles/iam.denyReviewer`). - **Principal access boundary (PAB) policies:** Requires `iam.principalaccessboundarypolicies.get` on the organization whose principal set includes the principal. This permission is included in the Principal Access Boundary Policy Viewer role (`roles/iam.principalAccessBoundaryViewer`). Also requires organization-level permissions to view policy bindings for relevant principal sets. These permissions have the form `..searchPolicyBindings`, where `` is the principal set and `` is the service that owns the principal set (for example, `resourcemanager.projects.searchPolicyBindings` or `iam.workforcePools.searchPolicyBindings`). For more information, see [Required permissions for Policy Troubleshooter](https://cloud.google.com/policy-intelligence/docs/troubleshoot-access#required-permissions).
*/
await gapi.client.policytroubleshooter.iam.troubleshoot({});

/*
Checks the access request associated with the error identifier and explains why the access is denied by IAM policies.
*/
await gapi.client.policytroubleshooter.iam.troubleshootError({});
```

For provenance information see [Provenance section on NPM](https://www.npmjs.com/package/@maxim_mazurok/gapi.client.policytroubleshooter-v3beta#Provenance:~:text=none-,Provenance,-Built%20and%20signed)
