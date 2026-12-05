# TypeScript typings for Compute Engine API alpha

Creates and runs virtual machines on Google Cloud Platform.
For detailed description please check [documentation](https://cloud.google.com/compute/).

## Installing

Install typings for Compute Engine API:

```
npm install @types/gapi.client.compute-alpha --save-dev
```

## TypeScript 6.0+

TypeScript 6.0 changed `types` to default to `[]`. You must now explicitly list type packages in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": ["gapi", "gapi.auth2", "gapi.client", "gapi.client.compute-alpha"]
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
  'https://www.googleapis.com/discovery/v1/apis/compute/alpha/rest',
  () => {
    // now we can use:
    // gapi.client.compute
  },
);
```

```typescript
// Deprecated, use discovery document URL, see https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md#----gapiclientloadname----version----callback--
gapi.client.load('compute', 'alpha', () => {
  // now we can use:
  // gapi.client.compute
});
```

Don't forget to authenticate your client before sending any request to resources:

```typescript
// declare client_id registered in Google Developers Console
var client_id = '',
  scope = [
    // See, edit, configure, and delete your Google Cloud data and see the email address for your Google Account.
    'https://www.googleapis.com/auth/cloud-platform',

    // View and manage your Google Compute Engine resources
    'https://www.googleapis.com/auth/compute',

    // View your Google Compute Engine resources
    'https://www.googleapis.com/auth/compute.readonly',

    // Manage your data and permissions in Cloud Storage and see the email address for your Google Account
    'https://www.googleapis.com/auth/devstorage.full_control',

    // View your data in Google Cloud Storage
    'https://www.googleapis.com/auth/devstorage.read_only',

    // Manage your data in Cloud Storage and see the email address of your Google Account
    'https://www.googleapis.com/auth/devstorage.read_write',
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

After that you can use Compute Engine API resources: <!-- TODO: make this work for multiple namespaces -->

```typescript

/*
Deletes the specified AcceleratorPodController resource.
*/
await gapi.client.compute.acceleratorPodControllers.delete({ project: "project", resourceId: "resourceId", zone: "zone",  });

/*
Gets the specified AcceleratorPodController resource.
*/
await gapi.client.compute.acceleratorPodControllers.get({ project: "project", resourceId: "resourceId", zone: "zone",  });

/*
Inserts a new AcceleratorPodController resource.
*/
await gapi.client.compute.acceleratorPodControllers.insert({ project: "project", zone: "zone",  });

/*
Lists the AcceleratorPodController resources in the specified zone.
*/
await gapi.client.compute.acceleratorPodControllers.list({ project: "project", zone: "zone",  });

/*
Patches the specified AcceleratorPodController resource.
*/
await gapi.client.compute.acceleratorPodControllers.patch({ project: "project", resourceId: "resourceId", zone: "zone",  });

/*
Retrieves an aggregated list of accelerator types.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.acceleratorTypes.aggregatedList({ project: "project",  });

/*
Returns the specified accelerator type.
*/
await gapi.client.compute.acceleratorTypes.get({ acceleratorType: "acceleratorType", project: "project", zone: "zone",  });

/*
Retrieves a list of accelerator types that are available to the specified
project.
*/
await gapi.client.compute.acceleratorTypes.list({ project: "project", zone: "zone",  });

/*
Retrieves an aggregated list of addresses.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.addresses.aggregatedList({ project: "project",  });

/*
Deletes the specified address resource.
*/
await gapi.client.compute.addresses.delete({ address: "address", project: "project", region: "region",  });

/*
Returns the specified address resource.
*/
await gapi.client.compute.addresses.get({ address: "address", project: "project", region: "region",  });

/*
Creates an address resource in the specified project by using the data
included in the request.
*/
await gapi.client.compute.addresses.insert({ project: "project", region: "region",  });

/*
Retrieves a list of addresses contained within
the specified region.
*/
await gapi.client.compute.addresses.list({ project: "project", region: "region",  });

/*
Moves the specified address resource.
*/
await gapi.client.compute.addresses.move({ address: "address", project: "project", region: "region",  });

/*
Sets the labels on an Address. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.addresses.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.addresses.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Set a custom ptr domain name on regional address.
*/
await gapi.client.compute.addresses.updatePublicPtr({ address: "address", project: "project", region: "region",  });

/*
Advise how, where and when to create the requested amount of instances
with specified accelerators, within the specified time and location limits.
The method recommends creating future reservations for the requested
resources.
*/
await gapi.client.compute.advice.calendarMode({ project: "project", region: "region",  });

/*
Advises on whether extending an existing future reservation is possible
based on the desired extension end time. If capacity isn't available for
the entire requested duration, the method recommends the longest possible
extension.
*/
await gapi.client.compute.advice.calendarModeExtension({ project: "project", region: "region",  });

/*
Advice on making real-time decisions (such as choosing zone or
machine types) during deployment to maximize your chances of obtaining
capacity.
*/
await gapi.client.compute.advice.capacity({ project: "project", region: "region",  });

/*
Gets the capacity history.
*/
await gapi.client.compute.advice.capacityHistory({ project: "project", region: "region",  });

/*
Retrieves an aggregated list of autoscalers.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.autoscalers.aggregatedList({ project: "project",  });

/*
Deletes the specified autoscaler.
*/
await gapi.client.compute.autoscalers.delete({ autoscaler: "autoscaler", project: "project", zone: "zone",  });

/*
Returns the specified autoscaler resource.
*/
await gapi.client.compute.autoscalers.get({ autoscaler: "autoscaler", project: "project", zone: "zone",  });

/*
Creates an autoscaler in the specified project using the data
included in the request.
*/
await gapi.client.compute.autoscalers.insert({ project: "project", zone: "zone",  });

/*
Retrieves a list of autoscalers contained within
the specified zone.
*/
await gapi.client.compute.autoscalers.list({ project: "project", zone: "zone",  });

/*
Updates an autoscaler in the specified project using the data
included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.autoscalers.patch({ project: "project", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.autoscalers.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Updates an autoscaler in the specified project using the data
included in the request.
*/
await gapi.client.compute.autoscalers.update({ project: "project", zone: "zone",  });

/*
Adds a key for validating requests with signed URLs for this backend
bucket.
*/
await gapi.client.compute.backendBuckets.addSignedUrlKey({ backendBucket: "backendBucket", project: "project",  });

/*
Retrieves the list of all BackendBucket resources, regional and global,
available to the specified project.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.backendBuckets.aggregatedList({ project: "project",  });

/*
Deletes the specified BackendBucket resource.
*/
await gapi.client.compute.backendBuckets.delete({ backendBucket: "backendBucket", project: "project",  });

/*
Deletes a key for validating requests with signed URLs for this backend
bucket.
*/
await gapi.client.compute.backendBuckets.deleteSignedUrlKey({ backendBucket: "backendBucket", keyName: "keyName", project: "project",  });

/*
Returns the specified BackendBucket resource.
*/
await gapi.client.compute.backendBuckets.get({ backendBucket: "backendBucket", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.backendBuckets.getIamPolicy({ project: "project", resource: "resource",  });

/*
Creates a BackendBucket resource in the specified project using
the data included in the request.
*/
await gapi.client.compute.backendBuckets.insert({ project: "project",  });

/*
Retrieves the list of BackendBucket resources available to the specified
project.
*/
await gapi.client.compute.backendBuckets.list({ project: "project",  });

/*
Retrieves a list of all usable backend buckets in the specified project.
*/
await gapi.client.compute.backendBuckets.listUsable({ project: "project",  });

/*
Updates the specified BackendBucket resource with the data included in the
request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.backendBuckets.patch({ backendBucket: "backendBucket", project: "project",  });

/*
Sets the edge security policy for the specified backend bucket.
*/
await gapi.client.compute.backendBuckets.setEdgeSecurityPolicy({ backendBucket: "backendBucket", project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.backendBuckets.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.backendBuckets.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates the specified BackendBucket resource with the data included in the
request.
*/
await gapi.client.compute.backendBuckets.update({ backendBucket: "backendBucket", project: "project",  });

/*
Adds a key for validating requests with signed URLs for this backend
service.
*/
await gapi.client.compute.backendServices.addSignedUrlKey({ backendService: "backendService", project: "project",  });

/*
Retrieves the list of all BackendService resources, regional and global,
available to the specified project.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.backendServices.aggregatedList({ project: "project",  });

/*
Deletes the specified BackendService resource.
*/
await gapi.client.compute.backendServices.delete({ backendService: "backendService", project: "project",  });

/*
Deletes a key for validating requests with signed URLs for this backend
service.
*/
await gapi.client.compute.backendServices.deleteSignedUrlKey({ backendService: "backendService", keyName: "keyName", project: "project",  });

/*
Returns the specified BackendService resource.
*/
await gapi.client.compute.backendServices.get({ backendService: "backendService", project: "project",  });

/*
Returns effective security policies applied to this backend service.
*/
await gapi.client.compute.backendServices.getEffectiveSecurityPolicies({ backendService: "backendService", project: "project",  });

/*
Gets the most recent health check results for this
BackendService.

Example request body:

{
  "group": "/zones/us-east1-b/instanceGroups/lb-backend-example"
}
*/
await gapi.client.compute.backendServices.getHealth({ backendService: "backendService", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.backendServices.getIamPolicy({ project: "project", resource: "resource",  });

/*
Creates a BackendService resource in the specified project using
the data included in the request. For more information, see
Backend services overview.
*/
await gapi.client.compute.backendServices.insert({ project: "project",  });

/*
Retrieves the list of BackendService resources available to the specified
project.
*/
await gapi.client.compute.backendServices.list({ project: "project",  });

/*
Retrieves a list of all usable backend services for Application Load
Balancers and Proxy Network Load Balancers in the specified project.
Backend services for external and internal passthrough Network Load
Balancers are not included in the response.
*/
await gapi.client.compute.backendServices.listUsable({ project: "project",  });

/*
Patches the specified BackendService resource with the data included in the
request. For more information, see
Backend services overview. This method
supports PATCH semantics and uses the JSON merge
patch format and processing rules.
*/
await gapi.client.compute.backendServices.patch({ backendService: "backendService", project: "project",  });

/*
Sets the edge security policy for the specified backend service.
*/
await gapi.client.compute.backendServices.setEdgeSecurityPolicy({ backendService: "backendService", project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.backendServices.setIamPolicy({ project: "project", resource: "resource",  });

/*
Sets the Google Cloud Armor security policy for the specified backend
service. For more information, seeGoogle
Cloud Armor Overview
*/
await gapi.client.compute.backendServices.setSecurityPolicy({ backendService: "backendService", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.backendServices.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates the specified BackendService resource with the data included in the
request. For more information, seeBackend
services overview.
*/
await gapi.client.compute.backendServices.update({ backendService: "backendService", project: "project",  });

/*
Deletes the specified cross-site network in the given scope.
*/
await gapi.client.compute.crossSiteNetworks.delete({ crossSiteNetwork: "crossSiteNetwork", project: "project",  });

/*
Returns the specified cross-site network in the given scope.
*/
await gapi.client.compute.crossSiteNetworks.get({ crossSiteNetwork: "crossSiteNetwork", project: "project",  });

/*
Creates a cross-site network in the specified project in the given scope
using the parameters that are included in the request.
*/
await gapi.client.compute.crossSiteNetworks.insert({ project: "project",  });

/*
Lists the cross-site networks for a project in the given scope.
*/
await gapi.client.compute.crossSiteNetworks.list({ project: "project",  });

/*
Updates the specified cross-site network with the data included in
the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.crossSiteNetworks.patch({ crossSiteNetwork: "crossSiteNetwork", project: "project",  });

/*
Deletes the specified DhcpOptionsConfig in the given location
*/
await gapi.client.compute.dhcpOptionsConfigs.delete({ dhcpOptionsConfig: "dhcpOptionsConfig", project: "project", region: "region",  });

/*
Returns the specified DhcpOptionsConfig resource in the given location.
*/
await gapi.client.compute.dhcpOptionsConfigs.get({ dhcpOptionsConfig: "dhcpOptionsConfig", project: "project", region: "region",  });

/*
Creates a DhcpOptionsConfig in the specified project in the given location
using the parameters that are included in the request.
*/
await gapi.client.compute.dhcpOptionsConfigs.insert({ project: "project", region: "region",  });

/*
Lists the DhcpOptionsConfigs for a project in the given location.
*/
await gapi.client.compute.dhcpOptionsConfigs.list({ project: "project", region: "region",  });

/*
Patches the specified DhcpOptionsConfig resource with the data included in
the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.dhcpOptionsConfigs.patch({ dhcpOptionsConfig: "dhcpOptionsConfig", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.dhcpOptionsConfigs.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Adds existing resource policies to a disk. You can only add one
policy which will be applied to this disk for scheduling snapshot
creation.
*/
await gapi.client.compute.disks.addResourcePolicies({ disk: "disk", project: "project", zone: "zone",  });

/*
Retrieves an aggregated list of persistent disks.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.disks.aggregatedList({ project: "project",  });

/*
Bulk create a set of disks.
*/
await gapi.client.compute.disks.bulkInsert({ project: "project", zone: "zone",  });

/*
Sets the labels on many disks at once. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.disks.bulkSetLabels({ project: "project", zone: "zone",  });

/*
Converts a persistent disk to support Gen4+ VMs.
*/
await gapi.client.compute.disks.convert({ disk: "disk", project: "project", zone: "zone",  });

/*
Creates a snapshot of a specified persistent disk. For regular snapshot
creation, consider using snapshots.insert
instead, as that method supports more features, such as creating snapshots
in a project different from the source disk project.
*/
await gapi.client.compute.disks.createSnapshot({ disk: "disk", project: "project", zone: "zone",  });

/*
Deletes the specified persistent disk. Deleting a disk removes its data
permanently and is irreversible. However, deleting a disk does not
delete any snapshots
previously made from the disk. You must separatelydelete
snapshots.
*/
await gapi.client.compute.disks.delete({ disk: "disk", project: "project", zone: "zone",  });

/*
Returns the specified persistent disk.
*/
await gapi.client.compute.disks.get({ disk: "disk", project: "project", zone: "zone",  });

/*
Gets the status of current async replication for a given device.
*/
await gapi.client.compute.disks.getAsyncReplicationStatus({ disk: "disk", project: "project", zone: "zone",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.disks.getIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Creates a persistent disk in the specified project using the data
in the request. You can create a disk from a source
(sourceImage, sourceSnapshot, orsourceDisk) or create an empty 500 GB data disk by
omitting all properties. You can also create a disk that is larger than
the default size by specifying the sizeGb property.
*/
await gapi.client.compute.disks.insert({ project: "project", zone: "zone",  });

/*
Retrieves a list of persistent disks contained within
the specified zone.
*/
await gapi.client.compute.disks.list({ project: "project", zone: "zone",  });

/*
Removes resource policies from a disk.
*/
await gapi.client.compute.disks.removeResourcePolicies({ disk: "disk", project: "project", zone: "zone",  });

/*
Resizes the specified persistent disk.
You can only increase the size of the disk.
*/
await gapi.client.compute.disks.resize({ disk: "disk", project: "project", zone: "zone",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.disks.setIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Sets the labels on a disk. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.disks.setLabels({ project: "project", resource: "resource", zone: "zone",  });

/*
Starts asynchronous replication.
Must be invoked on the primary disk.
*/
await gapi.client.compute.disks.startAsyncReplication({ disk: "disk", project: "project", zone: "zone",  });

/*
Stops asynchronous replication.
Can be invoked either on the primary or on the secondary disk.
*/
await gapi.client.compute.disks.stopAsyncReplication({ disk: "disk", project: "project", zone: "zone",  });

/*
Stops asynchronous replication for a consistency group of disks.
Can be invoked either in the primary or secondary scope.
*/
await gapi.client.compute.disks.stopGroupAsyncReplication({ project: "project", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.disks.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Updates the specified disk with the data included in the request.
The update is performed only on selected fields included as part
of update-mask.
*/
await gapi.client.compute.disks.update({ disk: "disk", project: "project", zone: "zone",  });

/*
Rotates the customer-managed
encryption key to the latest version for the specified persistent disk.
*/
await gapi.client.compute.disks.updateKmsKey({ disk: "disk", project: "project", zone: "zone",  });

/*
Wait for replication to catch up on the secondary disk.
*/
await gapi.client.compute.disks.waitForReplicationCatchUp({ disk: "disk", project: "project", zone: "zone",  });

/*
Get Zonal Disk Settings.
*/
await gapi.client.compute.diskSettings.get({ project: "project", zone: "zone",  });

/*
Patch Zonal Disk Settings
*/
await gapi.client.compute.diskSettings.patch({ project: "project", zone: "zone",  });

/*
Retrieves an aggregated list of disk types.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.diskTypes.aggregatedList({ project: "project",  });

/*
Returns the specified disk type.
*/
await gapi.client.compute.diskTypes.get({ diskType: "diskType", project: "project", zone: "zone",  });

/*
Retrieves a list of disk types available to the specified
project.
*/
await gapi.client.compute.diskTypes.list({ project: "project", zone: "zone",  });

/*
Deletes the specified externalVpnGateway.
*/
await gapi.client.compute.externalVpnGateways.delete({ externalVpnGateway: "externalVpnGateway", project: "project",  });

/*
Returns the specified externalVpnGateway. Get a list of available
externalVpnGateways by making a list() request.
*/
await gapi.client.compute.externalVpnGateways.get({ externalVpnGateway: "externalVpnGateway", project: "project",  });

/*
Creates a ExternalVpnGateway in the specified project using
the data included in the request.
*/
await gapi.client.compute.externalVpnGateways.insert({ project: "project",  });

/*
Retrieves the list of ExternalVpnGateway available to the specified
project.
*/
await gapi.client.compute.externalVpnGateways.list({ project: "project",  });

/*
Sets the labels on an ExternalVpnGateway. To learn more about labels,
read the Labeling
Resources documentation.
*/
await gapi.client.compute.externalVpnGateways.setLabels({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.externalVpnGateways.testIamPermissions({ project: "project", resource: "resource",  });

/*
Inserts an association for the specified firewall policy.
*/
await gapi.client.compute.firewallPolicies.addAssociation({ firewallPolicy: "firewallPolicy",  });

/*
Inserts a packet mirroring rule into a firewall policy.
*/
await gapi.client.compute.firewallPolicies.addPacketMirroringRule({ firewallPolicy: "firewallPolicy",  });

/*
Inserts a rule into a firewall policy.
*/
await gapi.client.compute.firewallPolicies.addRule({ firewallPolicy: "firewallPolicy",  });

/*
Copies rules to the specified firewall policy.
*/
await gapi.client.compute.firewallPolicies.cloneRules({ firewallPolicy: "firewallPolicy",  });

/*
Deletes the specified policy.
*/
await gapi.client.compute.firewallPolicies.delete({ firewallPolicy: "firewallPolicy",  });

/*
Starts a brand new progressive rollout of hierarchical firewall policy.
This API will return an error when there is an ongoing progressive rollout.
*/
await gapi.client.compute.firewallPolicies.forceStartProgressiveRollout({ firewallPolicy: "firewallPolicy",  });

/*
Returns the specified firewall policy.
*/
await gapi.client.compute.firewallPolicies.get({ firewallPolicy: "firewallPolicy",  });

/*
Gets an association with the specified name.
*/
await gapi.client.compute.firewallPolicies.getAssociation({ firewallPolicy: "firewallPolicy",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.firewallPolicies.getIamPolicy({ resource: "resource",  });

/*
Gets a packet mirroring rule of the specified priority.
*/
await gapi.client.compute.firewallPolicies.getPacketMirroringRule({ firewallPolicy: "firewallPolicy",  });

/*
Gets a rule of the specified priority.
*/
await gapi.client.compute.firewallPolicies.getRule({ firewallPolicy: "firewallPolicy",  });

/*
Creates a new policy in the specified project using the data included in
the request.
*/
await gapi.client.compute.firewallPolicies.insert({  });

/*
Lists all the policies that have been configured for the specified
folder or organization.
*/
await gapi.client.compute.firewallPolicies.list({  });

/*
Lists associations of a specified target, i.e., organization or folder.
*/
await gapi.client.compute.firewallPolicies.listAssociations({  });

/*
Moves the specified firewall policy.
*/
await gapi.client.compute.firewallPolicies.move({ firewallPolicy: "firewallPolicy",  });

/*
Patches the specified policy with the data included in the request.
*/
await gapi.client.compute.firewallPolicies.patch({ firewallPolicy: "firewallPolicy",  });

/*
Patches a packet mirroring rule of the specified priority.
*/
await gapi.client.compute.firewallPolicies.patchPacketMirroringRule({ firewallPolicy: "firewallPolicy",  });

/*
Patches a rule of the specified priority.
*/
await gapi.client.compute.firewallPolicies.patchRule({ firewallPolicy: "firewallPolicy",  });

/*
Removes an association for the specified firewall policy.
*/
await gapi.client.compute.firewallPolicies.removeAssociation({ firewallPolicy: "firewallPolicy",  });

/*
Deletes a packet mirroring rule of the specified priority.
*/
await gapi.client.compute.firewallPolicies.removePacketMirroringRule({ firewallPolicy: "firewallPolicy",  });

/*
Deletes a rule of the specified priority.
*/
await gapi.client.compute.firewallPolicies.removeRule({ firewallPolicy: "firewallPolicy",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.firewallPolicies.setIamPolicy({ resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.firewallPolicies.testIamPermissions({ resource: "resource",  });

/*
Deletes the specified firewall.
*/
await gapi.client.compute.firewalls.delete({ firewall: "firewall", project: "project",  });

/*
Returns the specified firewall.
*/
await gapi.client.compute.firewalls.get({ firewall: "firewall", project: "project",  });

/*
Creates a firewall rule in the specified project using the data
included in the request.
*/
await gapi.client.compute.firewalls.insert({ project: "project",  });

/*
Retrieves the list of firewall rules available to the specified
project.
*/
await gapi.client.compute.firewalls.list({ project: "project",  });

/*
Updates the specified firewall rule with the data included in the
request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.firewalls.patch({ firewall: "firewall", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.firewalls.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates the specified firewall rule with the data included in the
request.
Note that all fields will be updated if using PUT, even fields that are not
specified. To update individual fields, please use PATCH instead.
*/
await gapi.client.compute.firewalls.update({ firewall: "firewall", project: "project",  });

/*
Retrieves the list of all folder level VM Extension Policy resources
available to the specified folder.

To prevent failure, it's recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.aggregatedList({ folder: "folder",  });

/*
Purge scoped resources (zonal policies) from a folder level global
VM extension policy, and then delete the global VM extension policy. Purge
of the scoped resources is a pre-condition of the global VM extension
policy deletion. The deletion of the global VM extension policy happens
after the purge rollout is done, so it's not a part of the LRO. It's an
automatic process that triggers in the backend.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.delete({ folder: "folder", globalVmExtensionPolicy: "globalVmExtensionPolicy",  });

/*
Gets details of a folder level GlobalVmExtensionPolicy.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.get({ folder: "folder", globalVmExtensionPolicy: "globalVmExtensionPolicy",  });

/*
Retrieves details of a specific VM extension.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.getVmExtension({ extensionName: "extensionName", folder: "folder",  });

/*
Creates a new folder level GlobalVmExtensionPolicy.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.insert({ folder: "folder",  });

/*
Lists folder level GlobalVmExtensionPolicies.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.list({ folder: "folder",  });

/*
Lists all VM extensions within a folder.
This is a read-only API.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.listVmExtensions({ folder: "folder",  });

/*
Updates a folder level GlobalVmExtensionPolicy.
*/
await gapi.client.compute.folderGlobalVmExtensionPolicies.update({ folder: "folder", globalVmExtensionPolicy: "globalVmExtensionPolicy",  });

/*
Deletes a specified zone VM extension policy within a folder.
*/
await gapi.client.compute.folderZoneVmExtensionPolicies.delete({ folder: "folder", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves details of a specific zone VM extension policy within a folder.
*/
await gapi.client.compute.folderZoneVmExtensionPolicies.get({ folder: "folder", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves details of a specific VM extension within a folder.
*/
await gapi.client.compute.folderZoneVmExtensionPolicies.getVmExtension({ extensionName: "extensionName", folder: "folder", zone: "zone",  });

/*
Creates a new zone-level VM extension policy within a folder.
*/
await gapi.client.compute.folderZoneVmExtensionPolicies.insert({ folder: "folder", zone: "zone",  });

/*
Lists all VM extension policies within a specific zone for a folder.
*/
await gapi.client.compute.folderZoneVmExtensionPolicies.list({ folder: "folder", zone: "zone",  });

/*
Lists all VM extensions within a specific zone for a folder.
This is a read-only API.
*/
await gapi.client.compute.folderZoneVmExtensionPolicies.listVmExtensions({ folder: "folder", zone: "zone",  });

/*
Modifies an existing zone VM extension policy within a folder.
*/
await gapi.client.compute.folderZoneVmExtensionPolicies.update({ folder: "folder", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves an aggregated list of forwarding rules.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.forwardingRules.aggregatedList({ project: "project",  });

/*
Deletes the specified ForwardingRule resource.
*/
await gapi.client.compute.forwardingRules.delete({ forwardingRule: "forwardingRule", project: "project", region: "region",  });

/*
Returns the specified ForwardingRule resource.
*/
await gapi.client.compute.forwardingRules.get({ forwardingRule: "forwardingRule", project: "project", region: "region",  });

/*
Creates a ForwardingRule resource in the specified project and region using
the data included in the request.
*/
await gapi.client.compute.forwardingRules.insert({ project: "project", region: "region",  });

/*
Retrieves a list of ForwardingRule resources available to the specified
project and region.
*/
await gapi.client.compute.forwardingRules.list({ project: "project", region: "region",  });

/*
Updates the specified forwarding rule with the data included in the
request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules. Currently, you can only
patch the network_tier field.
*/
await gapi.client.compute.forwardingRules.patch({ forwardingRule: "forwardingRule", project: "project", region: "region",  });

/*
Sets the labels on the specified resource. To learn more about labels,
read the
Labeling Resources documentation.
*/
await gapi.client.compute.forwardingRules.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Changes target URL for forwarding rule. The new target should be of the
same type as the old target.
*/
await gapi.client.compute.forwardingRules.setTarget({ forwardingRule: "forwardingRule", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.forwardingRules.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves an aggregated list of future reservations.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.futureReservations.aggregatedList({ project: "project",  });

/*
Cancel the specified future reservation.
*/
await gapi.client.compute.futureReservations.cancel({ futureReservation: "futureReservation", project: "project", zone: "zone",  });

/*
Deletes the specified future reservation.
*/
await gapi.client.compute.futureReservations.delete({ futureReservation: "futureReservation", project: "project", zone: "zone",  });

/*
Retrieves information about the specified future reservation.
*/
await gapi.client.compute.futureReservations.get({ futureReservation: "futureReservation", project: "project", zone: "zone",  });

/*
Creates a new Future Reservation.
*/
await gapi.client.compute.futureReservations.insert({ project: "project", zone: "zone",  });

/*
A list of all the future reservations that have been configured for the
specified project in specified zone.
*/
await gapi.client.compute.futureReservations.list({ project: "project", zone: "zone",  });

/*
Updates the specified future reservation.
*/
await gapi.client.compute.futureReservations.update({ futureReservation: "futureReservation", project: "project", zone: "zone",  });

/*
Deletes the specified address resource.
*/
await gapi.client.compute.globalAddresses.delete({ address: "address", project: "project",  });

/*
Returns the specified address resource.
*/
await gapi.client.compute.globalAddresses.get({ address: "address", project: "project",  });

/*
Find owner instance from given ip address
*/
await gapi.client.compute.globalAddresses.getOwnerInstance({ project: "project",  });

/*
Creates an address resource in the specified project by using the data
included in the request.
*/
await gapi.client.compute.globalAddresses.insert({ project: "project",  });

/*
Retrieves a list of global addresses.
*/
await gapi.client.compute.globalAddresses.list({ project: "project",  });

/*
Moves the specified address resource from one project to another project.
*/
await gapi.client.compute.globalAddresses.move({ address: "address", project: "project",  });

/*
Sets the labels on a GlobalAddress. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.globalAddresses.setLabels({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.globalAddresses.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves the specified Operations resource.
*/
await gapi.client.compute.globalFolderOperations.get({ folder: "folder", operation: "operation",  });

/*
Retrieves a list of Operation resources contained within the specified
folder.
*/
await gapi.client.compute.globalFolderOperations.list({ folder: "folder",  });

/*
Deletes the specified GlobalForwardingRule resource.
*/
await gapi.client.compute.globalForwardingRules.delete({ forwardingRule: "forwardingRule", project: "project",  });

/*
Returns the specified GlobalForwardingRule resource. Gets a list of
available forwarding rules by making a list() request.
*/
await gapi.client.compute.globalForwardingRules.get({ forwardingRule: "forwardingRule", project: "project",  });

/*
Creates a GlobalForwardingRule resource in the specified project using
the data included in the request.
*/
await gapi.client.compute.globalForwardingRules.insert({ project: "project",  });

/*
Retrieves a list of GlobalForwardingRule resources available to the
specified project.
*/
await gapi.client.compute.globalForwardingRules.list({ project: "project",  });

/*
Updates the specified forwarding rule with the data included in the
request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules. Currently, you can only
patch the network_tier field.
*/
await gapi.client.compute.globalForwardingRules.patch({ forwardingRule: "forwardingRule", project: "project",  });

/*
Sets the labels on the specified resource. To learn more about labels,
read the
Labeling resources documentation.
*/
await gapi.client.compute.globalForwardingRules.setLabels({ project: "project", resource: "resource",  });

/*
Changes target URL for the GlobalForwardingRule resource. The new target
should be of the same type as the old target.
*/
await gapi.client.compute.globalForwardingRules.setTarget({ forwardingRule: "forwardingRule", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.globalForwardingRules.testIamPermissions({ project: "project", resource: "resource",  });

/*
Gets the Global Frontend Billing Bundle Settings for a project.
*/
await gapi.client.compute.globalFrontendSettings.get({ project: "project",  });

/*
Updates the Global Frontend Billing Bundle Settings for a project.
*/
await gapi.client.compute.globalFrontendSettings.patch({ project: "project",  });

/*
Attach a network endpoint to the specified network endpoint group.
*/
await gapi.client.compute.globalNetworkEndpointGroups.attachNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project",  });

/*
Deletes the specified network endpoint group.Note that the NEG cannot be
deleted if there are backend services referencing it.
*/
await gapi.client.compute.globalNetworkEndpointGroups.delete({ networkEndpointGroup: "networkEndpointGroup", project: "project",  });

/*
Detach the network endpoint from the specified network endpoint group.
*/
await gapi.client.compute.globalNetworkEndpointGroups.detachNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project",  });

/*
Returns the specified network endpoint group.
*/
await gapi.client.compute.globalNetworkEndpointGroups.get({ networkEndpointGroup: "networkEndpointGroup", project: "project",  });

/*
Creates a network endpoint group in the specified project using the
parameters that are included in the request.

Note: Use the following APIs to manage network endpoint groups:

   -
   To manage NEGs with zonal scope (such as zonal NEGs, hybrid connectivity
   NEGs): zonal
   API
   -
   To manage NEGs with regional scope (such as regional internet NEGs,
   serverless NEGs, Private Service Connect NEGs): regional
   API
   -
   To manage NEGs with global scope (such as global internet NEGs):global
   API
*/
await gapi.client.compute.globalNetworkEndpointGroups.insert({ project: "project",  });

/*
Retrieves the list of network endpoint groups that are located in the
specified project.
*/
await gapi.client.compute.globalNetworkEndpointGroups.list({ project: "project",  });

/*
Lists the network endpoints in the specified network endpoint group.
*/
await gapi.client.compute.globalNetworkEndpointGroups.listNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project",  });

/*
Retrieves an aggregated list of all operations.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.globalOperations.aggregatedList({ project: "project",  });

/*
Deletes the specified Operations resource.
*/
await gapi.client.compute.globalOperations.delete({ operation: "operation", project: "project",  });

/*
Retrieves the specified Operations resource.
*/
await gapi.client.compute.globalOperations.get({ operation: "operation", project: "project",  });

/*
Retrieves a list of Operation resources contained within the specified
project.
*/
await gapi.client.compute.globalOperations.list({ project: "project",  });

/*
Waits for the specified Operation resource to return as `DONE`
or for the request to approach the 2 minute deadline, and retrieves the
specified Operation resource. This method differs from the
`GET` method in that it waits for no more than the default
deadline (2 minutes) and then returns the current state of the operation,
which might be `DONE` or still in progress.

This method is called on a best-effort basis. Specifically:


    - In uncommon cases, when the server is overloaded, the request might
    return before the default deadline is reached, or might return after zero
    seconds.
   - If the default deadline is reached, there is no guarantee that the
    operation is actually done when the method returns. Be prepared to retry
    if the operation is not `DONE`.
*/
await gapi.client.compute.globalOperations.wait({ operation: "operation", project: "project",  });

/*
Deletes the specified Operations resource.
*/
await gapi.client.compute.globalOrganizationOperations.delete({ operation: "operation",  });

/*
Retrieves the specified Operations resource. Gets a list of operations
by making a `list()` request.
*/
await gapi.client.compute.globalOrganizationOperations.get({ operation: "operation",  });

/*
Retrieves a list of Operation resources contained within the specified
organization.
*/
await gapi.client.compute.globalOrganizationOperations.list({  });

/*
Deletes the specified global PublicDelegatedPrefix.
*/
await gapi.client.compute.globalPublicDelegatedPrefixes.delete({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix",  });

/*
Returns the specified global PublicDelegatedPrefix resource.
*/
await gapi.client.compute.globalPublicDelegatedPrefixes.get({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix",  });

/*
Creates a global PublicDelegatedPrefix in the specified project using the
parameters that are included in the request.
*/
await gapi.client.compute.globalPublicDelegatedPrefixes.insert({ project: "project",  });

/*
Lists the global PublicDelegatedPrefixes for a project.
*/
await gapi.client.compute.globalPublicDelegatedPrefixes.list({ project: "project",  });

/*
Patches the specified global PublicDelegatedPrefix resource with the data
included in the request. This method supportsPATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.globalPublicDelegatedPrefixes.patch({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix",  });

/*
Retrieves the list of all VM Extension Policy resources
available to the specified project.

To prevent failure, it's recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.globalVmExtensionPolicies.aggregatedList({ project: "project",  });

/*
Purge scoped resources (zonal policies) from a global VM extension
policy, and then delete the global VM extension policy. Purge of the scoped
resources is a pre-condition of the global VM extension policy deletion.
The deletion of the global VM extension policy happens after the purge
rollout is done, so it's not a part of the LRO. It's an automatic process
that triggers in the backend.
*/
await gapi.client.compute.globalVmExtensionPolicies.delete({ globalVmExtensionPolicy: "globalVmExtensionPolicy", project: "project",  });

/*
Gets details of a global VM extension policy.
*/
await gapi.client.compute.globalVmExtensionPolicies.get({ globalVmExtensionPolicy: "globalVmExtensionPolicy", project: "project",  });

/*
Retrieves details of a specific VM extension.
*/
await gapi.client.compute.globalVmExtensionPolicies.getVmExtension({ extensionName: "extensionName", project: "project",  });

/*
Creates a new project level GlobalVmExtensionPolicy.
*/
await gapi.client.compute.globalVmExtensionPolicies.insert({ project: "project",  });

/*
Lists global VM extension policies.
*/
await gapi.client.compute.globalVmExtensionPolicies.list({ project: "project",  });

/*
Lists all VM extensions within a specific zone for a project.
This is a read-only API.
*/
await gapi.client.compute.globalVmExtensionPolicies.listVmExtensions({ project: "project",  });

/*
Updates a global VM extension policy.
*/
await gapi.client.compute.globalVmExtensionPolicies.update({ globalVmExtensionPolicy: "globalVmExtensionPolicy", project: "project",  });

/*
Retrieves an aggregated list of all of the HaControllers in the specified
project across all regions.
*/
await gapi.client.compute.haControllers.aggregatedList({ project: "project",  });

/*
Deletes an HaController in the specified project.
*/
await gapi.client.compute.haControllers.delete({ haController: "haController", project: "project", region: "region",  });

/*
Fails over a VM targeted by the specified HaController to the selected
zone.
*/
await gapi.client.compute.haControllers.failover({ haController: "haController", project: "project", region: "region",  });

/*
Returns all the details of a specific HaController.
*/
await gapi.client.compute.haControllers.get({ haController: "haController", project: "project", region: "region",  });

/*
Creates HaController in the specified project.
*/
await gapi.client.compute.haControllers.insert({ project: "project", region: "region",  });

/*
Lists all HaControllers in the specified project in the specified region.
*/
await gapi.client.compute.haControllers.list({ project: "project", region: "region",  });

/*
Updates HaController in the specified project.
*/
await gapi.client.compute.haControllers.patch({ haController: "haController", project: "project", region: "region",  });

/*
Retrieves the list of all HealthCheck resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.healthChecks.aggregatedList({ project: "project",  });

/*
Deletes the specified HealthCheck resource.
*/
await gapi.client.compute.healthChecks.delete({ healthCheck: "healthCheck", project: "project",  });

/*
Returns the specified HealthCheck resource.
*/
await gapi.client.compute.healthChecks.get({ healthCheck: "healthCheck", project: "project",  });

/*
Creates a HealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.healthChecks.insert({ project: "project",  });

/*
Retrieves the list of HealthCheck resources available to the specified
project.
*/
await gapi.client.compute.healthChecks.list({ project: "project",  });

/*
Updates a HealthCheck resource in the specified project using the data
included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.healthChecks.patch({ healthCheck: "healthCheck", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.healthChecks.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates a HealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.healthChecks.update({ healthCheck: "healthCheck", project: "project",  });

/*
Retrieves information about the specified host.
*/
await gapi.client.compute.hosts.get({ association: "association", host: "host", project: "project", zone: "zone",  });

/*
Allows customers to get SBOM versions of a host.
*/
await gapi.client.compute.hosts.getVersion({ association: "association", host: "host", project: "project", zone: "zone",  });

/*
Retrieves a list of hosts.
*/
await gapi.client.compute.hosts.list({ association: "association", project: "project", zone: "zone",  });

/*
Deletes the specified HttpHealthCheck resource.
*/
await gapi.client.compute.httpHealthChecks.delete({ httpHealthCheck: "httpHealthCheck", project: "project",  });

/*
Returns the specified HttpHealthCheck resource.
*/
await gapi.client.compute.httpHealthChecks.get({ httpHealthCheck: "httpHealthCheck", project: "project",  });

/*
Creates a HttpHealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.httpHealthChecks.insert({ project: "project",  });

/*
Retrieves the list of HttpHealthCheck resources available to the specified
project.
*/
await gapi.client.compute.httpHealthChecks.list({ project: "project",  });

/*
Updates a HttpHealthCheck resource in the specified project using the data
included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.httpHealthChecks.patch({ httpHealthCheck: "httpHealthCheck", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.httpHealthChecks.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates a HttpHealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.httpHealthChecks.update({ httpHealthCheck: "httpHealthCheck", project: "project",  });

/*
Deletes the specified HttpsHealthCheck resource.
*/
await gapi.client.compute.httpsHealthChecks.delete({ httpsHealthCheck: "httpsHealthCheck", project: "project",  });

/*
Returns the specified HttpsHealthCheck resource.
*/
await gapi.client.compute.httpsHealthChecks.get({ httpsHealthCheck: "httpsHealthCheck", project: "project",  });

/*
Creates a HttpsHealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.httpsHealthChecks.insert({ project: "project",  });

/*
Retrieves the list of HttpsHealthCheck resources available to the specified
project.
*/
await gapi.client.compute.httpsHealthChecks.list({ project: "project",  });

/*
Updates a HttpsHealthCheck resource in the specified project using the data
included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.httpsHealthChecks.patch({ httpsHealthCheck: "httpsHealthCheck", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.httpsHealthChecks.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates a HttpsHealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.httpsHealthChecks.update({ httpsHealthCheck: "httpsHealthCheck", project: "project",  });

/*
Returns the latest image that is part of an image family, is not
deprecated and is rolled out in the specified zone.
*/
await gapi.client.compute.imageFamilyViews.get({ family: "family", project: "project", zone: "zone",  });

/*
Deletes the specified image.
*/
await gapi.client.compute.images.delete({ image: "image", project: "project",  });

/*
Sets the deprecation status of an image.

If an empty request body is given, clears the deprecation status instead.
*/
await gapi.client.compute.images.deprecate({ image: "image", project: "project",  });

/*
Returns the specified image.
*/
await gapi.client.compute.images.get({ image: "image", project: "project",  });

/*
Returns the latest image that is part of an image family and is not
deprecated. For more information on image families, seePublic
image families documentation.
*/
await gapi.client.compute.images.getFromFamily({ family: "family", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.images.getIamPolicy({ project: "project", resource: "resource",  });

/*
Creates an image in the specified project using the data included
in the request.
*/
await gapi.client.compute.images.insert({ project: "project",  });

/*
Retrieves the list of custom images
available to the specified project. Custom images are images you
create that belong to your project. This method does not
get any images that belong to other projects, including publicly-available
images, like Debian 8. If you want to get a list of publicly-available
images, use this method to make a request to the respective image project,
such as debian-cloud or windows-cloud.
*/
await gapi.client.compute.images.list({ project: "project",  });

/*
Patches the specified image with the data included in the request.
Only the following fields can be modified: family, description, and
architecture.
*/
await gapi.client.compute.images.patch({ image: "image", project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.images.setIamPolicy({ project: "project", resource: "resource",  });

/*
Sets the labels on an image. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.images.setLabels({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.images.testIamPermissions({ project: "project", resource: "resource",  });

/*
Returns the specified global ImageView resource, with a regional
context.
*/
await gapi.client.compute.imageViews.get({ project: "project", region: "region", resourceId: "resourceId",  });

/*
Returns a list of global ImageView resources, with a regional
context.
*/
await gapi.client.compute.imageViews.list({ project: "project", region: "region",  });

/*
Cancels the specified resize request and removes it from the queue.
Cancelled resize request does no longer wait for the resources to be
provisioned. Cancel is only possible for requests that are accepted in the
queue.
*/
await gapi.client.compute.instanceGroupManagerResizeRequests.cancel({ instanceGroupManager: "instanceGroupManager", project: "project", resizeRequest: "resizeRequest", zone: "zone",  });

/*
Deletes the specified, inactive resize request. Requests that are still
active cannot be deleted. Deleting request does not delete instances that
were provisioned previously.
*/
await gapi.client.compute.instanceGroupManagerResizeRequests.delete({ instanceGroupManager: "instanceGroupManager", project: "project", resizeRequest: "resizeRequest", zone: "zone",  });

/*
Returns all of the details about the specified resize request.
*/
await gapi.client.compute.instanceGroupManagerResizeRequests.get({ instanceGroupManager: "instanceGroupManager", project: "project", resizeRequest: "resizeRequest", zone: "zone",  });

/*
Creates a new resize request that starts provisioning VMs immediately
or queues VM creation.
*/
await gapi.client.compute.instanceGroupManagerResizeRequests.insert({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Retrieves a list of resize requests that are contained in the
managed instance group.
*/
await gapi.client.compute.instanceGroupManagerResizeRequests.list({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Flags the specified instances to be removed from the
managed instance group. Abandoning an instance does not delete the
instance, but it does remove the instance from any target pools that are
applied by the managed instance group. This method reduces thetargetSize of the managed instance group by the
number of instances that you abandon. This operation is marked asDONE when the action is scheduled even if the instances have
not yet been removed from the group. You must separately verify the
status of the abandoning action with thelistmanagedinstances
method.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.instanceGroupManagers.abandonInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Retrieves the list of managed instance groups and groups them by zone.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.instanceGroupManagers.aggregatedList({ project: "project",  });

/*
Applies changes to selected instances on the managed instance group.
This method can be used to apply new overrides and/or new versions.
*/
await gapi.client.compute.instanceGroupManagers.applyUpdatesToInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Updates the accelerator topologies configuration.
*/
await gapi.client.compute.instanceGroupManagers.configureAcceleratorTopologies({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Creates instances with per-instance configurations in this managed instance
group. Instances are created using the current instance template. Thecreate instances operation is marked DONE if thecreateInstances request is successful. The underlying actions
take additional time. You must separately verify the status of thecreating or actions with the listmanagedinstances
method.
*/
await gapi.client.compute.instanceGroupManagers.createInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Deletes the specified managed instance group and all of the instances
in that group. Note that the instance group must not belong to a
backend service. Read
Deleting an instance group for more information.
*/
await gapi.client.compute.instanceGroupManagers.delete({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Flags the specified instances in the managed instance group for immediate
deletion. The instances are also removed from any target
pools of which they were a member. This method reduces thetargetSize of the managed instance group by the number of
instances that you delete. This operation is marked as DONE
when the action is scheduled even if the instances are still being deleted.
You must separately verify the status of the deleting action
with thelistmanagedinstances
method.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.instanceGroupManagers.deleteInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Deletes selected per-instance configurations for the managed instance
group.
*/
await gapi.client.compute.instanceGroupManagers.deletePerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Returns all of the details about the specified managed instance group.
*/
await gapi.client.compute.instanceGroupManagers.get({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Returns information about available accelerator topologies for a given MIG.
*/
await gapi.client.compute.instanceGroupManagers.getAvailableAcceleratorTopologies({ project: "project", resourceId: "resourceId", zone: "zone",  });

/*
Creates a managed instance group using the information that you specify
in the request. After the group is created, instances in the group are
created using the specified instance template.
This operation is marked as DONE when the group is created
even if the instances in the group have not yet been created. You
must separately verify the status of the individual instances with thelistmanagedinstances
method.

A managed instance group can have up to 1000 VM instances per group. Please
contact Cloud Support if you need an increase in
this limit.
*/
await gapi.client.compute.instanceGroupManagers.insert({ project: "project", zone: "zone",  });

/*
Retrieves a list of managed instance groups that are contained within the
specified project and zone.
*/
await gapi.client.compute.instanceGroupManagers.list({ project: "project", zone: "zone",  });

/*
Lists all errors thrown by actions on instances for a given managed
instance group. The filter and orderBy query
parameters are not supported.
*/
await gapi.client.compute.instanceGroupManagers.listErrors({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Lists all of the instances in the managed instance group. Each instance
in the list has a currentAction, which indicates the action
that the managed instance group is performing on the instance. For example,
if the group is still creating an instance, the currentAction
is CREATING. If a previous action failed, the
list displays the errors for that failed action. The orderBy
query parameter is not supported. The `pageToken` query parameter is
supported only if the group's `listManagedInstancesResults` field is set
to `PAGINATED`.
*/
await gapi.client.compute.instanceGroupManagers.listManagedInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Lists all of the per-instance configurations defined for the managed
instance group. The orderBy query parameter is not supported.
*/
await gapi.client.compute.instanceGroupManagers.listPerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Updates a managed instance group using the information that you specify
in the request.
This operation is marked as DONE when the group is patched
even if the instances in the group are still in the process of being
patched. You must separately verify the status of the individual instances
with thelistManagedInstances
method. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.

If you update your group to specify a new template or instance
configuration, it's possible that your intended specification for each VM
in the group is different from the current state of that VM. To learn how
to apply an updated configuration to the VMs in a MIG, seeUpdating instances in
a MIG.
*/
await gapi.client.compute.instanceGroupManagers.patch({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Inserts or patches per-instance configurations for the managed instance
group. perInstanceConfig.name serves as a key used to
distinguish whether to perform insert or patch.
*/
await gapi.client.compute.instanceGroupManagers.patchPerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Flags the specified VM instances in the managed instance group to be
immediately recreated. Each instance is recreated using the group's current
configuration. This operation is marked as DONE when the flag
is set even if the instances have not yet been recreated. You must
separately verify the status of each instance by checking itscurrentAction field; for more information, see Checking
the status of managed instances.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.instanceGroupManagers.recreateInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Resizes the managed instance group. If you increase the size, the group
creates new instances using the current instance template. If you decrease
the size, the group deletes instances. The resize operation is markedDONE when the resize actions are scheduled even if the group
has not yet added or deleted any instances. You must separately
verify the status of the creating or deleting
actions with thelistmanagedinstances
method.

When resizing down, the instance group arbitrarily chooses the order in
which VMs are deleted. The group takes into account some VM attributes when
making the selection including:

+ The status of the VM instance.
+ The health of the VM instance.
+ The instance template version the VM is based on.
+ For regional managed instance groups, the location of the VM instance.

This list is subject to change.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.
*/
await gapi.client.compute.instanceGroupManagers.resize({ instanceGroupManager: "instanceGroupManager", project: "project", size: 1, zone: "zone",  });

/*
Resizes the managed instance group with advanced configuration options like
disabling creation retries. This is an extended version of theresize method.

If you increase the size of the instance group, the group creates new
instances using the current instance template. If you decrease the size,
the group deletes instances. The resize operation is markedDONE when the resize actions are scheduled even if the group
has not yet added or deleted any instances. You must separately
verify the status of the creating,creatingWithoutRetries, or deleting actions with
the get
orlistmanagedinstances
method.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.
*/
await gapi.client.compute.instanceGroupManagers.resizeAdvanced({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Flags the specified instances in the managed instance group to be
resumed. This method increases thetargetSize and decreases the targetSuspendedSize
of the managed instance group by the number of instances that you resume.
The resumeInstances operation is marked DONE if
the resumeInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theRESUMING action with thelistmanagedinstances
method.

In this request, you can only specify instances that are suspended. For
example, if an instance was previously suspended using the suspendInstances
method, it can be resumed using the resumeInstances method.

If a health check is attached to the managed instance group, the specified
instances will be verified as healthy after they are resumed.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.instanceGroupManagers.resumeInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Motifies the autohealing policy for the instances in this managed
instance group.
[Deprecated] This method is deprecated. UseinstanceGroupManagers.patch instead.
*/
await gapi.client.compute.instanceGroupManagers.setAutoHealingPolicies({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Specifies the instance template to use when creating new instances in this
group. The templates for existing instances in the group do not change
unless you run recreateInstances, runapplyUpdatesToInstances, or set the group'supdatePolicy.type to PROACTIVE.
*/
await gapi.client.compute.instanceGroupManagers.setInstanceTemplate({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Modifies the target pools to which all instances in this managed instance
group are assigned. The target pools automatically apply to all of the
instances in the managed instance group. This operation is markedDONE when you make the request even if the instances have not
yet been added to their target pools. The change might take some time to
apply to all of the instances in the group depending on the size of the
group.
*/
await gapi.client.compute.instanceGroupManagers.setTargetPools({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Flags the specified instances in the managed instance group to be
started. This method increases thetargetSize and decreases the targetStoppedSize
of the managed instance group by the number of instances that you start.
The startInstances operation is marked DONE if
the startInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theSTARTING action with thelistmanagedinstances
method.

In this request, you can only specify instances that are stopped. For
example, if an instance was previously stopped using the stopInstances
method, it can be started using the startInstances method.

If a health check is attached to the managed instance group, the specified
instances will be verified as healthy after they are started.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.instanceGroupManagers.startInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Flags the specified instances in the managed instance group to be
immediately stopped. You can only specify instances that are running in
this request. This method reduces thetargetSize and increases the targetStoppedSize
of the managed instance group by the number of instances that you stop.
The stopInstances operation is marked DONE if
the stopInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theSTOPPING action with thelistmanagedinstances
method.

If the standbyPolicy.initialDelaySec field is set, the group
delays stopping the instances until initialDelaySec have
passed from instance.creationTimestamp (that is, when the
instance was created). This delay gives your application time to
set itself up and initialize on the instance. If more thaninitialDelaySec seconds have passed sinceinstance.creationTimestamp when this method is called, there
will be zero delay.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is stopped.

Stopped instances can be started using the startInstances
method.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.instanceGroupManagers.stopInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Flags the specified instances in the managed instance group to be
immediately suspended. You can only specify instances that are running in
this request. This method reduces thetargetSize and increases the targetSuspendedSize
of the managed instance group by the number of instances that you suspend.
The suspendInstances operation is marked DONE if
the suspendInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theSUSPENDING action with thelistmanagedinstances
method.

If the standbyPolicy.initialDelaySec field is set, the group
delays suspension of the instances until initialDelaySec have
passed from instance.creationTimestamp (that is, when the
instance was created). This delay gives your application time to
set itself up and initialize on the instance. If more thaninitialDelaySec seconds have passed sinceinstance.creationTimestamp when this method is called, there
will be zero delay.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is suspended.

Suspended instances can be resumed using the resumeInstances
method.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.instanceGroupManagers.suspendInstances({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.instanceGroupManagers.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Updates a managed instance group using the information that you specify
in the request.
This operation is marked as DONE when the group is updated
even if the instances in the group have not yet been updated. You must
separately verify the status of the individual instances with thelistManagedInstances
method.

If you update your group to specify a new template or instance
configuration, it's possible that your intended specification for each VM
in the group is different from the current state of that VM. To learn how
to apply an updated configuration to the VMs in a MIG, seeUpdating instances in
a MIG.
*/
await gapi.client.compute.instanceGroupManagers.update({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Inserts or updates per-instance configurations for the managed instance
group. perInstanceConfig.name serves as a key used to
distinguish whether to perform insert or patch.
*/
await gapi.client.compute.instanceGroupManagers.updatePerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", zone: "zone",  });

/*
Adds a list of instances to the specified instance group.  All of the
instances in the instance group must be in the same network/subnetwork.
Read
Adding instances for more information.
*/
await gapi.client.compute.instanceGroups.addInstances({ instanceGroup: "instanceGroup", project: "project", zone: "zone",  });

/*
Retrieves the list of instance groups and sorts them by zone.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.instanceGroups.aggregatedList({ project: "project",  });

/*
Deletes the specified instance group. The instances in the group are not
deleted. Note that instance group must not belong to a backend service.
Read
Deleting an instance group for more information.
*/
await gapi.client.compute.instanceGroups.delete({ instanceGroup: "instanceGroup", project: "project", zone: "zone",  });

/*
Returns the specified zonal instance group. Get a list of available zonal
instance groups by making a list() request.

For managed instance groups, use theinstanceGroupManagers
or regionInstanceGroupManagers
methods instead.
*/
await gapi.client.compute.instanceGroups.get({ instanceGroup: "instanceGroup", project: "project", zone: "zone",  });

/*
Creates an instance group in the specified project using the
parameters that are included in the request.
*/
await gapi.client.compute.instanceGroups.insert({ project: "project", zone: "zone",  });

/*
Retrieves the list of zonal instance group resources contained within the
specified zone.

For managed instance groups, use theinstanceGroupManagers
or regionInstanceGroupManagers
methods instead.
*/
await gapi.client.compute.instanceGroups.list({ project: "project", zone: "zone",  });

/*
Lists the instances in the specified instance group.
The orderBy query parameter is not supported.
The filter query parameter is supported, but only for
expressions that use `eq` (equal) or `ne` (not equal) operators.
*/
await gapi.client.compute.instanceGroups.listInstances({ instanceGroup: "instanceGroup", project: "project", zone: "zone",  });

/*
Removes one or more instances from the specified instance group, but does
not delete those instances.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration before the VM instance is removed or deleted.
*/
await gapi.client.compute.instanceGroups.removeInstances({ instanceGroup: "instanceGroup", project: "project", zone: "zone",  });

/*
Sets the named ports for the specified instance group.
*/
await gapi.client.compute.instanceGroups.setNamedPorts({ instanceGroup: "instanceGroup", project: "project", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.instanceGroups.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Adds an access config to an instance's network interface.
*/
await gapi.client.compute.instances.addAccessConfig({ instance: "instance", networkInterface: "networkInterface", project: "project", zone: "zone",  });

/*
Adds one dynamic network interface to an active instance.
*/
await gapi.client.compute.instances.addNetworkInterface({ instance: "instance", project: "project", zone: "zone",  });

/*
Adds existing resource policies to an instance. You can only add one
policy right now which will be applied to this instance for scheduling live
migrations.
*/
await gapi.client.compute.instances.addResourcePolicies({ instance: "instance", project: "project", zone: "zone",  });

/*
Retrieves an aggregated list of all of the instances in your project
across all regions and zones.

The performance of this method degrades when a filter is specified on a
project that has a very large number of instances.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.instances.aggregatedList({ project: "project",  });

/*
Attaches an existing Disk resource to an instance. You must first
create the disk before you can attach it. It is not possible to create
and attach a disk at the same time. For more information, readAdding a
persistent disk to your instance.
*/
await gapi.client.compute.instances.attachDisk({ instance: "instance", project: "project", zone: "zone",  });

/*
Creates multiple instances. Count specifies the number of instances to
create. For more information, seeAbout bulk
creation of VMs.
*/
await gapi.client.compute.instances.bulkInsert({ project: "project", zone: "zone",  });

/*
Deletes the specified Instance resource. For more information, seeDeleting
an instance.
*/
await gapi.client.compute.instances.delete({ instance: "instance", project: "project", zone: "zone",  });

/*
Deletes an access config from an instance's network interface.
*/
await gapi.client.compute.instances.deleteAccessConfig({ accessConfig: "accessConfig", instance: "instance", networkInterface: "networkInterface", project: "project", zone: "zone",  });

/*
Deletes one dynamic network interface from an active instance.
InstancesDeleteNetworkInterfaceRequest indicates:
- instance from which to delete, using project+zone+resource_id fields;
- dynamic network interface to be deleted, using network_interface_name
field;
*/
await gapi.client.compute.instances.deleteNetworkInterface({ instance: "instance", networkInterfaceName: "networkInterfaceName", project: "project", zone: "zone",  });

/*
Detaches a disk from an instance. To prevent issues on subsequent reboots
of the instance, you must remove or comment out the disk's entry from
the `/etc/fstab` file, if one exists, after detaching the disk.
*/
await gapi.client.compute.instances.detachDisk({ deviceName: "deviceName", instance: "instance", project: "project", zone: "zone",  });

/*
Returns the specified Instance resource.
*/
await gapi.client.compute.instances.get({ instance: "instance", project: "project", zone: "zone",  });

/*
Returns effective firewalls applied to an interface of the instance.
*/
await gapi.client.compute.instances.getEffectiveFirewalls({ instance: "instance", networkInterface: "networkInterface", project: "project", zone: "zone",  });

/*
Returns the specified guest attributes entry.
*/
await gapi.client.compute.instances.getGuestAttributes({ instance: "instance", project: "project", zone: "zone",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.instances.getIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Gets partner metadata of the specified instance and namespaces.
*/
await gapi.client.compute.instances.getPartnerMetadata({ instance: "instance", project: "project", zone: "zone",  });

/*
Returns the screenshot from the specified instance.
*/
await gapi.client.compute.instances.getScreenshot({ instance: "instance", project: "project", zone: "zone",  });

/*
Returns the last 1 MB of serial port output from the specified instance.
*/
await gapi.client.compute.instances.getSerialPortOutput({ instance: "instance", project: "project", zone: "zone",  });

/*
Returns the Shielded Instance Identity of an instance
*/
await gapi.client.compute.instances.getShieldedInstanceIdentity({ instance: "instance", project: "project", zone: "zone",  });

/*
Returns the Shielded VM Identity of an instance
*/
await gapi.client.compute.instances.getShieldedVmIdentity({ instance: "instance", project: "project", zone: "zone",  });

/*
Retrieves details of a specific VM extension state.
This is a read-only API.
*/
await gapi.client.compute.instances.getVmExtensionState({ extensionName: "extensionName", instance: "instance", project: "project", zone: "zone",  });

/*
Creates an instance resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.instances.insert({ project: "project", zone: "zone",  });

/*
Retrieves the list of instances contained within
the specified zone.
*/
await gapi.client.compute.instances.list({ project: "project", zone: "zone",  });

/*
Retrieves a list of resources that refer to the VM instance specified in
the request. For example, if the VM instance is part of a managed or
unmanaged instance group, the referrers list includes the instance group.
For more information, readViewing
referrers to VM instances.
*/
await gapi.client.compute.instances.listReferrers({ instance: "instance", project: "project", zone: "zone",  });

/*
Lists all VM extensions states for a specific instance.
This is a read-only API.
*/
await gapi.client.compute.instances.listVmExtensionStates({ instance: "instance", project: "project", zone: "zone",  });

/*
Patches partner metadata of the specified instance.
*/
await gapi.client.compute.instances.patchPartnerMetadata({ instance: "instance", project: "project", zone: "zone",  });

/*
Perform a manual maintenance on the instance.
*/
await gapi.client.compute.instances.performMaintenance({ instance: "instance", project: "project", zone: "zone",  });

/*
Removes resource policies from an instance.
*/
await gapi.client.compute.instances.removeResourcePolicies({ instance: "instance", project: "project", zone: "zone",  });

/*
Mark the host as faulty and try to restart the instance on a new host.
*/
await gapi.client.compute.instances.reportHostAsFaulty({ instance: "instance", project: "project", zone: "zone",  });

/*
Performs a reset on the instance. This is a hard reset. The VM
does not do a graceful shutdown. For more information, seeResetting
an instance.
*/
await gapi.client.compute.instances.reset({ instance: "instance", project: "project", zone: "zone",  });

/*
Resumes an instance that was suspended using theinstances().suspend
method.
*/
await gapi.client.compute.instances.resume({ instance: "instance", project: "project", zone: "zone",  });

/*
Sends diagnostic interrupt to the instance.
*/
await gapi.client.compute.instances.sendDiagnosticInterrupt({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets deletion protection on the instance.
*/
await gapi.client.compute.instances.setDeletionProtection({ project: "project", resource: "resource", zone: "zone",  });

/*
Sets the auto-delete flag for a disk attached to an instance.
*/
await gapi.client.compute.instances.setDiskAutoDelete({ autoDelete: , deviceName: "deviceName", instance: "instance", project: "project", zone: "zone",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.instances.setIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Sets labels on an instance.  To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.instances.setLabels({ instance: "instance", project: "project", zone: "zone",  });

/*
Changes the number and/or type of accelerator for a stopped instance to the
values specified in the request.
*/
await gapi.client.compute.instances.setMachineResources({ instance: "instance", project: "project", zone: "zone",  });

/*
Changes the machine type for a stopped instance to the machine
type specified in the request.
*/
await gapi.client.compute.instances.setMachineType({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets metadata for the specified instance to the data included
in the request.
*/
await gapi.client.compute.instances.setMetadata({ instance: "instance", project: "project", zone: "zone",  });

/*
Changes the minimum CPU platform that this instance should use.
This method can only
be called on a stopped instance. For more information, readSpecifying a
Minimum CPU Platform.
*/
await gapi.client.compute.instances.setMinCpuPlatform({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets name of an instance.
*/
await gapi.client.compute.instances.setName({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets an instance's scheduling options. You can only call this method on astopped instance,
that is, a VM instance that is in a `TERMINATED` state. SeeInstance Life
Cycle for more information on the possible instance states.
For more information about setting scheduling options for a VM, seeSet
VM host maintenance policy.
*/
await gapi.client.compute.instances.setScheduling({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets the Google Cloud Armor security policy for the specified instance.
For more information, seeGoogle
Cloud Armor Overview
*/
await gapi.client.compute.instances.setSecurityPolicy({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets the service account on the instance. For more information,
readChanging
the service account and access scopes for an instance.
*/
await gapi.client.compute.instances.setServiceAccount({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets the Shielded Instance integrity policy for an instance. You can
only use this method on a running instance. This method
supports PATCH semantics and uses the JSON merge
patch format and processing rules.
*/
await gapi.client.compute.instances.setShieldedInstanceIntegrityPolicy({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets the Shielded VM integrity policy for a VM instance. You can
only use this method on a running VM instance. This method
supports PATCH semantics and uses the JSON merge
patch format and processing rules.
*/
await gapi.client.compute.instances.setShieldedVmIntegrityPolicy({ instance: "instance", project: "project", zone: "zone",  });

/*
Sets network tags
for the specified instance to the data included in the request.
*/
await gapi.client.compute.instances.setTags({ instance: "instance", project: "project", zone: "zone",  });

/*
Simulates a host maintenance event on a VM. For more information, see
Simulate a host maintenance event.
*/
await gapi.client.compute.instances.simulateMaintenanceEvent({ instance: "instance", project: "project", zone: "zone",  });

/*
Starts an instance that was stopped using theinstances().stop
method. For more information, seeRestart an
instance.
*/
await gapi.client.compute.instances.start({ instance: "instance", project: "project", zone: "zone",  });

/*
Starts an instance that was stopped using theinstances().stop
method. For more information, seeRestart an
instance.
*/
await gapi.client.compute.instances.startWithEncryptionKey({ instance: "instance", project: "project", zone: "zone",  });

/*
Stops a running instance, shutting it down cleanly, and allows
you to restart the instance at a later time. Stopped instances do not incur
VM usage charges while they are stopped. However, resources that the VM is
using, such as persistent disks and static IP addresses, will continue to
be charged until they are deleted. For more information, seeStopping
an instance.
*/
await gapi.client.compute.instances.stop({ instance: "instance", project: "project", zone: "zone",  });

/*
This method suspends a running instance, saving its state to persistent
storage, and allows you to resume the instance at a later time. Suspended
instances have no compute costs (cores or RAM), and incur only storage
charges for the saved VM memory and localSSD data. Any charged resources
the virtual machine was using, such as persistent disks and static IP
addresses, will continue to be charged while the instance is suspended.
For more information, see
Suspending and resuming an instance.
*/
await gapi.client.compute.instances.suspend({ instance: "instance", project: "project", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.instances.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Updates an instance only if the necessary resources are available. This
method can update only a specific set of instance properties. See
Updating a running instance for a list of updatable instance
properties.
*/
await gapi.client.compute.instances.update({ instance: "instance", project: "project", zone: "zone",  });

/*
Updates the specified access config from an instance's network interface
with the data included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.instances.updateAccessConfig({ instance: "instance", networkInterface: "networkInterface", project: "project", zone: "zone",  });

/*
Updates the Display config for a VM instance. You can
only use this method on a stopped VM instance. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.instances.updateDisplayDevice({ instance: "instance", project: "project", zone: "zone",  });

/*
Updates an instance's network interface. This method can only update an
interface's alias IP range and attached network. See Modifying
alias IP ranges for an existing instance for instructions on
changing alias IP ranges. See Migrating
a VM between networks for instructions on migrating an interface.
This method follows PATCH semantics.
*/
await gapi.client.compute.instances.updateNetworkInterface({ instance: "instance", networkInterface: "networkInterface", project: "project", zone: "zone",  });

/*
Updates the Shielded Instance config for an instance. You can
only use this method on a stopped instance. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.instances.updateShieldedInstanceConfig({ instance: "instance", project: "project", zone: "zone",  });

/*
Updates the Shielded VM config for a VM instance. You can
only use this method on a stopped VM instance. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.instances.updateShieldedVmConfig({ instance: "instance", project: "project", zone: "zone",  });

/*
Get Instance settings.
*/
await gapi.client.compute.instanceSettings.get({ project: "project", zone: "zone",  });

/*
Patch Instance settings
*/
await gapi.client.compute.instanceSettings.patch({ project: "project", zone: "zone",  });

/*
Retrieves the list of all InstanceTemplates resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.instanceTemplates.aggregatedList({ project: "project",  });

/*
Deletes the specified instance template. Deleting an instance template is
permanent and cannot be undone. It is not possible to delete templates
that are already in use by a managed instance group.
*/
await gapi.client.compute.instanceTemplates.delete({ instanceTemplate: "instanceTemplate", project: "project",  });

/*
Returns the specified instance template.
*/
await gapi.client.compute.instanceTemplates.get({ instanceTemplate: "instanceTemplate", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.instanceTemplates.getIamPolicy({ project: "project", resource: "resource",  });

/*
Creates an instance template in the specified project using the
data that is included in the request. If you are creating a new template to
update an existing instance group, your new instance template must use the
same network or, if applicable, the same subnetwork as the original
template.
*/
await gapi.client.compute.instanceTemplates.insert({ project: "project",  });

/*
Retrieves a list of instance templates that are contained within
the specified project.
*/
await gapi.client.compute.instanceTemplates.list({ project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.instanceTemplates.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.instanceTemplates.testIamPermissions({ project: "project", resource: "resource",  });

/*
deletes a Zonal InstantSnapshotGroup resource
*/
await gapi.client.compute.instantSnapshotGroups.delete({ instantSnapshotGroup: "instantSnapshotGroup", project: "project", zone: "zone",  });

/*
returns the specified InstantSnapshotGroup resource in the specified zone.
*/
await gapi.client.compute.instantSnapshotGroups.get({ instantSnapshotGroup: "instantSnapshotGroup", project: "project", zone: "zone",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.instantSnapshotGroups.getIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
inserts a Zonal InstantSnapshotGroup resource
*/
await gapi.client.compute.instantSnapshotGroups.insert({ project: "project", zone: "zone",  });

/*
retrieves the list of InstantSnapshotGroup resources contained within
the specified zone.
*/
await gapi.client.compute.instantSnapshotGroups.list({ project: "project", zone: "zone",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.instantSnapshotGroups.setIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.instantSnapshotGroups.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Retrieves an aggregated list of instantSnapshots.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.instantSnapshots.aggregatedList({ project: "project",  });

/*
Deletes the specified InstantSnapshot resource. Keep in mind that deleting
a single instantSnapshot might not necessarily delete all the data on that
instantSnapshot. If any data on the instantSnapshot that is marked for
deletion is needed for subsequent instantSnapshots, the data will be moved
to the next corresponding instantSnapshot.

For more information, seeDeleting
instantSnapshots.
*/
await gapi.client.compute.instantSnapshots.delete({ instantSnapshot: "instantSnapshot", project: "project", zone: "zone",  });

/*
Returns the specified InstantSnapshot resource in the specified zone.
*/
await gapi.client.compute.instantSnapshots.get({ instantSnapshot: "instantSnapshot", project: "project", zone: "zone",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.instantSnapshots.getIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Creates an instant snapshot in the specified zone.
*/
await gapi.client.compute.instantSnapshots.insert({ project: "project", zone: "zone",  });

/*
Retrieves the list of InstantSnapshot resources contained within
the specified zone.
*/
await gapi.client.compute.instantSnapshots.list({ project: "project", zone: "zone",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.instantSnapshots.setIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Sets the labels on a instantSnapshot in the given zone. To learn more about
labels, read the Labeling
Resources documentation.
*/
await gapi.client.compute.instantSnapshots.setLabels({ project: "project", resource: "resource", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.instantSnapshots.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Create Interconnect Attachments with redundancy by creating them in a
specified interconnect attachment group.
*/
await gapi.client.compute.interconnectAttachmentGroups.createMembers({ interconnectAttachmentGroup: "interconnectAttachmentGroup", project: "project",  });

/*
Deletes the specified InterconnectAttachmentGroup in the given scope
*/
await gapi.client.compute.interconnectAttachmentGroups.delete({ interconnectAttachmentGroup: "interconnectAttachmentGroup", project: "project",  });

/*
Returns the specified InterconnectAttachmentGroup resource in the given
scope.
*/
await gapi.client.compute.interconnectAttachmentGroups.get({ interconnectAttachmentGroup: "interconnectAttachmentGroup", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.interconnectAttachmentGroups.getIamPolicy({ project: "project", resource: "resource",  });

/*
Returns the InterconnectAttachmentStatuses for the specified
InterconnectAttachmentGroup resource.
*/
await gapi.client.compute.interconnectAttachmentGroups.getOperationalStatus({ interconnectAttachmentGroup: "interconnectAttachmentGroup", project: "project",  });

/*
Creates a InterconnectAttachmentGroup in the specified project in the given
scope using the parameters that are included in the request.
*/
await gapi.client.compute.interconnectAttachmentGroups.insert({ project: "project",  });

/*
Lists the InterconnectAttachmentGroups for a project in the given scope.
*/
await gapi.client.compute.interconnectAttachmentGroups.list({ project: "project",  });

/*
Patches the specified InterconnectAttachmentGroup resource with the data
included in the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.interconnectAttachmentGroups.patch({ interconnectAttachmentGroup: "interconnectAttachmentGroup", project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.interconnectAttachmentGroups.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.interconnectAttachmentGroups.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves an aggregated list of interconnect attachments.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.interconnectAttachments.aggregatedList({ project: "project",  });

/*
Deletes the specified interconnect attachment.
*/
await gapi.client.compute.interconnectAttachments.delete({ interconnectAttachment: "interconnectAttachment", project: "project", region: "region",  });

/*
Returns the specified interconnect attachment.
*/
await gapi.client.compute.interconnectAttachments.get({ interconnectAttachment: "interconnectAttachment", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.interconnectAttachments.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates an InterconnectAttachment in the specified project using the data
included in the request.
*/
await gapi.client.compute.interconnectAttachments.insert({ project: "project", region: "region",  });

/*
Retrieves the list of interconnect attachments contained within
the specified region.
*/
await gapi.client.compute.interconnectAttachments.list({ project: "project", region: "region",  });

/*
Updates the specified interconnect attachment with the data included in the
request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.interconnectAttachments.patch({ interconnectAttachment: "interconnectAttachment", project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.interconnectAttachments.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Sets the labels on an InterconnectAttachment. To learn more about labels,
read the Labeling
Resources documentation.
*/
await gapi.client.compute.interconnectAttachments.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.interconnectAttachments.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Create Interconnects with redundancy by creating them in a specified
interconnect group.
*/
await gapi.client.compute.interconnectGroups.createMembers({ interconnectGroup: "interconnectGroup", project: "project",  });

/*
Deletes the specified InterconnectGroup in the given scope
*/
await gapi.client.compute.interconnectGroups.delete({ interconnectGroup: "interconnectGroup", project: "project",  });

/*
Returns the specified InterconnectGroup resource in the given scope.
*/
await gapi.client.compute.interconnectGroups.get({ interconnectGroup: "interconnectGroup", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.interconnectGroups.getIamPolicy({ project: "project", resource: "resource",  });

/*
Returns the interconnectStatuses for the specified
InterconnectGroup.
*/
await gapi.client.compute.interconnectGroups.getOperationalStatus({ interconnectGroup: "interconnectGroup", project: "project",  });

/*
Creates a InterconnectGroup in the specified project in the given scope
using the parameters that are included in the request.
*/
await gapi.client.compute.interconnectGroups.insert({ project: "project",  });

/*
Lists the InterconnectGroups for a project in the given scope.
*/
await gapi.client.compute.interconnectGroups.list({ project: "project",  });

/*
Patches the specified InterconnectGroup resource with the data included in
the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.interconnectGroups.patch({ interconnectGroup: "interconnectGroup", project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.interconnectGroups.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.interconnectGroups.testIamPermissions({ project: "project", resource: "resource",  });

/*
Returns the details for the specified interconnect location. Gets a list of
available interconnect locations by making a list() request.
*/
await gapi.client.compute.interconnectLocations.get({ interconnectLocation: "interconnectLocation", project: "project",  });

/*
Retrieves the list of interconnect locations available to the specified
project.
*/
await gapi.client.compute.interconnectLocations.list({ project: "project",  });

/*
Returns the details for the specified interconnect remote location. Gets a
list of available interconnect remote locations by making alist() request.
*/
await gapi.client.compute.interconnectRemoteLocations.get({ interconnectRemoteLocation: "interconnectRemoteLocation", project: "project",  });

/*
Retrieves the list of interconnect remote locations available to the
specified project.
*/
await gapi.client.compute.interconnectRemoteLocations.list({ project: "project",  });

/*
Deletes the specified Interconnect.
*/
await gapi.client.compute.interconnects.delete({ interconnect: "interconnect", project: "project",  });

/*
Returns the specified Interconnect. Get a list of available Interconnects
by making a list() request.
*/
await gapi.client.compute.interconnects.get({ interconnect: "interconnect", project: "project",  });

/*
Returns the interconnectDiagnostics for the specified
Interconnect.

In the event of a
global outage, do not use this API to make decisions about where to
redirect your network traffic.

Unlike a VLAN attachment, which is regional, a Cloud Interconnect
connection is a global resource. A global outage can prevent this
API from functioning properly.
*/
await gapi.client.compute.interconnects.getDiagnostics({ interconnect: "interconnect", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.interconnects.getIamPolicy({ project: "project", resource: "resource",  });

/*
Returns the interconnectMacsecConfig for the specified
Interconnect.
*/
await gapi.client.compute.interconnects.getMacsecConfig({ interconnect: "interconnect", project: "project",  });

/*
Creates an Interconnect in the specified project using
the data included in the request.
*/
await gapi.client.compute.interconnects.insert({ project: "project",  });

/*
Retrieves the list of Interconnects available to the specified project.
*/
await gapi.client.compute.interconnects.list({ project: "project",  });

/*
Updates the specified Interconnect with the data included in the request.
This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.interconnects.patch({ interconnect: "interconnect", project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.interconnects.setIamPolicy({ project: "project", resource: "resource",  });

/*
Sets the labels on an Interconnect. To learn more about labels,
read the Labeling
Resources documentation.
*/
await gapi.client.compute.interconnects.setLabels({ project: "project", resource: "resource",  });

/*
Sets name of an interconnect.
*/
await gapi.client.compute.interconnects.setName({ interconnect: "interconnect", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.interconnects.testIamPermissions({ project: "project", resource: "resource",  });

/*
Return a specified license code. License codes are mirrored across
all projects that have permissions to read the License Code.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenseCodes.get({ licenseCode: "licenseCode", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenseCodes.getIamPolicy({ project: "project", resource: "resource",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenseCodes.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenseCodes.testIamPermissions({ project: "project", resource: "resource",  });

/*
Deletes the specified license.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.delete({ license: "license", project: "project",  });

/*
Returns the specified License resource.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.get({ license: "license", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.getIamPolicy({ project: "project", resource: "resource",  });

/*
Create a License resource in the specified project.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.insert({ project: "project",  });

/*
Retrieves the list of licenses
available in the specified project. This method does not
get any licenses that belong to other projects, including licenses attached
to publicly-available images, like Debian 9. If you want to get a list of
publicly-available licenses, use this method to make a request to the
respective image project, such as debian-cloud orwindows-cloud.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.list({ project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates a License resource in the specified project.
 *Caution* This resource is intended
for use only by third-party partners who are creatingCloud Marketplace
images.
*/
await gapi.client.compute.licenses.update({ license: "license", project: "project",  });

/*
Deletes the specified machine image. Deleting a machine image is permanent
and cannot be undone.
*/
await gapi.client.compute.machineImages.delete({ machineImage: "machineImage", project: "project",  });

/*
Returns the specified machine image.
*/
await gapi.client.compute.machineImages.get({ machineImage: "machineImage", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.machineImages.getIamPolicy({ project: "project", resource: "resource",  });

/*
Creates a machine image in the specified project using the
data that is included in the request. If you are creating a new machine
image to update an existing instance, your new machine image should use the
same network or, if applicable, the same subnetwork as the original
instance.
*/
await gapi.client.compute.machineImages.insert({ project: "project",  });

/*
Retrieves a list of machine images that are contained within
the specified project.
*/
await gapi.client.compute.machineImages.list({ project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.machineImages.setIamPolicy({ project: "project", resource: "resource",  });

/*
Sets the labels on a machine image. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.machineImages.setLabels({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.machineImages.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves an aggregated list of machine types.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.machineTypes.aggregatedList({ project: "project",  });

/*
Returns the specified machine type.
*/
await gapi.client.compute.machineTypes.get({ machineType: "machineType", project: "project", zone: "zone",  });

/*
Retrieves a list of machine types available to the specified
project.
*/
await gapi.client.compute.machineTypes.list({ project: "project", zone: "zone",  });

/*
Gets the details for the specified managed ruleset name.
*/
await gapi.client.compute.managedRulesets.get({ managedRuleset: "managedRuleset", project: "project",  });

/*
Retrieves the list of all the managed rulesets available.
*/
await gapi.client.compute.managedRulesets.list({ project: "project",  });

/*
Retrieves the list of all NetworkAttachment resources,
regional and global, available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.networkAttachments.aggregatedList({ project: "project",  });

/*
Deletes the specified NetworkAttachment in the given scope
*/
await gapi.client.compute.networkAttachments.delete({ networkAttachment: "networkAttachment", project: "project", region: "region",  });

/*
Returns the specified NetworkAttachment resource in the given scope.
*/
await gapi.client.compute.networkAttachments.get({ networkAttachment: "networkAttachment", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.networkAttachments.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a NetworkAttachment in the specified project in the given scope
using the parameters that are included in the request.
*/
await gapi.client.compute.networkAttachments.insert({ project: "project", region: "region",  });

/*
Lists the NetworkAttachments for a project in the given scope.
*/
await gapi.client.compute.networkAttachments.list({ project: "project", region: "region",  });

/*
Patches the specified NetworkAttachment resource with the data included in
the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.networkAttachments.patch({ networkAttachment: "networkAttachment", project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.networkAttachments.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.networkAttachments.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves the list of all NetworkEdgeSecurityService resources available to
the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.networkEdgeSecurityServices.aggregatedList({ project: "project",  });

/*
Deletes the specified service.
*/
await gapi.client.compute.networkEdgeSecurityServices.delete({ networkEdgeSecurityService: "networkEdgeSecurityService", project: "project", region: "region",  });

/*
Gets a specified NetworkEdgeSecurityService.
*/
await gapi.client.compute.networkEdgeSecurityServices.get({ networkEdgeSecurityService: "networkEdgeSecurityService", project: "project", region: "region",  });

/*
Creates a new service in the specified project using the data included in
the request.
*/
await gapi.client.compute.networkEdgeSecurityServices.insert({ project: "project", region: "region",  });

/*
Patches the specified policy with the data included in the request.
*/
await gapi.client.compute.networkEdgeSecurityServices.patch({ networkEdgeSecurityService: "networkEdgeSecurityService", project: "project", region: "region",  });

/*
Retrieves the list of network endpoint groups and sorts them by zone.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.networkEndpointGroups.aggregatedList({ project: "project",  });

/*
Attach a list of network endpoints to the specified network endpoint group.
*/
await gapi.client.compute.networkEndpointGroups.attachNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project", zone: "zone",  });

/*
Deletes the specified network endpoint group. The network endpoints in the
NEG and the VM instances they belong to are not terminated when the NEG is
deleted. Note that the NEG cannot be deleted if there are backend services
referencing it.
*/
await gapi.client.compute.networkEndpointGroups.delete({ networkEndpointGroup: "networkEndpointGroup", project: "project", zone: "zone",  });

/*
Detach a list of network endpoints from the specified network endpoint
group.
*/
await gapi.client.compute.networkEndpointGroups.detachNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project", zone: "zone",  });

/*
Returns the specified network endpoint group.
*/
await gapi.client.compute.networkEndpointGroups.get({ networkEndpointGroup: "networkEndpointGroup", project: "project", zone: "zone",  });

/*
Creates a network endpoint group in the specified project using the
parameters that are included in the request.

Note: Use the following APIs to manage network endpoint groups:

   -
   To manage NEGs with zonal scope (such as zonal NEGs, hybrid connectivity
   NEGs): zonal
   API
   -
   To manage NEGs with regional scope (such as regional internet NEGs,
   serverless NEGs, Private Service Connect NEGs): regional
   API
   -
   To manage NEGs with global scope (such as global internet NEGs):global
   API
*/
await gapi.client.compute.networkEndpointGroups.insert({ project: "project", zone: "zone",  });

/*
Retrieves the list of network endpoint groups that are located in the
specified project and zone.
*/
await gapi.client.compute.networkEndpointGroups.list({ project: "project", zone: "zone",  });

/*
Lists the network endpoints in the specified network endpoint group.
*/
await gapi.client.compute.networkEndpointGroups.listNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.networkEndpointGroups.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Inserts an association for the specified firewall policy.
*/
await gapi.client.compute.networkFirewallPolicies.addAssociation({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Inserts a packet mirroring rule into a firewall policy.
*/
await gapi.client.compute.networkFirewallPolicies.addPacketMirroringRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Inserts a rule into a firewall policy.
*/
await gapi.client.compute.networkFirewallPolicies.addRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Retrieves an aggregated list of network firewall policies, listing network
firewall policies from all applicable scopes (global and regional) and
grouping the results per scope.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.networkFirewallPolicies.aggregatedList({ project: "project",  });

/*
Copies rules to the specified firewall policy.
*/
await gapi.client.compute.networkFirewallPolicies.cloneRules({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Deletes the specified policy.
*/
await gapi.client.compute.networkFirewallPolicies.delete({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Returns the specified network firewall policy.
*/
await gapi.client.compute.networkFirewallPolicies.get({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Gets an association with the specified name.
*/
await gapi.client.compute.networkFirewallPolicies.getAssociation({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.networkFirewallPolicies.getIamPolicy({ project: "project", resource: "resource",  });

/*
Gets a packet mirroring rule of the specified priority.
*/
await gapi.client.compute.networkFirewallPolicies.getPacketMirroringRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Gets a rule of the specified priority.
*/
await gapi.client.compute.networkFirewallPolicies.getRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Creates a new policy in the specified project using the data included in
the request.
*/
await gapi.client.compute.networkFirewallPolicies.insert({ project: "project",  });

/*
Lists all the policies that have been configured for the specified project.
*/
await gapi.client.compute.networkFirewallPolicies.list({ project: "project",  });

/*
Patches the specified policy with the data included in the request.
*/
await gapi.client.compute.networkFirewallPolicies.patch({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Updates an association for the specified network firewall policy.
*/
await gapi.client.compute.networkFirewallPolicies.patchAssociation({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Patches a packet mirroring rule of the specified priority.
*/
await gapi.client.compute.networkFirewallPolicies.patchPacketMirroringRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Patches a rule of the specified priority.
*/
await gapi.client.compute.networkFirewallPolicies.patchRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Removes an association for the specified firewall policy.
*/
await gapi.client.compute.networkFirewallPolicies.removeAssociation({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Deletes a packet mirroring rule of the specified priority.
*/
await gapi.client.compute.networkFirewallPolicies.removePacketMirroringRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Deletes a rule of the specified priority.
*/
await gapi.client.compute.networkFirewallPolicies.removeRule({ firewallPolicy: "firewallPolicy", project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.networkFirewallPolicies.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.networkFirewallPolicies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Returns the specified network profile.
*/
await gapi.client.compute.networkProfiles.get({ networkProfile: "networkProfile", project: "project",  });

/*
Retrieves a list of network profiles available to the specified
project.
*/
await gapi.client.compute.networkProfiles.list({ project: "project",  });

/*
Adds a peering to the specified network.
*/
await gapi.client.compute.networks.addPeering({ network: "network", project: "project",  });

/*
Cancel requests to remove a peering from the specified network. Applicable
only for PeeringConnection with update_strategy=CONSENSUS.  Cancels a
request to remove a peering from the specified network.
*/
await gapi.client.compute.networks.cancelRequestRemovePeering({ network: "network", project: "project",  });

/*
Deletes the specified network.
*/
await gapi.client.compute.networks.delete({ network: "network", project: "project",  });

/*
Returns the specified network.
*/
await gapi.client.compute.networks.get({ network: "network", project: "project",  });

/*
Returns the effective firewalls on a given network.
*/
await gapi.client.compute.networks.getEffectiveFirewalls({ network: "network", project: "project",  });

/*
Creates a network in the specified project using the data included
in the request.
*/
await gapi.client.compute.networks.insert({ project: "project",  });

/*
Retrieves the list of networks available to the specified project.
*/
await gapi.client.compute.networks.list({ project: "project",  });

/*
Lists the internal IP addresses in the specified network.
*/
await gapi.client.compute.networks.listIpAddresses({ network: "network", project: "project",  });

/*
Lists the internal IP owners in the specified network.
*/
await gapi.client.compute.networks.listIpOwners({ network: "network", project: "project",  });

/*
Lists the peering routes exchanged over peering connection.
*/
await gapi.client.compute.networks.listPeeringRoutes({ network: "network", project: "project",  });

/*
Patches the specified network with the data included in the request.
Only routingConfig can be modified.
*/
await gapi.client.compute.networks.patch({ network: "network", project: "project",  });

/*
Removes a peering from the specified network.
*/
await gapi.client.compute.networks.removePeering({ network: "network", project: "project",  });

/*
Requests to remove a peering from the specified network. Applicable only
for PeeringConnection with update_strategy=CONSENSUS.
*/
await gapi.client.compute.networks.requestRemovePeering({ network: "network", project: "project",  });

/*
Switches the network mode from auto subnet mode to custom subnet mode.
*/
await gapi.client.compute.networks.switchToCustomMode({ network: "network", project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.networks.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates the specified network peering with the data included in the
request. You can only modify the NetworkPeering.export_custom_routes field
and the NetworkPeering.import_custom_routes field.
*/
await gapi.client.compute.networks.updatePeering({ network: "network", project: "project",  });

/*
Adds specified number of nodes to the node group.
*/
await gapi.client.compute.nodeGroups.addNodes({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Retrieves an aggregated list of node groups.
Note: use nodeGroups.listNodes for more details about each group.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.nodeGroups.aggregatedList({ project: "project",  });

/*
Deletes the specified NodeGroup resource.
*/
await gapi.client.compute.nodeGroups.delete({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Deletes specified nodes from the node group.
*/
await gapi.client.compute.nodeGroups.deleteNodes({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Returns the specified NodeGroup. Get a list of available NodeGroups
by making a list() request.
Note: the "nodes" field should not be used. Use nodeGroups.listNodes
instead.
*/
await gapi.client.compute.nodeGroups.get({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.nodeGroups.getIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Creates a NodeGroup resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.nodeGroups.insert({ initialNodeCount: 1, project: "project", zone: "zone",  });

/*
Retrieves a list of node groups available to the specified project.
Note: use nodeGroups.listNodes for more details about each group.
*/
await gapi.client.compute.nodeGroups.list({ project: "project", zone: "zone",  });

/*
Lists nodes in the node group.
*/
await gapi.client.compute.nodeGroups.listNodes({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Updates the specified node group.
*/
await gapi.client.compute.nodeGroups.patch({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Perform maintenance on a subset of nodes in the node group.
*/
await gapi.client.compute.nodeGroups.performMaintenance({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.nodeGroups.setIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Updates the node template of the node group.
*/
await gapi.client.compute.nodeGroups.setNodeTemplate({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Simulates maintenance event on specified nodes from the node group.
*/
await gapi.client.compute.nodeGroups.simulateMaintenanceEvent({ nodeGroup: "nodeGroup", project: "project", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.nodeGroups.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Retrieves an aggregated list of node templates.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.nodeTemplates.aggregatedList({ project: "project",  });

/*
Deletes the specified NodeTemplate resource.
*/
await gapi.client.compute.nodeTemplates.delete({ nodeTemplate: "nodeTemplate", project: "project", region: "region",  });

/*
Returns the specified node template.
*/
await gapi.client.compute.nodeTemplates.get({ nodeTemplate: "nodeTemplate", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.nodeTemplates.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a NodeTemplate resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.nodeTemplates.insert({ project: "project", region: "region",  });

/*
Retrieves a list of node templates available to the specified
project.
*/
await gapi.client.compute.nodeTemplates.list({ project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.nodeTemplates.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.nodeTemplates.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves an aggregated list of node types.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.nodeTypes.aggregatedList({ project: "project",  });

/*
Returns the specified node type.
*/
await gapi.client.compute.nodeTypes.get({ nodeType: "nodeType", project: "project", zone: "zone",  });

/*
Retrieves a list of node types available to the specified
project.
*/
await gapi.client.compute.nodeTypes.list({ project: "project", zone: "zone",  });

/*
Retrieves the list of all organization level VM Extension Policy resources
available to the specified organization.

To prevent failure, it's recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.aggregatedList({ organization: "organization",  });

/*
Purge scoped resources (zonal policies) from an organization level global
VM extension policy, and then delete the global VM extension policy. Purge
of the scoped resources is a pre-condition of the global VM extension
policy deletion. The deletion of the global VM extension policy happens
after the purge rollout is done, so it's not a part of the LRO. It's an
automatic process that triggers in the backend.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.delete({ globalVmExtensionPolicy: "globalVmExtensionPolicy", organization: "organization",  });

/*
Gets details of an organization level GlobalVmExtensionPolicy.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.get({ globalVmExtensionPolicy: "globalVmExtensionPolicy", organization: "organization",  });

/*
Retrieves details of a specific VM extension.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.getVmExtension({ extensionName: "extensionName", organization: "organization",  });

/*
Creates a new organization level GlobalVmExtensionPolicy.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.insert({ organization: "organization",  });

/*
Lists organization level GlobalVmExtensionPolicies.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.list({ organization: "organization",  });

/*
Lists all VM extensions within an organization.
This is a read-only API.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.listVmExtensions({ organization: "organization",  });

/*
Updates an organization level GlobalVmExtensionPolicy.
*/
await gapi.client.compute.organizationGlobalVmExtensionPolicies.update({ globalVmExtensionPolicy: "globalVmExtensionPolicy", organization: "organization",  });

/*
Deletes an OrganizationRolloutPlan.
*/
await gapi.client.compute.organizationRolloutPlans.delete({ organization: "organization", rolloutPlan: "rolloutPlan",  });

/*
Gets details of a single organization-scoped RolloutPlan.
*/
await gapi.client.compute.organizationRolloutPlans.get({ organization: "organization", rolloutPlan: "rolloutPlan",  });

/*
Creates a new RolloutPlan in a given organization and location.
*/
await gapi.client.compute.organizationRolloutPlans.insert({ organization: "organization",  });

/*
Lists OrganizationRolloutPlans in a given organization and location.
*/
await gapi.client.compute.organizationRolloutPlans.list({ organization: "organization",  });

/*
Advances a Rollout to the next wave, or completes it if no waves remain.
*/
await gapi.client.compute.organizationRollouts.advance({ organization: "organization", rollout: "rollout",  });

/*
Cancels a Rollout.
*/
await gapi.client.compute.organizationRollouts.cancel({ organization: "organization", rollout: "rollout",  });

/*
Deletes a Rollout.
*/
await gapi.client.compute.organizationRollouts.delete({ organization: "organization", rollout: "rollout",  });

/*
Gets details of a single organization-scoped Rollout.
*/
await gapi.client.compute.organizationRollouts.get({ organization: "organization", rollout: "rollout",  });

/*
Lists Rollouts in a given organization and location.
*/
await gapi.client.compute.organizationRollouts.list({ organization: "organization",  });

/*
Pauses a Rollout.
*/
await gapi.client.compute.organizationRollouts.pause({ organization: "organization", rollout: "rollout",  });

/*
Resumes a Rollout.
*/
await gapi.client.compute.organizationRollouts.resume({ organization: "organization", rollout: "rollout",  });

/*
Inserts an association for the specified security policy.

This has billing implications.  Projects in the hierarchy with effective
hierarchical security policies will be automatically enrolled into Cloud
Armor Enterprise if not already enrolled.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.addAssociation
instead.
*/
await gapi.client.compute.organizationSecurityPolicies.addAssociation({ securityPolicy: "securityPolicy",  });

/*
Inserts a rule into a security policy.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.addRule instead.
*/
await gapi.client.compute.organizationSecurityPolicies.addRule({ securityPolicy: "securityPolicy",  });

/*
Copies rules to the specified security policy.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.cloneRules
instead.
*/
await gapi.client.compute.organizationSecurityPolicies.copyRules({ securityPolicy: "securityPolicy",  });

/*
Deletes the specified policy.

Use this API to remove Cloud Armor policies. Previously, alpha and beta
versions of this API were used to remove firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.delete instead.
*/
await gapi.client.compute.organizationSecurityPolicies.delete({ securityPolicy: "securityPolicy",  });

/*
List all of the ordered rules present in a single specified policy.

Use this API to read Cloud Armor policies. Previously, alpha and beta
versions of this API were used to read firewall policies. This usage is now
disabled for most organizations. Use firewallPolicies.get instead.
*/
await gapi.client.compute.organizationSecurityPolicies.get({ securityPolicy: "securityPolicy",  });

/*
Gets an association with the specified name.

Use this API to read Cloud Armor policies. Previously, alpha and beta
versions of this API were used to read firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.getAssociation
instead.
*/
await gapi.client.compute.organizationSecurityPolicies.getAssociation({ securityPolicy: "securityPolicy",  });

/*
Gets a rule at the specified priority.

Use this API to read Cloud Armor policies. Previously, alpha and beta
versions of this API were used to read firewall policies. This usage is now
disabled for most organizations. Use firewallPolicies.getRule instead.
*/
await gapi.client.compute.organizationSecurityPolicies.getRule({ securityPolicy: "securityPolicy",  });

/*
Creates a new policy in the specified organization using the data included
in the request.

Use this API to add Cloud Armor policies. Previously, alpha and beta
versions of this API were used to add firewall policies. This usage is now
disabled for most organizations. Use firewallPolicies.insert instead.
*/
await gapi.client.compute.organizationSecurityPolicies.insert({  });

/*
List all the policies that have been configured for the specified
organization.

Use this API to read Cloud Armor policies. Previously, alpha and beta
versions of this API were used to read firewall policies. This usage is now
disabled for most organizations. Use firewallPolicies.list instead.
*/
await gapi.client.compute.organizationSecurityPolicies.list({  });

/*
Lists associations of a specified target, i.e., organization or folder.

Use this API to read Cloud Armor policies. Previously, alpha and beta
versions of this API were used to read firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.listAssociations
instead.
*/
await gapi.client.compute.organizationSecurityPolicies.listAssociations({  });

/*
Gets the current list of preconfigured Web Application Firewall (WAF)
expressions.
*/
await gapi.client.compute.organizationSecurityPolicies.listPreconfiguredExpressionSets({  });

/*
Moves the specified security policy.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.move instead.
*/
await gapi.client.compute.organizationSecurityPolicies.move({ securityPolicy: "securityPolicy",  });

/*
Patches the specified policy with the data included in the request.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.patch instead.
*/
await gapi.client.compute.organizationSecurityPolicies.patch({ securityPolicy: "securityPolicy",  });

/*
Patches a rule at the specified priority.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.patchRule
instead.
*/
await gapi.client.compute.organizationSecurityPolicies.patchRule({ securityPolicy: "securityPolicy",  });

/*
Removes an association for the specified security policy.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.removeAssociation
instead.
*/
await gapi.client.compute.organizationSecurityPolicies.removeAssociation({ securityPolicy: "securityPolicy",  });

/*
Deletes a rule at the specified priority.

Use this API to modify Cloud Armor policies. Previously, alpha and beta
versions of this API were used to modify firewall policies. This usage is
now disabled for most organizations. Use firewallPolicies.removeRule
instead.
*/
await gapi.client.compute.organizationSecurityPolicies.removeRule({ securityPolicy: "securityPolicy",  });

/*
Returns the specified SnapshotRecycleBinPolicy.
*/
await gapi.client.compute.organizationSnapshotRecycleBinPolicy.get({ organization: "organization",  });

/*
Patches the SnapshotRecycleBinPolicy.
*/
await gapi.client.compute.organizationSnapshotRecycleBinPolicy.patch({ organization: "organization",  });

/*
Deletes a specified zone VM extension policy within an organization.
*/
await gapi.client.compute.organizationZoneVmExtensionPolicies.delete({ organization: "organization", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves details of a specific zone VM extension policy within an
organization.
*/
await gapi.client.compute.organizationZoneVmExtensionPolicies.get({ organization: "organization", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves details of a specific VM extension within an organization.
*/
await gapi.client.compute.organizationZoneVmExtensionPolicies.getVmExtension({ extensionName: "extensionName", organization: "organization", zone: "zone",  });

/*
Creates a new zone-level VM extension policy within an organization.
*/
await gapi.client.compute.organizationZoneVmExtensionPolicies.insert({ organization: "organization", zone: "zone",  });

/*
Lists all VM extension policies within a specific zone for an organization.
*/
await gapi.client.compute.organizationZoneVmExtensionPolicies.list({ organization: "organization", zone: "zone",  });

/*
Lists all VM extensions within a specific zone for an organization.
This is a read-only API.
*/
await gapi.client.compute.organizationZoneVmExtensionPolicies.listVmExtensions({ organization: "organization", zone: "zone",  });

/*
Modifies an existing zone VM extension policy within an organization.
*/
await gapi.client.compute.organizationZoneVmExtensionPolicies.update({ organization: "organization", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves an aggregated list of packetMirrorings.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.packetMirrorings.aggregatedList({ project: "project",  });

/*
Deletes the specified PacketMirroring resource.
*/
await gapi.client.compute.packetMirrorings.delete({ packetMirroring: "packetMirroring", project: "project", region: "region",  });

/*
Returns the specified PacketMirroring resource.
*/
await gapi.client.compute.packetMirrorings.get({ packetMirroring: "packetMirroring", project: "project", region: "region",  });

/*
Creates a PacketMirroring resource in the specified project and region
using the data included in the request.
*/
await gapi.client.compute.packetMirrorings.insert({ project: "project", region: "region",  });

/*
Retrieves a list of PacketMirroring resources available to the specified
project and region.
*/
await gapi.client.compute.packetMirrorings.list({ project: "project", region: "region",  });

/*
Patches the specified PacketMirroring resource with the data included in
the request. This method supportsPATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.packetMirrorings.patch({ packetMirroring: "packetMirroring", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.packetMirrorings.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Returns the details of the given PreviewFeature.
*/
await gapi.client.compute.previewFeatures.get({ previewFeature: "previewFeature", project: "project",  });

/*
Returns the details of the given PreviewFeature.
*/
await gapi.client.compute.previewFeatures.list({ project: "project",  });

/*
Patches the given PreviewFeature. This method is used to enable or disable
a PreviewFeature.
*/
await gapi.client.compute.previewFeatures.update({ previewFeature: "previewFeature", project: "project",  });

/*
Disable this project as a shared VPC host project.
*/
await gapi.client.compute.projects.disableXpnHost({ project: "project",  });

/*
Disable a service resource (also known as service project) associated with
this host project.
*/
await gapi.client.compute.projects.disableXpnResource({ project: "project",  });

/*
Enable this project as a shared VPC host project.
*/
await gapi.client.compute.projects.enableXpnHost({ project: "project",  });

/*
Enable service resource (a.k.a service project) for a host project, so that
subnets in the host project can be used by instances in the service
project.
*/
await gapi.client.compute.projects.enableXpnResource({ project: "project",  });

/*
Returns the specified Project resource.

To decrease latency for this method, you can optionally omit any unneeded
information from the response by using a field mask. This practice is
especially recommended for unused quota information (the `quotas` field).
To exclude one or more fields, set your request's `fields` query parameter
to only include the fields you need. For example, to only include the `id`
and `selfLink` fields, add the query parameter `?fields=id,selfLink` to
your request.
*/
await gapi.client.compute.projects.get({ project: "project",  });

/*
Gets the shared VPC host project that this project links to. May be empty
if no link exists.
*/
await gapi.client.compute.projects.getXpnHost({ project: "project",  });

/*
Gets service resources (a.k.a service project) associated with this host
project.
*/
await gapi.client.compute.projects.getXpnResources({ project: "project",  });

/*
Lists all shared VPC host projects visible to the user in an organization.
*/
await gapi.client.compute.projects.listXpnHosts({ project: "project",  });

/*
Moves a persistent disk from one zone to another.
*Note*: The moveDisk API will be deprecated on September 29, 2026.

Starting September 29, 2025, you can't use the moveDisk API on new
projects. To move a disk to a different region or zone, follow the steps in
[Change the location of a
disk](https://cloud.google.com/compute/docs/disks/migrate-to-hyperdisk#migrate-to-hd).

Projects that already use the moveDisk API can continue usage until
September 29, 2026.

Starting November 1, 2025, API responses will include a warning message in
the response body about the upcoming deprecation. You can skip the message
to continue using the service without interruption.
*/
await gapi.client.compute.projects.moveDisk({ project: "project",  });

/*
Moves an instance and its attached persistent disks from one zone to
another.
*Note*: Moving VMs or disks by using this method might
 cause unexpected behavior. For more information, see the [known
 issue](/compute/docs/troubleshooting/known-issues#moving_vms_or_disks_using_the_moveinstance_api_or_the_causes_unexpected_behavior).
[Deprecated] This method is deprecated. See [moving instance across
zones](/compute/docs/instances/moving-instance-across-zones) instead.
*/
await gapi.client.compute.projects.moveInstance({ project: "project",  });

/*
Sets the Cloud Armor tier of the project. To set ENTERPRISE or above the
billing account of the project must be subscribed to Cloud Armor
Enterprise. See Subscribing
to Cloud Armor Enterprise for more information.
*/
await gapi.client.compute.projects.setCloudArmorTier({ project: "project",  });

/*
Sets metadata common to all instances within the specified project using
the data included in the request.
*/
await gapi.client.compute.projects.setCommonInstanceMetadata({ project: "project",  });

/*
Sets the default network tier of the project. The default network tier is
used when an address/forwardingRule/instance is created without specifying
the network tier field.
*/
await gapi.client.compute.projects.setDefaultNetworkTier({ project: "project",  });

/*
Sets the default service account of the project. The default service
account is used when a VM instance is created with the service account
email address set to "default".
*/
await gapi.client.compute.projects.setDefaultServiceAccount({ project: "project",  });

/*
Sets the Cloud Armor Managed Protection (CAMP) tier of the project. To set
PLUS or above the billing account of the project must be subscribed to
Managed Protection Plus. See Subscribing
to Managed Protection Plus for more information.
*/
await gapi.client.compute.projects.setManagedProtectionTier({ project: "project",  });

/*
Enables the usage export feature and sets theusage export bucket
where reports are stored. If you provide an empty request body using this
method, the usage export feature will be disabled.
*/
await gapi.client.compute.projects.setUsageExportBucket({ project: "project",  });

/*
Returns the specified global ProjectViews resource, with a regional
context.
This regional API endpoint reads resource metadata from regional
read-only replicas. Because changes are copied to these regional replicas
asynchronously, for real-time resource reads or any write operations
(creating, updating, or deleting resources), use the global
[projects.get](https://cloud.google.com/compute/docs/reference/rest/v1/projects/get)
endpoint.
*/
await gapi.client.compute.projectViews.get({ project: "project", region: "region",  });

/*
Announces the specified PublicAdvertisedPrefix
*/
await gapi.client.compute.publicAdvertisedPrefixes.announce({ project: "project", publicAdvertisedPrefix: "publicAdvertisedPrefix",  });

/*
Deletes the specified PublicAdvertisedPrefix
*/
await gapi.client.compute.publicAdvertisedPrefixes.delete({ project: "project", publicAdvertisedPrefix: "publicAdvertisedPrefix",  });

/*
Returns the specified PublicAdvertisedPrefix resource.
*/
await gapi.client.compute.publicAdvertisedPrefixes.get({ project: "project", publicAdvertisedPrefix: "publicAdvertisedPrefix",  });

/*
Creates a PublicAdvertisedPrefix in the specified project
using the parameters that are included in the request.
*/
await gapi.client.compute.publicAdvertisedPrefixes.insert({ project: "project",  });

/*
Lists the PublicAdvertisedPrefixes for a project.
*/
await gapi.client.compute.publicAdvertisedPrefixes.list({ project: "project",  });

/*
Patches the specified Router resource with the data included in the
request. This method supportsPATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.publicAdvertisedPrefixes.patch({ project: "project", publicAdvertisedPrefix: "publicAdvertisedPrefix",  });

/*
Withdraws the specified PublicAdvertisedPrefix
*/
await gapi.client.compute.publicAdvertisedPrefixes.withdraw({ project: "project", publicAdvertisedPrefix: "publicAdvertisedPrefix",  });

/*
Lists all PublicDelegatedPrefix resources owned by the specific project
across all scopes.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.publicDelegatedPrefixes.aggregatedList({ project: "project",  });

/*
Announces the specified PublicDelegatedPrefix in the given region.
*/
await gapi.client.compute.publicDelegatedPrefixes.announce({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix", region: "region",  });

/*
Deletes the specified PublicDelegatedPrefix in the given region.
*/
await gapi.client.compute.publicDelegatedPrefixes.delete({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix", region: "region",  });

/*
Returns the specified PublicDelegatedPrefix resource in the given region.
*/
await gapi.client.compute.publicDelegatedPrefixes.get({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix", region: "region",  });

/*
Creates a PublicDelegatedPrefix in the specified project in the given
region using the parameters that are included in the request.
*/
await gapi.client.compute.publicDelegatedPrefixes.insert({ project: "project", region: "region",  });

/*
Lists the PublicDelegatedPrefixes for a project in the given region.
*/
await gapi.client.compute.publicDelegatedPrefixes.list({ project: "project", region: "region",  });

/*
Patches the specified PublicDelegatedPrefix resource with the data included
in the request. This method supportsPATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.publicDelegatedPrefixes.patch({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix", region: "region",  });

/*
Withdraws the specified PublicDelegatedPrefix in the given region.
*/
await gapi.client.compute.publicDelegatedPrefixes.withdraw({ project: "project", publicDelegatedPrefix: "publicDelegatedPrefix", region: "region",  });

/*
Retrieves an aggregated list of all of the RecoverableSnapshots in your
project across all regions and global scope.
*/
await gapi.client.compute.recoverableSnapshots.aggregatedList({ project: "project",  });

/*
Deletes the specified RecoverableSnapshot. Deleting a recoverable snapshot
will delete the underlying PD snapshot and is irreversible.
*/
await gapi.client.compute.recoverableSnapshots.delete({ project: "project", recoverableSnapshot: "recoverableSnapshot",  });

/*
Returns the specified RecoverableSnapshot resource.
*/
await gapi.client.compute.recoverableSnapshots.get({ project: "project", recoverableSnapshot: "recoverableSnapshot",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.recoverableSnapshots.getIamPolicy({ project: "project", resource: "resource",  });

/*
Retrieves a list of all of the RecoverableSnapshots in your project.
*/
await gapi.client.compute.recoverableSnapshots.list({ project: "project",  });

/*
Recovers the specified RecoverableSnapshot.
*/
await gapi.client.compute.recoverableSnapshots.recover({ project: "project", recoverableSnapshot: "recoverableSnapshot",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.recoverableSnapshots.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.recoverableSnapshots.testIamPermissions({ project: "project", resource: "resource",  });

/*
Deletes the specified autoscaler.
*/
await gapi.client.compute.regionAutoscalers.delete({ autoscaler: "autoscaler", project: "project", region: "region",  });

/*
Returns the specified autoscaler.
*/
await gapi.client.compute.regionAutoscalers.get({ autoscaler: "autoscaler", project: "project", region: "region",  });

/*
Creates an autoscaler in the specified project using
the data included in the request.
*/
await gapi.client.compute.regionAutoscalers.insert({ project: "project", region: "region",  });

/*
Retrieves a list of autoscalers contained within
the specified region.
*/
await gapi.client.compute.regionAutoscalers.list({ project: "project", region: "region",  });

/*
Updates an autoscaler in the specified project using
the data included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionAutoscalers.patch({ project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionAutoscalers.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Updates an autoscaler in the specified project using
the data included in the request.
*/
await gapi.client.compute.regionAutoscalers.update({ project: "project", region: "region",  });

/*
Deletes the specified regional BackendBucket resource.
*/
await gapi.client.compute.regionBackendBuckets.delete({ backendBucket: "backendBucket", project: "project", region: "region",  });

/*
Returns the specified regional BackendBucket resource.
*/
await gapi.client.compute.regionBackendBuckets.get({ backendBucket: "backendBucket", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionBackendBuckets.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a RegionBackendBucket in the specified project in the given scope
using the parameters that are included in the request.
*/
await gapi.client.compute.regionBackendBuckets.insert({ project: "project", region: "region",  });

/*
Retrieves the list of BackendBucket resources available to the specified
project in the given region.
*/
await gapi.client.compute.regionBackendBuckets.list({ project: "project", region: "region",  });

/*
Retrieves a list of all usable backend buckets in the specified project in
the given region.
*/
await gapi.client.compute.regionBackendBuckets.listUsable({ project: "project", region: "region",  });

/*
Updates the specified  BackendBucket resource with the data included in the
request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionBackendBuckets.patch({ backendBucket: "backendBucket", project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionBackendBuckets.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionBackendBuckets.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified regional BackendService resource.
*/
await gapi.client.compute.regionBackendServices.delete({ backendService: "backendService", project: "project", region: "region",  });

/*
Returns the specified regional BackendService resource.
*/
await gapi.client.compute.regionBackendServices.get({ backendService: "backendService", project: "project", region: "region",  });

/*
Gets the most recent health check results for this
regional BackendService.
*/
await gapi.client.compute.regionBackendServices.getHealth({ backendService: "backendService", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionBackendServices.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a regional BackendService resource in the specified project using
the data included in the request. For more information, see
Backend services overview.
*/
await gapi.client.compute.regionBackendServices.insert({ project: "project", region: "region",  });

/*
Retrieves the list of regional BackendService resources available to the
specified project in the given region.
*/
await gapi.client.compute.regionBackendServices.list({ project: "project", region: "region",  });

/*
Retrieves a list of all usable backend services for Application Load
Balancers and Proxy Network Load Balancers in the specified project in the
given region. Backend services for external and internal passthrough
Network Load Balancers are not included in the response.
*/
await gapi.client.compute.regionBackendServices.listUsable({ project: "project", region: "region",  });

/*
Updates the specified regional BackendService resource with the data
included in the request. For more information, see
Understanding backend services This method
supports PATCH semantics and uses the JSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionBackendServices.patch({ backendService: "backendService", project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionBackendServices.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Sets the Google Cloud Armor security policy for the specified backend
service. For more information, seeGoogle
Cloud Armor Overview
*/
await gapi.client.compute.regionBackendServices.setSecurityPolicy({ backendService: "backendService", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionBackendServices.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Updates the specified regional BackendService resource with the data
included in the request. For more information,
see
Backend services overview.
*/
await gapi.client.compute.regionBackendServices.update({ backendService: "backendService", project: "project", region: "region",  });

/*
Retrieves an aggregated list of commitments by region.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.regionCommitments.aggregatedList({ project: "project",  });

/*
Calculate cancellation fee for the specified commitment.
*/
await gapi.client.compute.regionCommitments.calculateCancellationFee({ commitment: "commitment", project: "project", region: "region",  });

/*
Cancel the specified commitment.
*/
await gapi.client.compute.regionCommitments.cancel({ commitment: "commitment", project: "project", region: "region",  });

/*
Returns the specified commitment resource.
*/
await gapi.client.compute.regionCommitments.get({ commitment: "commitment", project: "project", region: "region",  });

/*
Creates a commitment in the specified project using the data
included in the request.
*/
await gapi.client.compute.regionCommitments.insert({ project: "project", region: "region",  });

/*
Retrieves a list of commitments contained within
the specified region.
*/
await gapi.client.compute.regionCommitments.list({ project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionCommitments.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Updates the specified commitment with the data included in the request.
Update is performed only on selected fields included as part of
update-mask. Only the following fields can be updated: auto_renew and plan.
*/
await gapi.client.compute.regionCommitments.update({ commitment: "commitment", project: "project", region: "region",  });

/*
Transfers GPUs or Local SSD disks between reservations that are attached
to the same commitment.
*/
await gapi.client.compute.regionCommitments.updateReservations({ commitment: "commitment", project: "project", region: "region",  });

/*
Retrieves the list of all CompositeHealthCheck resources (all
regional) available to the specified project.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.regionCompositeHealthChecks.aggregatedList({ project: "project",  });

/*
Deletes the specified CompositeHealthCheck in the given region
*/
await gapi.client.compute.regionCompositeHealthChecks.delete({ compositeHealthCheck: "compositeHealthCheck", project: "project", region: "region",  });

/*
Returns the specified CompositeHealthCheck resource in the given region.
*/
await gapi.client.compute.regionCompositeHealthChecks.get({ compositeHealthCheck: "compositeHealthCheck", project: "project", region: "region",  });

/*
Gets the most recent health check results for this
regional CompositeHealthCheck.
*/
await gapi.client.compute.regionCompositeHealthChecks.getHealth({ compositeHealthCheck: "compositeHealthCheck", project: "project", region: "region",  });

/*
Create a CompositeHealthCheck in the specified project in the given region
using the parameters that are included in the request.
*/
await gapi.client.compute.regionCompositeHealthChecks.insert({ project: "project", region: "region",  });

/*
Lists the CompositeHealthChecks for a project in the given region.
*/
await gapi.client.compute.regionCompositeHealthChecks.list({ project: "project", region: "region",  });

/*
Updates the specified regional CompositeHealthCheck resource
with the data included in the request.  This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionCompositeHealthChecks.patch({ compositeHealthCheck: "compositeHealthCheck", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionCompositeHealthChecks.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Adds existing resource policies to a regional disk. You can only add one
policy which will be applied to this disk for scheduling snapshot
creation.
*/
await gapi.client.compute.regionDisks.addResourcePolicies({ disk: "disk", project: "project", region: "region",  });

/*
Bulk create a set of disks.
*/
await gapi.client.compute.regionDisks.bulkInsert({ project: "project", region: "region",  });

/*
Creates a snapshot of a specified persistent disk. For regular snapshot
creation, consider using snapshots.insert
instead, as that method supports more features, such as creating snapshots
in a project different from the source disk project.
*/
await gapi.client.compute.regionDisks.createSnapshot({ disk: "disk", project: "project", region: "region",  });

/*
Deletes the specified regional persistent disk. Deleting a regional disk
removes all the replicas of its data permanently and is irreversible.
However, deleting a disk does not delete anysnapshots
previously made from the disk. You must separatelydelete
snapshots.
*/
await gapi.client.compute.regionDisks.delete({ disk: "disk", project: "project", region: "region",  });

/*
Returns a specified regional persistent disk.
*/
await gapi.client.compute.regionDisks.get({ disk: "disk", project: "project", region: "region",  });

/*
Gets the status of current async replication for a given device.
*/
await gapi.client.compute.regionDisks.getAsyncReplicationStatus({ disk: "disk", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionDisks.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a persistent regional disk in the specified project using the data
included in the request.
*/
await gapi.client.compute.regionDisks.insert({ project: "project", region: "region",  });

/*
Retrieves the list of persistent disks contained within
the specified region.
*/
await gapi.client.compute.regionDisks.list({ project: "project", region: "region",  });

/*
Removes resource policies from a regional disk.
*/
await gapi.client.compute.regionDisks.removeResourcePolicies({ disk: "disk", project: "project", region: "region",  });

/*
Resizes the specified regional persistent disk.
*/
await gapi.client.compute.regionDisks.resize({ disk: "disk", project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionDisks.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Sets the labels on the target regional disk.
*/
await gapi.client.compute.regionDisks.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Starts asynchronous replication.
Must be invoked on the primary disk.
*/
await gapi.client.compute.regionDisks.startAsyncReplication({ disk: "disk", project: "project", region: "region",  });

/*
Stops asynchronous replication.
Can be invoked either on the primary or on the secondary disk.
*/
await gapi.client.compute.regionDisks.stopAsyncReplication({ disk: "disk", project: "project", region: "region",  });

/*
Stops asynchronous replication for a consistency group of disks.
Can be invoked either in the primary or secondary scope.
*/
await gapi.client.compute.regionDisks.stopGroupAsyncReplication({ project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionDisks.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Update the specified disk with the data included in the request. Update is
performed only on selected fields included as part of update-mask.
*/
await gapi.client.compute.regionDisks.update({ disk: "disk", project: "project", region: "region",  });

/*
Rotates the customer-managed
encryption key to the latest version for the specified persistent disk.
*/
await gapi.client.compute.regionDisks.updateKmsKey({ disk: "disk", project: "project", region: "region",  });

/*
Wait for replication to catch up on the secondary disk.
*/
await gapi.client.compute.regionDisks.waitForReplicationCatchUp({ disk: "disk", project: "project", region: "region",  });

/*
Get Regional Disk Settings.
*/
await gapi.client.compute.regionDiskSettings.get({ project: "project", region: "region",  });

/*
Patch Regional Disk Settings
*/
await gapi.client.compute.regionDiskSettings.patch({ project: "project", region: "region",  });

/*
Returns the specified regional disk type.
*/
await gapi.client.compute.regionDiskTypes.get({ diskType: "diskType", project: "project", region: "region",  });

/*
Retrieves a list of regional disk types available to the specified project.
*/
await gapi.client.compute.regionDiskTypes.list({ project: "project", region: "region",  });

/*
Retrieves the list of all HealthAggregationPolicy resources,
regional and global, available to the specified project.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.regionHealthAggregationPolicies.aggregatedList({ project: "project",  });

/*
Deletes the specified HealthAggregationPolicy in the given region.
*/
await gapi.client.compute.regionHealthAggregationPolicies.delete({ healthAggregationPolicy: "healthAggregationPolicy", project: "project", region: "region",  });

/*
Returns the specified HealthAggregationPolicy resource in the given region.
*/
await gapi.client.compute.regionHealthAggregationPolicies.get({ healthAggregationPolicy: "healthAggregationPolicy", project: "project", region: "region",  });

/*
Create a HealthAggregationPolicy in the specified project in the given
region using the parameters that are included in the request.
*/
await gapi.client.compute.regionHealthAggregationPolicies.insert({ project: "project", region: "region",  });

/*
Lists the HealthAggregationPolicies for a project in the given region.
*/
await gapi.client.compute.regionHealthAggregationPolicies.list({ project: "project", region: "region",  });

/*
Updates the specified regional HealthAggregationPolicy
resource with the data included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionHealthAggregationPolicies.patch({ healthAggregationPolicy: "healthAggregationPolicy", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionHealthAggregationPolicies.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified HealthCheck resource.
*/
await gapi.client.compute.regionHealthChecks.delete({ healthCheck: "healthCheck", project: "project", region: "region",  });

/*
Returns the specified HealthCheck resource.
*/
await gapi.client.compute.regionHealthChecks.get({ healthCheck: "healthCheck", project: "project", region: "region",  });

/*
Creates a HealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.regionHealthChecks.insert({ project: "project", region: "region",  });

/*
Retrieves the list of HealthCheck resources available to the specified
project.
*/
await gapi.client.compute.regionHealthChecks.list({ project: "project", region: "region",  });

/*
Updates a HealthCheck resource in the specified project using the data
included in the request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionHealthChecks.patch({ healthCheck: "healthCheck", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionHealthChecks.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Updates a HealthCheck resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.regionHealthChecks.update({ healthCheck: "healthCheck", project: "project", region: "region",  });

/*
Retrieves the list of all HealthCheckService resources,
regional and global, available to the specified project.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.regionHealthCheckServices.aggregatedList({ project: "project",  });

/*
Deletes the specified regional HealthCheckService.
*/
await gapi.client.compute.regionHealthCheckServices.delete({ healthCheckService: "healthCheckService", project: "project", region: "region",  });

/*
Returns the specified regional HealthCheckService resource.
*/
await gapi.client.compute.regionHealthCheckServices.get({ healthCheckService: "healthCheckService", project: "project", region: "region",  });

/*
Creates a regional HealthCheckService resource in the
specified project and region using the data included in the request.
*/
await gapi.client.compute.regionHealthCheckServices.insert({ project: "project", region: "region",  });

/*
Lists all the HealthCheckService resources that have been
configured for the specified project in the given region.
*/
await gapi.client.compute.regionHealthCheckServices.list({ project: "project", region: "region",  });

/*
Updates the specified regional HealthCheckService resource
with the data included in the request.  This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionHealthCheckServices.patch({ healthCheckService: "healthCheckService", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionHealthCheckServices.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves the list of all HealthSource resources (all
regional) available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.regionHealthSources.aggregatedList({ project: "project",  });

/*
Deletes the specified HealthSource in the given region
*/
await gapi.client.compute.regionHealthSources.delete({ healthSource: "healthSource", project: "project", region: "region",  });

/*
Returns the specified HealthSource resource in the given region.
*/
await gapi.client.compute.regionHealthSources.get({ healthSource: "healthSource", project: "project", region: "region",  });

/*
Gets the most recent health check results for this
regional HealthSource.
*/
await gapi.client.compute.regionHealthSources.getHealth({ healthSource: "healthSource", project: "project", region: "region",  });

/*
Create a HealthSource in the specified project in the given region
using the parameters that are included in the request.
*/
await gapi.client.compute.regionHealthSources.insert({ project: "project", region: "region",  });

/*
Lists the HealthSources for a project in the given region.
*/
await gapi.client.compute.regionHealthSources.list({ project: "project", region: "region",  });

/*
Updates the specified regional HealthSource resource
with the data included in the request.  This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionHealthSources.patch({ healthSource: "healthSource", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionHealthSources.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Cancels the specified resize request.
Cancelled resize request no longer waits for the resources to be
provisioned. Cancel is only possible for requests that are in accepted
state.
*/
await gapi.client.compute.regionInstanceGroupManagerResizeRequests.cancel({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region", resizeRequest: "resizeRequest",  });

/*
Deletes the specified, inactive resize request. Requests that are still
active cannot be deleted. Deleting request does not delete instances that
were provisioned previously.
*/
await gapi.client.compute.regionInstanceGroupManagerResizeRequests.delete({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region", resizeRequest: "resizeRequest",  });

/*
Returns all of the details about the specified resize request.
*/
await gapi.client.compute.regionInstanceGroupManagerResizeRequests.get({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region", resizeRequest: "resizeRequest",  });

/*
Creates a new Resize Request that starts provisioning VMs immediately
or queues VM creation.
*/
await gapi.client.compute.regionInstanceGroupManagerResizeRequests.insert({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Retrieves a list of Resize Requests that are contained in the
managed instance group.
*/
await gapi.client.compute.regionInstanceGroupManagerResizeRequests.list({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified instances to be immediately removed from the managed
instance group. Abandoning an instance does not delete the
instance, but it does remove the instance from any target pools that are
applied by the managed instance group. This method reduces thetargetSize of the managed instance group by the
number of instances that you abandon. This operation is marked asDONE when the action is scheduled even if the instances have
not yet been removed from the group. You must separately verify the
status of the abandoning action with thelistmanagedinstances
method.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.regionInstanceGroupManagers.abandonInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified instances to be adopted to the managed instance
group. Adopting an instance does not change the instance status, but it
adds the instance to any target pools that are applied by the managed
instance group. This method increases the targetSize of the managed
instance group by the number of instances that you adopt. This operation
is marked as DONE when the action is scheduled even if the instances have
not been adopted to the group yet. You must separately verify the status
of the adopting action with the listManagedInstances method.
*/
await gapi.client.compute.regionInstanceGroupManagers.adoptInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Apply updates to selected instances the managed instance group.
*/
await gapi.client.compute.regionInstanceGroupManagers.applyUpdatesToInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Creates instances with per-instance configurations in this regional managed
instance group. Instances are created using the current instance template.
The create instances operation is marked DONE if
the createInstances request is successful. The underlying
actions take additional time. You must separately verify the status of thecreating or actions with the listmanagedinstances
method.
*/
await gapi.client.compute.regionInstanceGroupManagers.createInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Deletes the specified managed instance group and all of the instances
in that group.
*/
await gapi.client.compute.regionInstanceGroupManagers.delete({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified instances in the managed instance group to be
immediately deleted. The instances are also removed from any target
pools of which they were a member. This method reduces thetargetSize of the managed instance group by the number of
instances that you delete.
The deleteInstances operation is marked DONE if
the deleteInstances request is successful. The underlying
actions take additional time. You must separately verify the status of thedeleting action with thelistmanagedinstances
method.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.regionInstanceGroupManagers.deleteInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Deletes selected per-instance configurations for the managed instance
group.
*/
await gapi.client.compute.regionInstanceGroupManagers.deletePerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Returns all of the details about the specified managed instance group.
*/
await gapi.client.compute.regionInstanceGroupManagers.get({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Creates a managed instance group using the information that you specify
in the request. After the group is created, instances in the group are
created using the specified instance template.
This operation is marked as DONE when the group is created
even if the instances in the group have not yet been created. You must
separately verify the status of the individual instances with thelistmanagedinstances
method.

A regional managed instance group can contain up to 2000 instances.
*/
await gapi.client.compute.regionInstanceGroupManagers.insert({ project: "project", region: "region",  });

/*
Retrieves the list of managed instance groups that are contained
within the specified region.
*/
await gapi.client.compute.regionInstanceGroupManagers.list({ project: "project", region: "region",  });

/*
Lists all errors thrown by actions on instances for a given regional
managed instance group. The filter andorderBy query parameters are not supported.
*/
await gapi.client.compute.regionInstanceGroupManagers.listErrors({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Lists the instances in the managed instance group and instances that are
scheduled to be created. The list includes any current actions
that the group has scheduled for its instances. The orderBy
query parameter is not supported.   The `pageToken` query parameter is
supported only if the group's `listManagedInstancesResults` field is set
to `PAGINATED`.
*/
await gapi.client.compute.regionInstanceGroupManagers.listManagedInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Lists all of the per-instance configurations defined for the managed
instance group. The orderBy query parameter is not supported.
*/
await gapi.client.compute.regionInstanceGroupManagers.listPerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Updates a managed instance group using the information that you specify
in the request.
This operation is marked as DONE when the group is patched
even if the instances in the group are still in the process of being
patched. You must separately verify the status of the individual instances
with the listmanagedinstances
method. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.

If you update your group to specify a new template or instance
configuration, it's possible that your intended specification for each VM
in the group is different from the current state of that VM. To learn how
to apply an updated configuration to the VMs in a MIG, seeUpdating instances in
a MIG.
*/
await gapi.client.compute.regionInstanceGroupManagers.patch({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Inserts or patches per-instance configurations for the managed instance
group. perInstanceConfig.name serves as a key used to
distinguish whether to perform insert or patch.
*/
await gapi.client.compute.regionInstanceGroupManagers.patchPerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified VM instances in the managed instance group to be
immediately recreated. Each instance is recreated using the group's current
configuration. This operation is marked as DONE when the flag
is set even if the instances have not yet been recreated. You must
separately verify the status of each instance by checking itscurrentAction field; for more information, see Checking
the status of managed instances.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.regionInstanceGroupManagers.recreateInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Changes the intended size of the managed instance group. If you increase
the size, the group creates new instances using the current instance
template. If you decrease the size, the group deletes one or more
instances.

The resize operation is marked DONE if theresize request is successful. The underlying actions take
additional time. You must separately verify the status of thecreating or deleting actions with thelistmanagedinstances
method.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.
*/
await gapi.client.compute.regionInstanceGroupManagers.resize({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region", size: 1,  });

/*
Resizes the regional managed instance group with advanced configuration
options like disabling creation retries. This is an extended version of theresize method.

If you increase the size, the group creates new instances using the current
instance template. If you decrease the size, the group deletes one or more
instances.

The resize operation is marked DONE if theresize request is successful. The underlying actions take
additional time. You must separately verify the status of thecreating or deleting actions with the get
orlistmanagedinstances
method.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is removed or deleted.
*/
await gapi.client.compute.regionInstanceGroupManagers.resizeAdvanced({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified instances in the managed instance group to be
resumed. This method increases thetargetSize and decreases the targetSuspendedSize
of the managed instance group by the number of instances that you resume.
The resumeInstances operation is marked DONE if
the resumeInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theRESUMING action with thelistmanagedinstances
method.

In this request, you can only specify instances that are suspended. For
example, if an instance was previously suspended using the suspendInstances
method, it can be resumed using the resumeInstances method.

If a health check is attached to the managed instance group, the specified
instances will be verified as healthy after they are resumed.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.regionInstanceGroupManagers.resumeInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Modifies the autohealing policy for the instances in this managed
instance group.
[Deprecated] This method is deprecated. UseregionInstanceGroupManagers.patch instead.
*/
await gapi.client.compute.regionInstanceGroupManagers.setAutoHealingPolicies({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Sets the instance template to use when creating new instances or recreating
instances in this group. Existing instances are not affected.
*/
await gapi.client.compute.regionInstanceGroupManagers.setInstanceTemplate({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Modifies the target pools to which all new instances in this group are
assigned. Existing instances in the group are not affected.
*/
await gapi.client.compute.regionInstanceGroupManagers.setTargetPools({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified instances in the managed instance group to be
started. This method increases thetargetSize and decreases the targetStoppedSize
of the managed instance group by the number of instances that you start.
The startInstances operation is marked DONE if
the startInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theSTARTING action with thelistmanagedinstances
method.

In this request, you can only specify instances that are stopped. For
example, if an instance was previously stopped using the stopInstances
method, it can be started using the startInstances method.

If a health check is attached to the managed instance group, the specified
instances will be verified as healthy after they are started.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.regionInstanceGroupManagers.startInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified instances in the managed instance group to be
immediately stopped. You can only specify instances that are running in
this request. This method reduces thetargetSize and increases the targetStoppedSize
of the managed instance group by the number of instances that you stop.
The stopInstances operation is marked DONE if
the stopInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theSTOPPING action with thelistmanagedinstances
method.

If the standbyPolicy.initialDelaySec field is set, the group
delays stopping the instances until initialDelaySec have
passed from instance.creationTimestamp (that is, when the
instance was created). This delay gives your application time to
set itself up and initialize on the instance. If more thaninitialDelaySec seconds have passed sinceinstance.creationTimestamp when this method is called, there
will be zero delay.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is stopped.

Stopped instances can be started using the startInstances
method.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.regionInstanceGroupManagers.stopInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Flags the specified instances in the managed instance group to be
immediately suspended. You can only specify instances that are running in
this request. This method reduces thetargetSize and increases the targetSuspendedSize
of the managed instance group by the number of instances that you suspend.
The suspendInstances operation is marked DONE if
the suspendInstances request is successful. The underlying
actions take additional time. You must separately verify the status of theSUSPENDING action with thelistmanagedinstances
method.

If the standbyPolicy.initialDelaySec field is set, the group
delays suspension of the instances until initialDelaySec have
passed from instance.creationTimestamp (that is, when the
instance was created). This delay gives your application time to
set itself up and initialize on the instance. If more thaninitialDelaySec seconds have passed sinceinstance.creationTimestamp when this method is called, there
will be zero delay.

If the group is part of a backend
service that has enabled
connection draining, it can take up to 60 seconds after the connection
draining duration has elapsed before the VM instance is suspended.

Suspended instances can be resumed using the resumeInstances
method.

You can specify a maximum of 1000 instances with this method per request.
*/
await gapi.client.compute.regionInstanceGroupManagers.suspendInstances({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionInstanceGroupManagers.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Updates a managed instance group using the information that you specify
in the request.
This operation is marked as DONE when the group is updated
even if the instances in the group have not yet been updated. You must
separately verify the status of the individual instances with thelistmanagedinstances
method.

If you update your group to specify a new template or instance
configuration, it's possible that your intended specification for each VM
in the group is different from the current state of that VM. To learn how
to apply an updated configuration to the VMs in a MIG, seeUpdating instances in
a MIG.
*/
await gapi.client.compute.regionInstanceGroupManagers.update({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Inserts or updates per-instance configurations for the managed instance
group. perInstanceConfig.name serves as a key used to
distinguish whether to perform insert or patch.
*/
await gapi.client.compute.regionInstanceGroupManagers.updatePerInstanceConfigs({ instanceGroupManager: "instanceGroupManager", project: "project", region: "region",  });

/*
Returns the specified instance group resource.
*/
await gapi.client.compute.regionInstanceGroups.get({ instanceGroup: "instanceGroup", project: "project", region: "region",  });

/*
Retrieves the list of instance group resources contained within
the specified region.
*/
await gapi.client.compute.regionInstanceGroups.list({ project: "project", region: "region",  });

/*
Lists the instances in the specified instance group and displays
information about the named ports. Depending on the specified options, this
method can list all instances or only the instances that are running.
The orderBy query parameter is not supported.
*/
await gapi.client.compute.regionInstanceGroups.listInstances({ instanceGroup: "instanceGroup", project: "project", region: "region",  });

/*
Sets the named ports for the specified regional instance group.
*/
await gapi.client.compute.regionInstanceGroups.setNamedPorts({ instanceGroup: "instanceGroup", project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionInstanceGroups.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Creates multiple instances in a given region. Count specifies the number of
instances to create.
*/
await gapi.client.compute.regionInstances.bulkInsert({ project: "project", region: "region",  });

/*
Deletes the specified instance template. Deleting an instance template is
permanent and cannot be undone.
*/
await gapi.client.compute.regionInstanceTemplates.delete({ instanceTemplate: "instanceTemplate", project: "project", region: "region",  });

/*
Returns the specified instance template.
*/
await gapi.client.compute.regionInstanceTemplates.get({ instanceTemplate: "instanceTemplate", project: "project", region: "region",  });

/*
Creates an instance template in the specified project and region using the
global instance template whose URL is included in the request.
*/
await gapi.client.compute.regionInstanceTemplates.insert({ project: "project", region: "region",  });

/*
Retrieves a list of instance templates that are contained within the
specified project and region.
*/
await gapi.client.compute.regionInstanceTemplates.list({ project: "project", region: "region",  });

/*
deletes a Regional InstantSnapshotGroup resource
*/
await gapi.client.compute.regionInstantSnapshotGroups.delete({ instantSnapshotGroup: "instantSnapshotGroup", project: "project", region: "region",  });

/*
returns the specified InstantSnapshotGroup resource in the specified
region.
*/
await gapi.client.compute.regionInstantSnapshotGroups.get({ instantSnapshotGroup: "instantSnapshotGroup", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionInstantSnapshotGroups.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
creates a Regional InstantSnapshotGroup resource
*/
await gapi.client.compute.regionInstantSnapshotGroups.insert({ project: "project", region: "region",  });

/*
retrieves the list of InstantSnapshotGroup resources contained within
the specified region.
*/
await gapi.client.compute.regionInstantSnapshotGroups.list({ project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionInstantSnapshotGroups.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionInstantSnapshotGroups.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified InstantSnapshot resource. Keep in mind that deleting
a single instantSnapshot might not necessarily delete all the data on that
instantSnapshot. If any data on the instantSnapshot that is marked for
deletion is needed for subsequent instantSnapshots, the data will be moved
to the next corresponding instantSnapshot.

For more information, seeDeleting
instantSnapshots.
*/
await gapi.client.compute.regionInstantSnapshots.delete({ instantSnapshot: "instantSnapshot", project: "project", region: "region",  });

/*
Returns the specified InstantSnapshot resource in the specified region.
*/
await gapi.client.compute.regionInstantSnapshots.get({ instantSnapshot: "instantSnapshot", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionInstantSnapshots.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates an instant snapshot in the specified region.
*/
await gapi.client.compute.regionInstantSnapshots.insert({ project: "project", region: "region",  });

/*
Retrieves the list of InstantSnapshot resources contained within
the specified region.
*/
await gapi.client.compute.regionInstantSnapshots.list({ project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionInstantSnapshots.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Sets the labels on a instantSnapshot in the given region. To learn more
about labels, read the Labeling
Resources documentation.
*/
await gapi.client.compute.regionInstantSnapshots.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionInstantSnapshots.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves information about the specified multi-MIG member.
*/
await gapi.client.compute.regionMultiMigMembers.get({ multiMig: "multiMig", multiMigMember: "multiMigMember", project: "project", region: "region",  });

/*
Retrieves a list of members of a specific multi-MIG.
*/
await gapi.client.compute.regionMultiMigMembers.list({ multiMig: "multiMig", project: "project", region: "region",  });

/*
Deletes a multi-MIG in the specified project.
*/
await gapi.client.compute.regionMultiMigs.delete({ multiMig: "multiMig", project: "project", region: "region",  });

/*
Returns all the details of a specific multi-MIG.
*/
await gapi.client.compute.regionMultiMigs.get({ multiMig: "multiMig", project: "project", region: "region",  });

/*
Creates a multi-MIG in the specified project.
*/
await gapi.client.compute.regionMultiMigs.insert({ project: "project", region: "region",  });

/*
Retrieves a list of multi-MIGs in a project and region.
*/
await gapi.client.compute.regionMultiMigs.list({ project: "project", region: "region",  });

/*
Attach a list of network endpoints to the specified network endpoint group.
*/
await gapi.client.compute.regionNetworkEndpointGroups.attachNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project", region: "region",  });

/*
Deletes the specified network endpoint group. Note that the NEG cannot be
deleted if it is configured as a backend of a backend service.
*/
await gapi.client.compute.regionNetworkEndpointGroups.delete({ networkEndpointGroup: "networkEndpointGroup", project: "project", region: "region",  });

/*
Detach the network endpoint from the specified network endpoint group.
*/
await gapi.client.compute.regionNetworkEndpointGroups.detachNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project", region: "region",  });

/*
Returns the specified network endpoint group.
*/
await gapi.client.compute.regionNetworkEndpointGroups.get({ networkEndpointGroup: "networkEndpointGroup", project: "project", region: "region",  });

/*
Creates a network endpoint group in the specified project using the
parameters that are included in the request.

Note: Use the following APIs to manage network endpoint groups:

   -
   To manage NEGs with zonal scope (such as zonal NEGs, hybrid connectivity
   NEGs): zonal
   API
   -
   To manage NEGs with regional scope (such as regional internet NEGs,
   serverless NEGs, Private Service Connect NEGs): regional
   API
   -
   To manage NEGs with global scope (such as global internet NEGs):global
   API
*/
await gapi.client.compute.regionNetworkEndpointGroups.insert({ project: "project", region: "region",  });

/*
Retrieves the list of regional network endpoint groups available to the
specified project in the given region.
*/
await gapi.client.compute.regionNetworkEndpointGroups.list({ project: "project", region: "region",  });

/*
Lists the network endpoints in the specified network endpoint group.
*/
await gapi.client.compute.regionNetworkEndpointGroups.listNetworkEndpoints({ networkEndpointGroup: "networkEndpointGroup", project: "project", region: "region",  });

/*
Inserts an association for the specified network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.addAssociation({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Inserts a rule into a network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.addRule({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Copies rules to the specified network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.cloneRules({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Deletes the specified network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.delete({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Returns the specified network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.get({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Gets an association with the specified name.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.getAssociation({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Returns the effective firewalls on a given network.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.getEffectiveFirewalls({ network: "network", project: "project", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Gets a rule of the specified priority.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.getRule({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Creates a new network firewall policy in the specified project and region.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.insert({ project: "project", region: "region",  });

/*
Lists all the network firewall policies that have been configured
for the specified project in the given region.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.list({ project: "project", region: "region",  });

/*
Patches the specified network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.patch({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Updates an association for the specified network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.patchAssociation({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Patches a rule of the specified priority.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.patchRule({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Removes an association for the specified network firewall policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.removeAssociation({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Deletes a rule of the specified priority.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.removeRule({ firewallPolicy: "firewallPolicy", project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionNetworkFirewallPolicies.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Inserts an association for the specified network policy.
*/
await gapi.client.compute.regionNetworkPolicies.addAssociation({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Inserts a rule into a network policy.
*/
await gapi.client.compute.regionNetworkPolicies.addTrafficClassificationRule({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Retrieves an aggregated list of network policies.

To prevent failure, it's recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.regionNetworkPolicies.aggregatedList({ project: "project",  });

/*
Deletes the specified policy.
*/
await gapi.client.compute.regionNetworkPolicies.delete({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Returns the specified network policy.
*/
await gapi.client.compute.regionNetworkPolicies.get({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Gets an association with the specified name.
*/
await gapi.client.compute.regionNetworkPolicies.getAssociation({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Gets a rule of the specified priority.
*/
await gapi.client.compute.regionNetworkPolicies.getTrafficClassificationRule({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Creates a new policy in the specified project using the data included in
the request.
*/
await gapi.client.compute.regionNetworkPolicies.insert({ project: "project", region: "region",  });

/*
Lists all the policies that have been configured for the specified project
in the given region.
*/
await gapi.client.compute.regionNetworkPolicies.list({ project: "project", region: "region",  });

/*
Patches the specified policy with the data included in the
request.
*/
await gapi.client.compute.regionNetworkPolicies.patch({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Patches a rule of the specified priority.
*/
await gapi.client.compute.regionNetworkPolicies.patchTrafficClassificationRule({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Removes an association for the specified network policy.
*/
await gapi.client.compute.regionNetworkPolicies.removeAssociation({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Deletes a rule of the specified priority.
*/
await gapi.client.compute.regionNetworkPolicies.removeTrafficClassificationRule({ networkPolicy: "networkPolicy", project: "project", region: "region",  });

/*
Retrieves the list of all NotificationEndpoint resources,
regional and global, available to the specified project.
*/
await gapi.client.compute.regionNotificationEndpoints.aggregatedList({ project: "project",  });

/*
Deletes the specified NotificationEndpoint in the given region
*/
await gapi.client.compute.regionNotificationEndpoints.delete({ notificationEndpoint: "notificationEndpoint", project: "project", region: "region",  });

/*
Returns the specified NotificationEndpoint resource in the given region.
*/
await gapi.client.compute.regionNotificationEndpoints.get({ notificationEndpoint: "notificationEndpoint", project: "project", region: "region",  });

/*
Create a NotificationEndpoint in the specified project in the given region
using the parameters that are included in the request.
*/
await gapi.client.compute.regionNotificationEndpoints.insert({ project: "project", region: "region",  });

/*
Lists the NotificationEndpoints for a project in the given region.
*/
await gapi.client.compute.regionNotificationEndpoints.list({ project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionNotificationEndpoints.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified region-specific Operations resource.
*/
await gapi.client.compute.regionOperations.delete({ operation: "operation", project: "project", region: "region",  });

/*
Retrieves the specified region-specific Operations resource.
*/
await gapi.client.compute.regionOperations.get({ operation: "operation", project: "project", region: "region",  });

/*
Retrieves a list of Operation resources contained within
the specified region.
*/
await gapi.client.compute.regionOperations.list({ project: "project", region: "region",  });

/*
Waits for the specified Operation resource to return as `DONE`
or for the request to approach the 2 minute deadline, and retrieves the
specified Operation resource. This method differs from the
`GET` method in that it waits for no more than the default
deadline (2 minutes) and then returns the current state of the operation,
which might be `DONE` or still in progress.

This method is called on a best-effort basis. Specifically:


    - In uncommon cases, when the server is overloaded, the request might
    return before the default deadline is reached, or might return after zero
    seconds.
   - If the default deadline is reached, there is no guarantee that the
    operation is actually done when the method returns. Be prepared to retry
    if the operation is not `DONE`.
*/
await gapi.client.compute.regionOperations.wait({ operation: "operation", project: "project", region: "region",  });

/*
Deletes the specified RecoverableSnapshot. Deleting a recoverable snapshot
will delete the underlying PD snapshot and is irreversible.
*/
await gapi.client.compute.regionRecoverableSnapshots.delete({ project: "project", recoverableSnapshot: "recoverableSnapshot", region: "region",  });

/*
Returns the specified RecoverableSnapshot resource.
*/
await gapi.client.compute.regionRecoverableSnapshots.get({ project: "project", recoverableSnapshot: "recoverableSnapshot", region: "region",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionRecoverableSnapshots.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves the list of RecoverableSnapshot resources contained within
the specified region.
*/
await gapi.client.compute.regionRecoverableSnapshots.list({ project: "project", region: "region",  });

/*
Recovers the specified RecoverableSnapshot.
*/
await gapi.client.compute.regionRecoverableSnapshots.recover({ project: "project", recoverableSnapshot: "recoverableSnapshot", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionRecoverableSnapshots.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionRecoverableSnapshots.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Returns the specified Region resource.

To decrease latency for this method, you can optionally omit any unneeded
information from the response by using a field mask. This practice is
especially recommended for unused quota information (the `quotas` field).
To exclude one or more fields, set your request's `fields` query parameter
to only include the fields you need. For example, to only include the `id`
and `selfLink` fields, add the query parameter `?fields=id,selfLink` to
your request.

This method fails if the quota information is unavailable for the region
and if the organization policy constraint
compute.requireBasicQuotaInResponse is enforced. This
constraint, when enforced, disables the fail-open behaviour when quota
information (the `items.quotas` field) is unavailable for the region.
It is recommended to use the default setting
for the constraint unless your application requires the fail-closed
behaviour for this method.
*/
await gapi.client.compute.regions.get({ project: "project", region: "region",  });

/*
Retrieves the list of region resources available to the specified project.

To decrease latency for this method, you can optionally omit any unneeded
information from the response by using a field mask. This practice is
especially recommended for unused quota information
(the `items.quotas` field).
To exclude one or more fields, set your request's `fields` query parameter
to only include the fields you need. For example, to only include the `id`
and `selfLink` fields, add the query parameter `?fields=id,selfLink` to
your request.

This method fails if the quota information is unavailable for the region
and if the organization policy constraint
compute.requireBasicQuotaInResponse is enforced. This
constraint, when enforced, disables the fail-open behaviour when quota
information (the `items.quotas` field) is unavailable for the region.
It is recommended to use the default setting
for the constraint unless your application requires the fail-closed
behaviour for this method.
*/
await gapi.client.compute.regions.list({ project: "project",  });

/*
Inserts a rule into a security policy.
*/
await gapi.client.compute.regionSecurityPolicies.addRule({ project: "project", region: "region", securityPolicy: "securityPolicy",  });

/*
Deletes the specified policy.
*/
await gapi.client.compute.regionSecurityPolicies.delete({ project: "project", region: "region", securityPolicy: "securityPolicy",  });

/*
List all of the ordered rules present in a single specified policy.
*/
await gapi.client.compute.regionSecurityPolicies.get({ project: "project", region: "region", securityPolicy: "securityPolicy",  });

/*
Gets a rule at the specified priority.
*/
await gapi.client.compute.regionSecurityPolicies.getRule({ project: "project", region: "region", securityPolicy: "securityPolicy",  });

/*
Creates a new policy in the specified project using the data included in
the request.
*/
await gapi.client.compute.regionSecurityPolicies.insert({ project: "project", region: "region",  });

/*
List all the policies that have been configured for the specified project
and region.
*/
await gapi.client.compute.regionSecurityPolicies.list({ project: "project", region: "region",  });

/*
Patches the specified policy with the data included in the request. To
clear fields in the policy, leave the fields empty and specify them in the
updateMask. This cannot be used to be update the rules in the policy.
Please use the per rule methods like addRule, patchRule, and removeRule
instead.
*/
await gapi.client.compute.regionSecurityPolicies.patch({ project: "project", region: "region", securityPolicy: "securityPolicy",  });

/*
Patches a rule at the specified priority. To clear fields in the rule,
leave the fields empty and specify them in the updateMask.
*/
await gapi.client.compute.regionSecurityPolicies.patchRule({ project: "project", region: "region", securityPolicy: "securityPolicy",  });

/*
Deletes a rule at the specified priority.
*/
await gapi.client.compute.regionSecurityPolicies.removeRule({ project: "project", region: "region", securityPolicy: "securityPolicy",  });

/*
Sets the labels on a security policy. To learn more about labels,
read the Labeling Resources
documentation.
*/
await gapi.client.compute.regionSecurityPolicies.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified Snapshot resource. Keep in mind that deleting
a single snapshot might not necessarily delete all the data on that
snapshot. If any data on the snapshot that is marked for deletion is
needed for subsequent snapshots, the data will be moved to the next
corresponding snapshot.

For more information, seeDeleting
snapshots.
*/
await gapi.client.compute.regionSnapshots.delete({ project: "project", region: "region", snapshot: "snapshot",  });

/*
Returns the specified Snapshot resource.
*/
await gapi.client.compute.regionSnapshots.get({ project: "project", region: "region", snapshot: "snapshot",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionSnapshots.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a snapshot in the specified region using the data included
in the request.
*/
await gapi.client.compute.regionSnapshots.insert({ project: "project", region: "region",  });

/*
Retrieves the list of Snapshot resources contained within
the specified region.
*/
await gapi.client.compute.regionSnapshots.list({ project: "project", region: "region",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionSnapshots.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Sets the labels on a regional snapshot. To learn more about labels, read
the Labeling Resources
documentation.
*/
await gapi.client.compute.regionSnapshots.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionSnapshots.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Rotates the customer-managed
encryption key to the latest version for the specified snapshot.
*/
await gapi.client.compute.regionSnapshots.updateKmsKey({ project: "project", region: "region", snapshot: "snapshot",  });

/*
Get region snapshot settings.
*/
await gapi.client.compute.regionSnapshotSettings.get({ project: "project", region: "region",  });

/*
Patch region snapshot settings.
*/
await gapi.client.compute.regionSnapshotSettings.patch({ project: "project", region: "region",  });

/*
Deletes the specified SslCertificate resource in the region.
*/
await gapi.client.compute.regionSslCertificates.delete({ project: "project", region: "region", sslCertificate: "sslCertificate",  });

/*
Returns the specified SslCertificate resource in the specified region. Get
a list of available SSL certificates by making a list()
request.
*/
await gapi.client.compute.regionSslCertificates.get({ project: "project", region: "region", sslCertificate: "sslCertificate",  });

/*
Creates a SslCertificate resource in the specified project and region using
the data included in the request
*/
await gapi.client.compute.regionSslCertificates.insert({ project: "project", region: "region",  });

/*
Retrieves the list of SslCertificate resources available to the specified
project in the specified region.
*/
await gapi.client.compute.regionSslCertificates.list({ project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource and region.
*/
await gapi.client.compute.regionSslCertificates.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified SSL policy. The SSL policy resource can be deleted
only if it is not in use by any TargetHttpsProxy or TargetSslProxy
resources.
*/
await gapi.client.compute.regionSslPolicies.delete({ project: "project", region: "region", sslPolicy: "sslPolicy",  });

/*
Lists all of the ordered rules present in a single specified policy.
*/
await gapi.client.compute.regionSslPolicies.get({ project: "project", region: "region", sslPolicy: "sslPolicy",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.regionSslPolicies.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a new policy in the specified project and region using the data
included in the request.
*/
await gapi.client.compute.regionSslPolicies.insert({ project: "project", region: "region",  });

/*
Lists all the SSL policies that have been configured for the specified
project and region.
*/
await gapi.client.compute.regionSslPolicies.list({ project: "project", region: "region",  });

/*
Lists all features that can be specified in the SSL policy when using
custom profile.
*/
await gapi.client.compute.regionSslPolicies.listAvailableFeatures({ project: "project", region: "region",  });

/*
Patches the specified SSL policy with the data included in the request.
*/
await gapi.client.compute.regionSslPolicies.patch({ project: "project", region: "region", sslPolicy: "sslPolicy",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.regionSslPolicies.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionSslPolicies.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified TargetHttpProxy resource.
*/
await gapi.client.compute.regionTargetHttpProxies.delete({ project: "project", region: "region", targetHttpProxy: "targetHttpProxy",  });

/*
Returns the specified TargetHttpProxy resource in the specified region.
*/
await gapi.client.compute.regionTargetHttpProxies.get({ project: "project", region: "region", targetHttpProxy: "targetHttpProxy",  });

/*
Creates a TargetHttpProxy resource in the specified project and region
using the data included in the request.
*/
await gapi.client.compute.regionTargetHttpProxies.insert({ project: "project", region: "region",  });

/*
Retrieves the list of TargetHttpProxy resources available
to the specified project in the specified region.
*/
await gapi.client.compute.regionTargetHttpProxies.list({ project: "project", region: "region",  });

/*
Changes the URL map for TargetHttpProxy.
*/
await gapi.client.compute.regionTargetHttpProxies.setUrlMap({ project: "project", region: "region", targetHttpProxy: "targetHttpProxy",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionTargetHttpProxies.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified TargetHttpsProxy resource.
*/
await gapi.client.compute.regionTargetHttpsProxies.delete({ project: "project", region: "region", targetHttpsProxy: "targetHttpsProxy",  });

/*
Returns the specified TargetHttpsProxy resource in the specified region.
*/
await gapi.client.compute.regionTargetHttpsProxies.get({ project: "project", region: "region", targetHttpsProxy: "targetHttpsProxy",  });

/*
Creates a TargetHttpsProxy resource in the specified project and region
using the data included in the request.
*/
await gapi.client.compute.regionTargetHttpsProxies.insert({ project: "project", region: "region",  });

/*
Retrieves the list of TargetHttpsProxy resources available
to the specified project in the specified region.
*/
await gapi.client.compute.regionTargetHttpsProxies.list({ project: "project", region: "region",  });

/*
Patches the specified regional TargetHttpsProxy resource with the data
included in the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionTargetHttpsProxies.patch({ project: "project", region: "region", targetHttpsProxy: "targetHttpsProxy",  });

/*
Replaces SslCertificates for TargetHttpsProxy.
*/
await gapi.client.compute.regionTargetHttpsProxies.setSslCertificates({ project: "project", region: "region", targetHttpsProxy: "targetHttpsProxy",  });

/*
Changes the URL map for TargetHttpsProxy.
*/
await gapi.client.compute.regionTargetHttpsProxies.setUrlMap({ project: "project", region: "region", targetHttpsProxy: "targetHttpsProxy",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionTargetHttpsProxies.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified TargetTcpProxy resource.
*/
await gapi.client.compute.regionTargetTcpProxies.delete({ project: "project", region: "region", targetTcpProxy: "targetTcpProxy",  });

/*
Returns the specified TargetTcpProxy resource.
*/
await gapi.client.compute.regionTargetTcpProxies.get({ project: "project", region: "region", targetTcpProxy: "targetTcpProxy",  });

/*
Creates a TargetTcpProxy resource in the specified project and region using
the data included in the request.
*/
await gapi.client.compute.regionTargetTcpProxies.insert({ project: "project", region: "region",  });

/*
Retrieves a list of TargetTcpProxy resources
available to the specified project in a given region.
*/
await gapi.client.compute.regionTargetTcpProxies.list({ project: "project", region: "region",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionTargetTcpProxies.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified UrlMap resource.
*/
await gapi.client.compute.regionUrlMaps.delete({ project: "project", region: "region", urlMap: "urlMap",  });

/*
Returns the specified UrlMap resource.
*/
await gapi.client.compute.regionUrlMaps.get({ project: "project", region: "region", urlMap: "urlMap",  });

/*
Creates a UrlMap resource in the specified project using
the data included in the request.
*/
await gapi.client.compute.regionUrlMaps.insert({ project: "project", region: "region",  });

/*
Initiates a cache invalidation operation, invalidating the specified path,
scoped to the specified UrlMap.

For more information, see [Invalidating cached
content](/cdn/docs/invalidating-cached-content).
*/
await gapi.client.compute.regionUrlMaps.invalidateCache({ project: "project", region: "region", urlMap: "urlMap",  });

/*
Retrieves the list of UrlMap resources available to the specified
project in the specified region.
*/
await gapi.client.compute.regionUrlMaps.list({ project: "project", region: "region",  });

/*
Patches the specified UrlMap resource with the data included in the
request. This method supportsPATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.regionUrlMaps.patch({ project: "project", region: "region", urlMap: "urlMap",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.regionUrlMaps.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Updates the specified UrlMap resource with the data included in the
request.
*/
await gapi.client.compute.regionUrlMaps.update({ project: "project", region: "region", urlMap: "urlMap",  });

/*
Runs static validation for the UrlMap. In particular, the tests of the
provided UrlMap will be run. Calling this method does NOT create the
UrlMap.
*/
await gapi.client.compute.regionUrlMaps.validate({ project: "project", region: "region", urlMap: "urlMap",  });

/*
Retrieves the list of Zone resources under the specific region available to
the specified project.
*/
await gapi.client.compute.regionZones.list({ project: "project", region: "region",  });

/*
Returns the specified ReliabilityRisk resource.
*/
await gapi.client.compute.reliabilityRisks.get({ project: "project", reliabilityRisk: "reliabilityRisk",  });

/*
Retrieves the list of reliabilityRisks available in the specified project.
*/
await gapi.client.compute.reliabilityRisks.list({ project: "project",  });

/*
Retrieves information about the specified reservation block.
*/
await gapi.client.compute.reservationBlocks.get({ project: "project", reservation: "reservation", reservationBlock: "reservationBlock", zone: "zone",  });

/*
Retrieves a list of reservation blocks under a single reservation.
*/
await gapi.client.compute.reservationBlocks.list({ project: "project", reservation: "reservation", zone: "zone",  });

/*
Allows customers to perform maintenance on a reservation block
*/
await gapi.client.compute.reservationBlocks.performMaintenance({ project: "project", reservation: "reservation", reservationBlock: "reservationBlock", zone: "zone",  });

/*
Lists the instances consuming capacity from a specific reservation.
*/
await gapi.client.compute.reservationConsumedInstances.list({ project: "project", reservation: "reservation", zone: "zone",  });

/*
Retrieves an aggregated list of reservations.

To prevent failure, it is recommended that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.reservations.aggregatedList({ project: "project",  });

/*
Deletes the specified reservation.
*/
await gapi.client.compute.reservations.delete({ project: "project", reservation: "reservation", zone: "zone",  });

/*
Retrieves information about the specified reservation.
*/
await gapi.client.compute.reservations.get({ project: "project", reservation: "reservation", zone: "zone",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.reservations.getIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Creates a new reservation. For more information, readReserving zonal
resources.
*/
await gapi.client.compute.reservations.insert({ project: "project", zone: "zone",  });

/*
A list of all the reservations that have been configured for the
specified project in specified zone.
*/
await gapi.client.compute.reservations.list({ project: "project", zone: "zone",  });

/*
Perform maintenance on an extended reservation
*/
await gapi.client.compute.reservations.performMaintenance({ project: "project", reservation: "reservation", zone: "zone",  });

/*
Resizes the reservation (applicable to standalone reservations only). For
more information, readModifying
reservations.
*/
await gapi.client.compute.reservations.resize({ project: "project", reservation: "reservation", zone: "zone",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.reservations.setIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.reservations.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Update share settings of the reservation.
*/
await gapi.client.compute.reservations.update({ project: "project", reservation: "reservation", zone: "zone",  });

/*
Retrieves information about the specified reservation slot.
*/
await gapi.client.compute.reservationSlots.get({ parentName: "parentName", project: "project", reservationSlot: "reservationSlot", zone: "zone",  });

/*
Get health info on a reservation slot.
*/
await gapi.client.compute.reservationSlots.getHealth({ parentName: "parentName", project: "project", reservationSlot: "reservationSlot", zone: "zone",  });

/*
Allows customers to get SBOM versions of a reservation slot.
*/
await gapi.client.compute.reservationSlots.getVersion({ parentName: "parentName", project: "project", reservationSlot: "reservationSlot", zone: "zone",  });

/*
Retrieves a list of reservation slots under a single reservation.
*/
await gapi.client.compute.reservationSlots.list({ parentName: "parentName", project: "project", zone: "zone",  });

/*
Update a reservation slot in the specified sub-block.
*/
await gapi.client.compute.reservationSlots.update({ parentName: "parentName", project: "project", reservationSlot: "reservationSlot", zone: "zone",  });

/*
Retrieves information about the specified reservation subBlock.
*/
await gapi.client.compute.reservationSubBlocks.get({ parentName: "parentName", project: "project", reservationSubBlock: "reservationSubBlock", zone: "zone",  });

/*
Allows customers to get SBOM versions of a reservation subBlock.
*/
await gapi.client.compute.reservationSubBlocks.getVersion({ parentName: "parentName", project: "project", reservationSubBlock: "reservationSubBlock", zone: "zone",  });

/*
Retrieves a list of reservation subBlocks under a single reservation.
*/
await gapi.client.compute.reservationSubBlocks.list({ parentName: "parentName", project: "project", zone: "zone",  });

/*
Allows customers to perform maintenance on a reservation subBlock
*/
await gapi.client.compute.reservationSubBlocks.performMaintenance({ parentName: "parentName", project: "project", reservationSubBlock: "reservationSubBlock", zone: "zone",  });

/*
Allows customers to report a faulty subBlock.
*/
await gapi.client.compute.reservationSubBlocks.reportFaulty({ parentName: "parentName", project: "project", reservationSubBlock: "reservationSubBlock", zone: "zone",  });

/*
Updates a reservation subBlock.
*/
await gapi.client.compute.reservationSubBlocks.update({ parentName: "parentName", project: "project", reservationSubBlock: "reservationSubBlock", zone: "zone",  });

/*
Retrieves an aggregated list of resource policies.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.resourcePolicies.aggregatedList({ project: "project",  });

/*
Deletes the specified resource policy.
*/
await gapi.client.compute.resourcePolicies.delete({ project: "project", region: "region", resourcePolicy: "resourcePolicy",  });

/*
Retrieves all information of the specified resource policy.
*/
await gapi.client.compute.resourcePolicies.get({ project: "project", region: "region", resourcePolicy: "resourcePolicy",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.resourcePolicies.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a new resource policy.
*/
await gapi.client.compute.resourcePolicies.insert({ project: "project", region: "region",  });

/*
A list all the resource policies that have been configured for the
specified project in specified region.
*/
await gapi.client.compute.resourcePolicies.list({ project: "project", region: "region",  });

/*
Modify the specified resource policy.
*/
await gapi.client.compute.resourcePolicies.patch({ project: "project", region: "region", resourcePolicy: "resourcePolicy",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.resourcePolicies.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.resourcePolicies.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes a RolloutPlan.
*/
await gapi.client.compute.rolloutPlans.delete({ project: "project", rolloutPlan: "rolloutPlan",  });

/*
Gets details of a single project-scoped RolloutPlan.
*/
await gapi.client.compute.rolloutPlans.get({ project: "project", rolloutPlan: "rolloutPlan",  });

/*
Creates a new RolloutPlan in a given project and location.
*/
await gapi.client.compute.rolloutPlans.insert({ project: "project",  });

/*
Lists RolloutPlans in a given project and location.
*/
await gapi.client.compute.rolloutPlans.list({ project: "project",  });

/*
Advances a Rollout to the next wave, or completes it if no waves remain.
*/
await gapi.client.compute.rollouts.advance({ project: "project", rollout: "rollout",  });

/*
Cancels a Rollout.
*/
await gapi.client.compute.rollouts.cancel({ project: "project", rollout: "rollout",  });

/*
Deletes a Rollout.
*/
await gapi.client.compute.rollouts.delete({ project: "project", rollout: "rollout",  });

/*
Gets details of a single project-scoped Rollout.
*/
await gapi.client.compute.rollouts.get({ project: "project", rollout: "rollout",  });

/*
Lists Rollouts in a given project and location.
*/
await gapi.client.compute.rollouts.list({ project: "project",  });

/*
Pauses a Rollout.
*/
await gapi.client.compute.rollouts.pause({ project: "project", rollout: "rollout",  });

/*
Resumes a Rollout.
*/
await gapi.client.compute.rollouts.resume({ project: "project", rollout: "rollout",  });

/*
Retrieves an aggregated list of routers.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.routers.aggregatedList({ project: "project",  });

/*
Deletes the specified Router resource.
*/
await gapi.client.compute.routers.delete({ project: "project", region: "region", router: "router",  });

/*
Deletes Named Set
*/
await gapi.client.compute.routers.deleteNamedSet({ project: "project", region: "region", router: "router",  });

/*
Deletes Route Policy
*/
await gapi.client.compute.routers.deleteRoutePolicy({ project: "project", region: "region", router: "router",  });

/*
Returns the specified Router resource.
*/
await gapi.client.compute.routers.get({ project: "project", region: "region", router: "router",  });

/*
Returns specified Named Set
*/
await gapi.client.compute.routers.getNamedSet({ project: "project", region: "region", router: "router",  });

/*
Retrieves runtime NAT IP information.
*/
await gapi.client.compute.routers.getNatIpInfo({ project: "project", region: "region", router: "router",  });

/*
Retrieves runtime Nat mapping information of VM endpoints.
*/
await gapi.client.compute.routers.getNatMappingInfo({ project: "project", region: "region", router: "router",  });

/*
Returns specified Route Policy
*/
await gapi.client.compute.routers.getRoutePolicy({ project: "project", region: "region", router: "router",  });

/*
Retrieves runtime information of the specified router.
*/
await gapi.client.compute.routers.getRouterStatus({ project: "project", region: "region", router: "router",  });

/*
Creates a Router resource in the specified project and region using
the data included in the request.
*/
await gapi.client.compute.routers.insert({ project: "project", region: "region",  });

/*
Retrieves a list of Router resources available to the specified project.
*/
await gapi.client.compute.routers.list({ project: "project", region: "region",  });

/*
Retrieves a list of router bgp routes available to the specified project.
*/
await gapi.client.compute.routers.listBgpRoutes({ project: "project", region: "region", router: "router",  });

/*
Retrieves a list of router named set subresources available to the
specified project.
*/
await gapi.client.compute.routers.listNamedSets({ project: "project", region: "region", router: "router",  });

/*
Retrieves a list of router route policy subresources available to the
specified project.
*/
await gapi.client.compute.routers.listRoutePolicies({ project: "project", region: "region", router: "router",  });

/*
Patches the specified Router resource with the data included in the
request. This method supportsPATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.routers.patch({ project: "project", region: "region", router: "router",  });

/*
Patches Named Set
*/
await gapi.client.compute.routers.patchNamedSet({ project: "project", region: "region", router: "router",  });

/*
Patches Route Policy
*/
await gapi.client.compute.routers.patchRoutePolicy({ project: "project", region: "region", router: "router",  });

/*
Preview fields auto-generated during router create andupdate operations.
Calling this method does NOT create or update the router.
*/
await gapi.client.compute.routers.preview({ project: "project", region: "region", router: "router",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.routers.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Updates the specified Router resource with the data included in the
request.  This method conforms toPUT semantics, which requests that the state of the
target resource be created or replaced with the state defined by the
representation enclosed in the request message payload.
*/
await gapi.client.compute.routers.update({ project: "project", region: "region", router: "router",  });

/*
Updates or creates new Named Set
*/
await gapi.client.compute.routers.updateNamedSet({ project: "project", region: "region", router: "router",  });

/*
Updates or creates new Route Policy
*/
await gapi.client.compute.routers.updateRoutePolicy({ project: "project", region: "region", router: "router",  });

/*
Deletes the specified Route resource.
*/
await gapi.client.compute.routes.delete({ project: "project", route: "route",  });

/*
Returns the specified Route resource.
*/
await gapi.client.compute.routes.get({ project: "project", route: "route",  });

/*
Creates a Route resource in the specified project using the data included
in the request.
*/
await gapi.client.compute.routes.insert({ project: "project",  });

/*
Retrieves the list of Route resources available to the specified project.
*/
await gapi.client.compute.routes.list({ project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.routes.testIamPermissions({ project: "project", resource: "resource",  });

/*
Inserts a rule into a security policy.
*/
await gapi.client.compute.securityPolicies.addRule({ project: "project", securityPolicy: "securityPolicy",  });

/*
Retrieves the list of all SecurityPolicy resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.securityPolicies.aggregatedList({ project: "project",  });

/*
Deletes the specified policy.
*/
await gapi.client.compute.securityPolicies.delete({ project: "project", securityPolicy: "securityPolicy",  });

/*
List all of the ordered rules present in a single specified policy.
*/
await gapi.client.compute.securityPolicies.get({ project: "project", securityPolicy: "securityPolicy",  });

/*
Gets a rule at the specified priority.
*/
await gapi.client.compute.securityPolicies.getRule({ project: "project", securityPolicy: "securityPolicy",  });

/*
Creates a new policy in the specified project using the data included in
the request.
*/
await gapi.client.compute.securityPolicies.insert({ project: "project",  });

/*
List all the policies that have been configured for the specified project.
*/
await gapi.client.compute.securityPolicies.list({ project: "project",  });

/*
Gets the current list of preconfigured Web Application Firewall (WAF)
expressions.
*/
await gapi.client.compute.securityPolicies.listPreconfiguredExpressionSets({ project: "project",  });

/*
Patches the specified policy with the data included in the request. To
clear fields in the policy, leave the fields empty and specify them in the
updateMask. This cannot be used to be update the rules in the policy.
Please use the per rule methods like addRule, patchRule, and removeRule
instead.
*/
await gapi.client.compute.securityPolicies.patch({ project: "project", securityPolicy: "securityPolicy",  });

/*
Patches a rule at the specified priority. To clear fields in the rule,
leave the fields empty and specify them in the updateMask.
*/
await gapi.client.compute.securityPolicies.patchRule({ project: "project", securityPolicy: "securityPolicy",  });

/*
Deletes a rule at the specified priority.
*/
await gapi.client.compute.securityPolicies.removeRule({ project: "project", securityPolicy: "securityPolicy",  });

/*
Sets the labels on a security policy. To learn more about labels,
read the Labeling Resources
documentation.
*/
await gapi.client.compute.securityPolicies.setLabels({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.securityPolicies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves the list of all ServiceAttachment resources,
regional and global, available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.serviceAttachments.aggregatedList({ project: "project",  });

/*
Deletes the specified ServiceAttachment in the given scope
*/
await gapi.client.compute.serviceAttachments.delete({ project: "project", region: "region", serviceAttachment: "serviceAttachment",  });

/*
Returns the specified ServiceAttachment resource in the given scope.
*/
await gapi.client.compute.serviceAttachments.get({ project: "project", region: "region", serviceAttachment: "serviceAttachment",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.serviceAttachments.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a ServiceAttachment in the specified project in the given scope
using the parameters that are included in the request.
*/
await gapi.client.compute.serviceAttachments.insert({ project: "project", region: "region",  });

/*
Lists the ServiceAttachments for a project in the given scope.
*/
await gapi.client.compute.serviceAttachments.list({ project: "project", region: "region",  });

/*
Patches the specified ServiceAttachment resource with the data included in
the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.serviceAttachments.patch({ project: "project", region: "region", serviceAttachment: "serviceAttachment",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.serviceAttachments.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.serviceAttachments.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified SnapshotGroup resource
*/
await gapi.client.compute.snapshotGroups.delete({ project: "project", snapshotGroup: "snapshotGroup",  });

/*
returns the specified SnapshotGroup resource.
*/
await gapi.client.compute.snapshotGroups.get({ project: "project", snapshotGroup: "snapshotGroup",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.snapshotGroups.getIamPolicy({ project: "project", resource: "resource",  });

/*
Creates a snapshot group in the specified project using the data included
in the request.
*/
await gapi.client.compute.snapshotGroups.insert({ project: "project",  });

/*
retrieves the list of SnapshotGroup resources contained within
the specified project.
*/
await gapi.client.compute.snapshotGroups.list({ project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.snapshotGroups.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.snapshotGroups.testIamPermissions({ project: "project", resource: "resource",  });

/*
Returns the specified SnapshotRecycleBinPolicy.
*/
await gapi.client.compute.snapshotRecycleBinPolicy.get({ project: "project",  });

/*
Patches the SnapshotRecycleBinPolicy.
*/
await gapi.client.compute.snapshotRecycleBinPolicy.patch({ project: "project",  });

/*
Retrieves an aggregated list of all of the snapshots in your project
across all regions and global scope.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.snapshots.aggregatedList({ project: "project",  });

/*
Deletes the specified Snapshot resource. Keep in mind that deleting
a single snapshot might not necessarily delete all the data on that
snapshot. If any data on the snapshot that is marked for deletion is
needed for subsequent snapshots, the data will be moved to the next
corresponding snapshot.

For more information, seeDeleting
snapshots.
*/
await gapi.client.compute.snapshots.delete({ project: "project", snapshot: "snapshot",  });

/*
Returns the specified Snapshot resource.
*/
await gapi.client.compute.snapshots.get({ project: "project", snapshot: "snapshot",  });

/*
Returns the effective recycle bin rule for a snapshot by merging org and
project level rules. If no rules are defined at org and project level, the
standard default rule is returned.
*/
await gapi.client.compute.snapshots.getEffectiveRecycleBinRule({ project: "project", snapshot: "snapshot",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.snapshots.getIamPolicy({ project: "project", resource: "resource",  });

/*
Creates a snapshot in the specified project using the data included
in the request. For regular snapshot creation, consider using this method
instead of disks.createSnapshot,
as this method supports more features, such as creating snapshots in a
project different from the source disk project.
*/
await gapi.client.compute.snapshots.insert({ project: "project",  });

/*
Retrieves the list of Snapshot resources contained within
the specified project.
*/
await gapi.client.compute.snapshots.list({ project: "project",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.snapshots.setIamPolicy({ project: "project", resource: "resource",  });

/*
Sets the labels on a snapshot. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.snapshots.setLabels({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.snapshots.testIamPermissions({ project: "project", resource: "resource",  });

/*
Rotates the customer-managed
encryption key to the latest version for the specified snapshot.
*/
await gapi.client.compute.snapshots.updateKmsKey({ project: "project", snapshot: "snapshot",  });

/*
Get snapshot settings.
*/
await gapi.client.compute.snapshotSettings.get({ project: "project",  });

/*
Patch snapshot settings.
*/
await gapi.client.compute.snapshotSettings.patch({ project: "project",  });

/*
Retrieves the list of all SslCertificate resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.sslCertificates.aggregatedList({ project: "project",  });

/*
Deletes the specified SslCertificate resource.
*/
await gapi.client.compute.sslCertificates.delete({ project: "project", sslCertificate: "sslCertificate",  });

/*
Returns the specified SslCertificate resource.
*/
await gapi.client.compute.sslCertificates.get({ project: "project", sslCertificate: "sslCertificate",  });

/*
Creates a SslCertificate resource in the specified project using the data
included in the request.
*/
await gapi.client.compute.sslCertificates.insert({ project: "project",  });

/*
Retrieves the list of SslCertificate resources available to the specified
project.
*/
await gapi.client.compute.sslCertificates.list({ project: "project",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.sslCertificates.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves the list of all SslPolicy resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.sslPolicies.aggregatedList({ project: "project",  });

/*
Deletes the specified SSL policy. The SSL policy resource can be deleted
only if it is not in use by any TargetHttpsProxy or TargetSslProxy
resources.
*/
await gapi.client.compute.sslPolicies.delete({ project: "project", sslPolicy: "sslPolicy",  });

/*
Lists all of the ordered rules present in a single specified policy.
*/
await gapi.client.compute.sslPolicies.get({ project: "project", sslPolicy: "sslPolicy",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.sslPolicies.getIamPolicy({ project: "project", resource: "resource",  });

/*
Returns the specified SSL policy resource.
*/
await gapi.client.compute.sslPolicies.insert({ project: "project",  });

/*
Lists all the SSL policies that have been configured for the specified
project.
*/
await gapi.client.compute.sslPolicies.list({ project: "project",  });

/*
Lists all features that can be specified in the SSL policy when using
custom profile.
*/
await gapi.client.compute.sslPolicies.listAvailableFeatures({ project: "project",  });

/*
Patches the specified SSL policy with the data included in the request.
*/
await gapi.client.compute.sslPolicies.patch({ project: "project", sslPolicy: "sslPolicy",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.sslPolicies.setIamPolicy({ project: "project", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.sslPolicies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves an aggregated list of storage pools.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.storagePools.aggregatedList({ project: "project",  });

/*
Deletes the specified storage pool. Deleting a storagePool
removes its data permanently and is irreversible. However, deleting a
storagePool does not delete any snapshots previously
made from the storagePool. You must separately delete
snapshots.
*/
await gapi.client.compute.storagePools.delete({ project: "project", storagePool: "storagePool", zone: "zone",  });

/*
Returns a specified storage pool. Gets a list of available
storage pools by making a list() request.
*/
await gapi.client.compute.storagePools.get({ project: "project", storagePool: "storagePool", zone: "zone",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.storagePools.getIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Creates a storage pool in the specified project using the data
in the request.
*/
await gapi.client.compute.storagePools.insert({ project: "project", zone: "zone",  });

/*
Retrieves a list of storage pools contained within
the specified zone.
*/
await gapi.client.compute.storagePools.list({ project: "project", zone: "zone",  });

/*
Lists the disks in a specified storage pool.
*/
await gapi.client.compute.storagePools.listDisks({ project: "project", storagePool: "storagePool", zone: "zone",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.storagePools.setIamPolicy({ project: "project", resource: "resource", zone: "zone",  });

/*
Sets the labels on a storage pools. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.storagePools.setLabels({ project: "project", resource: "resource", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.storagePools.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Updates the specified storagePool with the data included in the request.
The update is performed only on selected fields included as part
of update-mask. Only the following fields can be modified:
pool_provisioned_capacity_gb, pool_provisioned_iops and
pool_provisioned_throughput.
*/
await gapi.client.compute.storagePools.update({ project: "project", storagePool: "storagePool", zone: "zone",  });

/*
Retrieves an aggregated list of storage pool types.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.storagePoolTypes.aggregatedList({ project: "project",  });

/*
Returns the specified storage pool type.
*/
await gapi.client.compute.storagePoolTypes.get({ project: "project", storagePoolType: "storagePoolType", zone: "zone",  });

/*
Retrieves a list of storage pool types available to the specified
project.
*/
await gapi.client.compute.storagePoolTypes.list({ project: "project", zone: "zone",  });

/*
Retrieves an aggregated list of subnetworks.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.subnetworks.aggregatedList({ project: "project",  });

/*
Deletes the specified subnetwork.
*/
await gapi.client.compute.subnetworks.delete({ project: "project", region: "region", subnetwork: "subnetwork",  });

/*
Expands the IP CIDR range of the subnetwork to a specified value.
*/
await gapi.client.compute.subnetworks.expandIpCidrRange({ project: "project", region: "region", subnetwork: "subnetwork",  });

/*
Returns the specified subnetwork.
*/
await gapi.client.compute.subnetworks.get({ project: "project", region: "region", subnetwork: "subnetwork",  });

/*
Gets the access control policy for a resource. May be empty if no such
policy or resource exists.
*/
await gapi.client.compute.subnetworks.getIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Creates a subnetwork in the specified project using the data
included in the request.
*/
await gapi.client.compute.subnetworks.insert({ project: "project", region: "region",  });

/*
Retrieves a list of subnetworks available to the specified
project.
*/
await gapi.client.compute.subnetworks.list({ project: "project", region: "region",  });

/*
Retrieves an aggregated list of all usable subnetworks in the project.
*/
await gapi.client.compute.subnetworks.listUsable({ project: "project",  });

/*
Patches the specified subnetwork with the data included in the request.
Only certain fields can be updated with a patch request
as indicated in the field descriptions.
You must specify the current fingerprint of the
subnetwork resource being patched.
*/
await gapi.client.compute.subnetworks.patch({ project: "project", region: "region", subnetwork: "subnetwork",  });

/*
Sets the access control policy on the specified resource.
Replaces any existing policy.
*/
await gapi.client.compute.subnetworks.setIamPolicy({ project: "project", region: "region", resource: "resource",  });

/*
Set whether VMs in this subnet can access Google services without assigning
external IP addresses through Private Google Access.
*/
await gapi.client.compute.subnetworks.setPrivateIpGoogleAccess({ project: "project", region: "region", subnetwork: "subnetwork",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.subnetworks.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified TargetGrpcProxy in the given scope
*/
await gapi.client.compute.targetGrpcProxies.delete({ project: "project", targetGrpcProxy: "targetGrpcProxy",  });

/*
Returns the specified TargetGrpcProxy resource in the given scope.
*/
await gapi.client.compute.targetGrpcProxies.get({ project: "project", targetGrpcProxy: "targetGrpcProxy",  });

/*
Creates a TargetGrpcProxy in the specified project in the given scope
using the parameters that are included in the request.
*/
await gapi.client.compute.targetGrpcProxies.insert({ project: "project",  });

/*
Lists the TargetGrpcProxies for a project in the given scope.
*/
await gapi.client.compute.targetGrpcProxies.list({ project: "project",  });

/*
Patches the specified TargetGrpcProxy resource with the data included in
the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.targetGrpcProxies.patch({ project: "project", targetGrpcProxy: "targetGrpcProxy",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetGrpcProxies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves the list of all TargetHttpProxy resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.targetHttpProxies.aggregatedList({ project: "project",  });

/*
Deletes the specified TargetHttpProxy resource.
*/
await gapi.client.compute.targetHttpProxies.delete({ project: "project", targetHttpProxy: "targetHttpProxy",  });

/*
Returns the specified TargetHttpProxy resource.
*/
await gapi.client.compute.targetHttpProxies.get({ project: "project", targetHttpProxy: "targetHttpProxy",  });

/*
Creates a TargetHttpProxy resource in the specified
project using the data included in the request.
*/
await gapi.client.compute.targetHttpProxies.insert({ project: "project",  });

/*
Retrieves the list of TargetHttpProxy resources available
to the specified project.
*/
await gapi.client.compute.targetHttpProxies.list({ project: "project",  });

/*
Patches the specified TargetHttpProxy resource with the data included in
the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.targetHttpProxies.patch({ project: "project", targetHttpProxy: "targetHttpProxy",  });

/*
Changes the URL map for TargetHttpProxy.
*/
await gapi.client.compute.targetHttpProxies.setUrlMap({ project: "project", targetHttpProxy: "targetHttpProxy",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetHttpProxies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves the list of all TargetHttpsProxy resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.targetHttpsProxies.aggregatedList({ project: "project",  });

/*
Deletes the specified TargetHttpsProxy resource.
*/
await gapi.client.compute.targetHttpsProxies.delete({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Returns the specified TargetHttpsProxy resource.
*/
await gapi.client.compute.targetHttpsProxies.get({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Creates a TargetHttpsProxy resource in the specified
project using the data included in the request.
*/
await gapi.client.compute.targetHttpsProxies.insert({ project: "project",  });

/*
Retrieves the list of TargetHttpsProxy resources
available to the specified project.
*/
await gapi.client.compute.targetHttpsProxies.list({ project: "project",  });

/*
Patches the specified TargetHttpsProxy resource with the data included in
the request. This method supports PATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.targetHttpsProxies.patch({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Changes the Certificate Map for TargetHttpsProxy.
*/
await gapi.client.compute.targetHttpsProxies.setCertificateMap({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Sets the QUIC override policy for TargetHttpsProxy.
*/
await gapi.client.compute.targetHttpsProxies.setQuicOverride({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Replaces SslCertificates for TargetHttpsProxy.
*/
await gapi.client.compute.targetHttpsProxies.setSslCertificates({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Sets the SSL policy for TargetHttpsProxy. The SSL policy specifies the
server-side support for SSL features. This affects connections between
clients and the HTTPS proxy load balancer. They do not affect the
connection between the load balancer and the backends.
*/
await gapi.client.compute.targetHttpsProxies.setSslPolicy({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Changes the URL map for TargetHttpsProxy.
*/
await gapi.client.compute.targetHttpsProxies.setUrlMap({ project: "project", targetHttpsProxy: "targetHttpsProxy",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetHttpsProxies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves an aggregated list of target instances.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.targetInstances.aggregatedList({ project: "project",  });

/*
Deletes the specified TargetInstance resource.
*/
await gapi.client.compute.targetInstances.delete({ project: "project", targetInstance: "targetInstance", zone: "zone",  });

/*
Returns the specified TargetInstance resource.
*/
await gapi.client.compute.targetInstances.get({ project: "project", targetInstance: "targetInstance", zone: "zone",  });

/*
Creates a TargetInstance resource in the specified project and zone using
the data included in the request.
*/
await gapi.client.compute.targetInstances.insert({ project: "project", zone: "zone",  });

/*
Retrieves a list of TargetInstance resources available to the specified
project and zone.
*/
await gapi.client.compute.targetInstances.list({ project: "project", zone: "zone",  });

/*
Sets the Google Cloud Armor security policy for the specified target
instance. For more information, seeGoogle
Cloud Armor Overview
*/
await gapi.client.compute.targetInstances.setSecurityPolicy({ project: "project", targetInstance: "targetInstance", zone: "zone",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetInstances.testIamPermissions({ project: "project", resource: "resource", zone: "zone",  });

/*
Adds health check URLs to a target pool.
*/
await gapi.client.compute.targetPools.addHealthCheck({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Adds an instance to a target pool.
*/
await gapi.client.compute.targetPools.addInstance({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Retrieves an aggregated list of target pools.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.targetPools.aggregatedList({ project: "project",  });

/*
Deletes the specified target pool.
*/
await gapi.client.compute.targetPools.delete({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Returns the specified target pool.
*/
await gapi.client.compute.targetPools.get({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Gets the most recent health check results for each IP for the
instance that is referenced by the given target pool.
*/
await gapi.client.compute.targetPools.getHealth({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Creates a target pool in the specified project and region using
the data included in the request.
*/
await gapi.client.compute.targetPools.insert({ project: "project", region: "region",  });

/*
Retrieves a list of target pools available to the specified
project and region.
*/
await gapi.client.compute.targetPools.list({ project: "project", region: "region",  });

/*
Removes health check URL from a target pool.
*/
await gapi.client.compute.targetPools.removeHealthCheck({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Removes instance URL from a target pool.
*/
await gapi.client.compute.targetPools.removeInstance({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Changes a backup target pool's configurations.
*/
await gapi.client.compute.targetPools.setBackup({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Sets the Google Cloud Armor security policy for the specified target pool.
For more information, seeGoogle
Cloud Armor Overview
*/
await gapi.client.compute.targetPools.setSecurityPolicy({ project: "project", region: "region", targetPool: "targetPool",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetPools.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified TargetSslProxy resource.
*/
await gapi.client.compute.targetSslProxies.delete({ project: "project", targetSslProxy: "targetSslProxy",  });

/*
Returns the specified TargetSslProxy resource.
*/
await gapi.client.compute.targetSslProxies.get({ project: "project", targetSslProxy: "targetSslProxy",  });

/*
Creates a TargetSslProxy resource in the specified project using
the data included in the request.
*/
await gapi.client.compute.targetSslProxies.insert({ project: "project",  });

/*
Retrieves the list of TargetSslProxy resources
available to the specified project.
*/
await gapi.client.compute.targetSslProxies.list({ project: "project",  });

/*
Changes the BackendService for TargetSslProxy.
*/
await gapi.client.compute.targetSslProxies.setBackendService({ project: "project", targetSslProxy: "targetSslProxy",  });

/*
Changes the Certificate Map for TargetSslProxy.
*/
await gapi.client.compute.targetSslProxies.setCertificateMap({ project: "project", targetSslProxy: "targetSslProxy",  });

/*
Changes the ProxyHeaderType for TargetSslProxy.
*/
await gapi.client.compute.targetSslProxies.setProxyHeader({ project: "project", targetSslProxy: "targetSslProxy",  });

/*
Changes SslCertificates for TargetSslProxy.
*/
await gapi.client.compute.targetSslProxies.setSslCertificates({ project: "project", targetSslProxy: "targetSslProxy",  });

/*
Sets the SSL policy for TargetSslProxy. The SSL policy specifies the
server-side support for SSL features. This affects connections between
clients and the load balancer. They do not affect the
connection between the load balancer and the backends.
*/
await gapi.client.compute.targetSslProxies.setSslPolicy({ project: "project", targetSslProxy: "targetSslProxy",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetSslProxies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves the list of all TargetTcpProxy resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.targetTcpProxies.aggregatedList({ project: "project",  });

/*
Deletes the specified TargetTcpProxy resource.
*/
await gapi.client.compute.targetTcpProxies.delete({ project: "project", targetTcpProxy: "targetTcpProxy",  });

/*
Returns the specified TargetTcpProxy resource.
*/
await gapi.client.compute.targetTcpProxies.get({ project: "project", targetTcpProxy: "targetTcpProxy",  });

/*
Creates a TargetTcpProxy resource in the specified project using
the data included in the request.
*/
await gapi.client.compute.targetTcpProxies.insert({ project: "project",  });

/*
Retrieves the list of TargetTcpProxy resources
available to the specified project.
*/
await gapi.client.compute.targetTcpProxies.list({ project: "project",  });

/*
Changes the BackendService for TargetTcpProxy.
*/
await gapi.client.compute.targetTcpProxies.setBackendService({ project: "project", targetTcpProxy: "targetTcpProxy",  });

/*
Changes the ProxyHeaderType for TargetTcpProxy.
*/
await gapi.client.compute.targetTcpProxies.setProxyHeader({ project: "project", targetTcpProxy: "targetTcpProxy",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetTcpProxies.testIamPermissions({ project: "project", resource: "resource",  });

/*
Retrieves an aggregated list of target VPN gateways.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.targetVpnGateways.aggregatedList({ project: "project",  });

/*
Deletes the specified target VPN gateway.
*/
await gapi.client.compute.targetVpnGateways.delete({ project: "project", region: "region", targetVpnGateway: "targetVpnGateway",  });

/*
Returns the specified target VPN gateway.
*/
await gapi.client.compute.targetVpnGateways.get({ project: "project", region: "region", targetVpnGateway: "targetVpnGateway",  });

/*
Creates a target VPN gateway in the specified project and region using
the data included in the request.
*/
await gapi.client.compute.targetVpnGateways.insert({ project: "project", region: "region",  });

/*
Retrieves a list of target VPN gateways available to the specified
project and region.
*/
await gapi.client.compute.targetVpnGateways.list({ project: "project", region: "region",  });

/*
Sets the labels on a TargetVpnGateway. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.targetVpnGateways.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.targetVpnGateways.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves the list of all UrlMap resources, regional and global,
available to the specified project.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.urlMaps.aggregatedList({ project: "project",  });

/*
Deletes the specified UrlMap resource.
*/
await gapi.client.compute.urlMaps.delete({ project: "project", urlMap: "urlMap",  });

/*
Returns the specified UrlMap resource.
*/
await gapi.client.compute.urlMaps.get({ project: "project", urlMap: "urlMap",  });

/*
Creates a UrlMap resource in the specified project using
the data included in the request.
*/
await gapi.client.compute.urlMaps.insert({ project: "project",  });

/*
Initiates a cache invalidation operation, invalidating the specified path,
scoped to the specified UrlMap.

For more information, see [Invalidating cached
content](/cdn/docs/invalidating-cached-content).
*/
await gapi.client.compute.urlMaps.invalidateCache({ project: "project", urlMap: "urlMap",  });

/*
Retrieves the list of UrlMap resources available to the specified
project.
*/
await gapi.client.compute.urlMaps.list({ project: "project",  });

/*
Patches the specified UrlMap resource with the data included in the
request. This method supportsPATCH
semantics and uses theJSON merge
patch format and processing rules.
*/
await gapi.client.compute.urlMaps.patch({ project: "project", urlMap: "urlMap",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.urlMaps.testIamPermissions({ project: "project", resource: "resource",  });

/*
Updates the specified UrlMap resource with the data included in the
request.
*/
await gapi.client.compute.urlMaps.update({ project: "project", urlMap: "urlMap",  });

/*
Runs static validation for the UrlMap. In particular, the tests of the
provided UrlMap will be run. Calling this method does NOT create the
UrlMap.
*/
await gapi.client.compute.urlMaps.validate({ project: "project", urlMap: "urlMap",  });

/*
Retrieves an aggregated list of VPN gateways.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.vpnGateways.aggregatedList({ project: "project",  });

/*
Deletes the specified VPN gateway.
*/
await gapi.client.compute.vpnGateways.delete({ project: "project", region: "region", vpnGateway: "vpnGateway",  });

/*
Returns the specified VPN gateway.
*/
await gapi.client.compute.vpnGateways.get({ project: "project", region: "region", vpnGateway: "vpnGateway",  });

/*
Returns the status for the specified VPN gateway.
*/
await gapi.client.compute.vpnGateways.getStatus({ project: "project", region: "region", vpnGateway: "vpnGateway",  });

/*
Creates a VPN gateway in the specified project and region using
the data included in the request.
*/
await gapi.client.compute.vpnGateways.insert({ project: "project", region: "region",  });

/*
Retrieves a list of VPN gateways available to the specified
project and region.
*/
await gapi.client.compute.vpnGateways.list({ project: "project", region: "region",  });

/*
Sets the labels on a VpnGateway. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.vpnGateways.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.vpnGateways.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Retrieves an aggregated list of VPN tunnels.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.vpnTunnels.aggregatedList({ project: "project",  });

/*
Deletes the specified VpnTunnel resource.
*/
await gapi.client.compute.vpnTunnels.delete({ project: "project", region: "region", vpnTunnel: "vpnTunnel",  });

/*
Returns the specified VpnTunnel resource.
*/
await gapi.client.compute.vpnTunnels.get({ project: "project", region: "region", vpnTunnel: "vpnTunnel",  });

/*
Creates a VpnTunnel resource in the specified project and region using
the data included in the request.
*/
await gapi.client.compute.vpnTunnels.insert({ project: "project", region: "region",  });

/*
Retrieves a list of VpnTunnel resources contained in the specified
project and region.
*/
await gapi.client.compute.vpnTunnels.list({ project: "project", region: "region",  });

/*
Sets the labels on a VpnTunnel. To learn more about labels, read theLabeling
Resources documentation.
*/
await gapi.client.compute.vpnTunnels.setLabels({ project: "project", region: "region", resource: "resource",  });

/*
Returns permissions that a caller has on the specified resource.
*/
await gapi.client.compute.vpnTunnels.testIamPermissions({ project: "project", region: "region", resource: "resource",  });

/*
Deletes the specified wire group in the given scope.
*/
await gapi.client.compute.wireGroups.delete({ crossSiteNetwork: "crossSiteNetwork", project: "project", wireGroup: "wireGroup",  });

/*
Gets the specified wire group resource in the given scope.
*/
await gapi.client.compute.wireGroups.get({ crossSiteNetwork: "crossSiteNetwork", project: "project", wireGroup: "wireGroup",  });

/*
Creates a wire group in the specified project in the given scope
using the parameters that are included in the request.
*/
await gapi.client.compute.wireGroups.insert({ crossSiteNetwork: "crossSiteNetwork", project: "project",  });

/*
Lists the wire groups for a project in the given scope.
*/
await gapi.client.compute.wireGroups.list({ crossSiteNetwork: "crossSiteNetwork", project: "project",  });

/*
Updates the specified wire group resource with the data included in the
request. This method supportsPATCH
semantics and usesJSON merge
patch format and processing rules.
*/
await gapi.client.compute.wireGroups.patch({ crossSiteNetwork: "crossSiteNetwork", project: "project", wireGroup: "wireGroup",  });

/*
Retrieves the specified Operations resource.
*/
await gapi.client.compute.zoneFolderOperations.get({ folder: "folder", operation: "operation", zone: "zone",  });

/*
Retrieves a list of Operation resources contained within the specified
folder.
*/
await gapi.client.compute.zoneFolderOperations.list({ folder: "folder", zone: "zone",  });

/*
Deletes the specified zone-specific Operations resource.
*/
await gapi.client.compute.zoneOperations.delete({ operation: "operation", project: "project", zone: "zone",  });

/*
Retrieves the specified zone-specific Operations resource.
*/
await gapi.client.compute.zoneOperations.get({ operation: "operation", project: "project", zone: "zone",  });

/*
Retrieves a list of Operation resources contained within
the specified zone.
*/
await gapi.client.compute.zoneOperations.list({ project: "project", zone: "zone",  });

/*
Waits for the specified Operation resource to return as `DONE`
or for the request to approach the 2 minute deadline, and retrieves the
specified Operation resource. This method waits for no more than the
2 minutes and then returns the current state of the
operation, which might be `DONE` or still in progress.

This method is called on a best-effort basis. Specifically:


    - In uncommon cases, when the server is overloaded, the request might
    return before the default deadline is reached, or might return after zero
    seconds.
   - If the default deadline is reached, there is no guarantee that the
    operation is actually done when the method returns. Be prepared to retry
    if the operation is not `DONE`.
*/
await gapi.client.compute.zoneOperations.wait({ operation: "operation", project: "project", zone: "zone",  });

/*
Retrieves the specified Operations resource.
*/
await gapi.client.compute.zoneOrganizationOperations.get({ operation: "operation", organization: "organization", zone: "zone",  });

/*
Retrieves a list of Operation resources contained within the specified
organization.
*/
await gapi.client.compute.zoneOrganizationOperations.list({ organization: "organization", zone: "zone",  });

/*
Retrieves an aggregated list of all of the queued resources in a project
across all zones.

To prevent failure, Google recommends that you set the
`returnPartialSuccess` parameter to `true`.
*/
await gapi.client.compute.zoneQueuedResources.aggregatedList({ project: "project",  });

/*
Cancels a QueuedResource. Only a resource in ACCEPTED state may be
cancelled.
*/
await gapi.client.compute.zoneQueuedResources.cancel({ project: "project", queuedResource: "queuedResource", zone: "zone",  });

/*
Deletes a QueuedResource. For a QueuedResource in ACCEPTED state, call
cancel on the resource before deleting, to make sure no VMs have been
provisioned and may require cleaning up. For a QueuedResource in
PROVISIONING state the request to delete is registered for execution
following the provisioning.
*/
await gapi.client.compute.zoneQueuedResources.delete({ project: "project", queuedResource: "queuedResource", zone: "zone",  });

/*
Returns the specified QueuedResource resource.
*/
await gapi.client.compute.zoneQueuedResources.get({ project: "project", queuedResource: "queuedResource", zone: "zone",  });

/*
Creates a QueuedResource.
*/
await gapi.client.compute.zoneQueuedResources.insert({ project: "project", zone: "zone",  });

/*
Retrieves the list of QueuedResource resources.
*/
await gapi.client.compute.zoneQueuedResources.list({ project: "project", zone: "zone",  });

/*
Returns the specified Zone resource.
*/
await gapi.client.compute.zones.get({ project: "project", zone: "zone",  });

/*
Retrieves the list of Zone resources available to the specified project.
*/
await gapi.client.compute.zones.list({ project: "project",  });

/*
Deletes a specified zone VM extension policy within a project.
*/
await gapi.client.compute.zoneVmExtensionPolicies.delete({ project: "project", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves details of a specific zone VM extension policy within a project.
*/
await gapi.client.compute.zoneVmExtensionPolicies.get({ project: "project", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });

/*
Retrieves details of a specific VM extension within a project.
*/
await gapi.client.compute.zoneVmExtensionPolicies.getVmExtension({ extensionName: "extensionName", project: "project", zone: "zone",  });

/*
Creates a new zone-level VM extension policy within a project.
*/
await gapi.client.compute.zoneVmExtensionPolicies.insert({ project: "project", zone: "zone",  });

/*
Lists all VM extension policies within a specific zone for a project.
*/
await gapi.client.compute.zoneVmExtensionPolicies.list({ project: "project", zone: "zone",  });

/*
Lists all VM extensions within a specific zone for a project.
This is a read-only API.
*/
await gapi.client.compute.zoneVmExtensionPolicies.listVmExtensions({ project: "project", zone: "zone",  });

/*
Modifies an existing zone VM extension policy within a project.
*/
await gapi.client.compute.zoneVmExtensionPolicies.update({ project: "project", vmExtensionPolicy: "vmExtensionPolicy", zone: "zone",  });
```

For provenance information see [Provenance section on NPM](https://www.npmjs.com/package/@maxim_mazurok/gapi.client.compute-alpha#Provenance:~:text=none-,Provenance,-Built%20and%20signed)
