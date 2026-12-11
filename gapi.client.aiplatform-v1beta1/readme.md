# TypeScript typings for Agent Platform API v1beta1

Build, scale, govern, and optimize sophisticated agents and models.
For detailed description please check [documentation](https://cloud.google.com/vertex-ai/).

## Installing

Install typings for Agent Platform API:

```
npm install @types/gapi.client.aiplatform-v1beta1 --save-dev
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
      "gapi.client.aiplatform-v1beta1"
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
  'https://aiplatform.googleapis.com/$discovery/rest?version=v1beta1',
  () => {
    // now we can use:
    // gapi.client.aiplatform
  },
);
```

```typescript
// Deprecated, use discovery document URL, see https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md#----gapiclientloadname----version----callback--
gapi.client.load('aiplatform', 'v1beta1', () => {
  // now we can use:
  // gapi.client.aiplatform
});
```

Don't forget to authenticate your client before sending any request to resources:

```typescript
// declare client_id registered in Google Developers Console
var client_id = '',
  scope = [
    // See, edit, configure, and delete your Google Cloud Vertex AI data and see the email address for your Google Account
    'https://www.googleapis.com/auth/aiplatform',

    // See, edit, configure, and delete your Google Cloud data and see the email address for your Google Account.
    'https://www.googleapis.com/auth/cloud-platform',

    // View your data across Google Cloud services and see the email address of your Google Account
    'https://www.googleapis.com/auth/cloud-platform.read-only',

    // View your Agentspace chat history, including uploaded files and generated reports and visualizations, and interact with the Agentspace assistant on your behalf. Also view the artifacts you access through NotebookLM Enterprise.
    'https://www.googleapis.com/auth/discoveryengine.assist.readwrite',

    // View, edit, create, and delete all your data associated with any Discovery Engine API product, such as Agentspace, Vertex AI Search, or NotebookLM Enterprise, including both end user data and administration or configuration data.
    'https://www.googleapis.com/auth/discoveryengine.readwrite',

    // Interact with Discovery Engine API products, such as Agentspace, Vertex AI Search, or NotebookLM Enterprise, on your behalf. It will also allow the app to view all data that you have access to when you use or interact with a Discovery Engine API product.
    'https://www.googleapis.com/auth/discoveryengine.serving.readwrite',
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

After that you can use Agent Platform API resources: <!-- TODO: make this work for multiple namespaces -->

```typescript
/*
Creates a BatchPredictionJob. A BatchPredictionJob once created will right away be attempted to start.
*/
await gapi.client.aiplatform.batchPredictionJobs.create({});

/*
Gets a BatchPredictionJob
*/
await gapi.client.aiplatform.batchPredictionJobs.get({name: 'name'});

/*
Lists BatchPredictionJobs in a Location.
*/
await gapi.client.aiplatform.batchPredictionJobs.list({});

/*
Creates a Dataset.
*/
await gapi.client.aiplatform.datasets.create({});

/*
Deletes a Dataset.
*/
await gapi.client.aiplatform.datasets.delete({name: 'name'});

/*
Gets a Dataset.
*/
await gapi.client.aiplatform.datasets.get({name: 'name'});

/*
Lists Datasets in a Location.
*/
await gapi.client.aiplatform.datasets.list({});

/*
Updates a Dataset.
*/
await gapi.client.aiplatform.datasets.patch({name: 'name'});

/*
Return a list of tokens based on the input text.
*/
await gapi.client.aiplatform.endpoints.computeTokens({endpoint: 'endpoint'});

/*
Perform a token counting.
*/
await gapi.client.aiplatform.endpoints.countTokens({endpoint: 'endpoint'});

/*
Fetch an asynchronous online prediction operation.
*/
await gapi.client.aiplatform.endpoints.fetchPredictOperation({
  endpoint: 'endpoint',
});

/*
Generate content with multimodal inputs.
*/
await gapi.client.aiplatform.endpoints.generateContent({model: 'model'});

/*

*/
await gapi.client.aiplatform.endpoints.predict({endpoint: 'endpoint'});

/*

*/
await gapi.client.aiplatform.endpoints.predictLongRunning({
  endpoint: 'endpoint',
});

/*
Generate content with multimodal inputs with streaming support.
*/
await gapi.client.aiplatform.endpoints.streamGenerateContent({model: 'model'});

/*
Cancels an interaction.
*/
await gapi.client.aiplatform.interactions.cancel({name: 'name'});

/*
Fully typed proto, unary version of GetInteraction that returns Interaction proto.
*/
await gapi.client.aiplatform.interactions.getPoll({name: 'name'});

/*
Fully typed proto, streaming version of GetInteraction that returns Interaction proto.
*/
await gapi.client.aiplatform.interactions.getStream({name: 'name'});

/*
Downloads a file. The response body is the file's bytes, with the file's own media type as the `Content-Type` and a `Content-Disposition` that names the file. Media is the default and only representation, so no `alt` parameter is needed. A preview sets `processing_config` and gets a rendition of the file in place of the file, such as a PDF of a .pptx: the response body is the rendition, with its own media type as the `Content-Type` and a `Content-Disposition` name that ends in its extension. Without `processing_config` the response is always the stored file.
*/
await gapi.client.aiplatform.media.download({name: 'name'});

/*
Upload a file into a RagCorpus.
*/
await gapi.client.aiplatform.media.upload({parent: 'parent'});

/*
Ingests events for a Memory Bank.
*/
await gapi.client.aiplatform.memoryBanks.ingestEvents({parent: 'parent'});

/*
Starts asynchronous cancellation on a long-running operation. The server makes a best effort to cancel the operation, but success is not guaranteed. If the server doesn't support this method, it returns `google.rpc.Code.UNIMPLEMENTED`. Clients can use Operations.GetOperation or other methods to check whether the cancellation succeeded or whether the operation completed despite cancellation. On successful cancellation, the operation is not deleted; instead, it becomes an operation with an Operation.error value with a google.rpc.Status.code of `1`, corresponding to `Code.CANCELLED`.
*/
await gapi.client.aiplatform.operations.cancel({name: 'name'});

/*
Deletes a long-running operation. This method indicates that the client is no longer interested in the operation result. It does not cancel the operation. If the server doesn't support this method, it returns `google.rpc.Code.UNIMPLEMENTED`.
*/
await gapi.client.aiplatform.operations.delete({name: 'name'});

/*
Gets the latest state of a long-running operation. Clients can use this method to poll the operation result at intervals as recommended by the API service.
*/
await gapi.client.aiplatform.operations.get({name: 'name'});

/*
Lists operations that match the specified filter in the request. If the server doesn't support this method, it returns `UNIMPLEMENTED`.
*/
await gapi.client.aiplatform.operations.list({});

/*
Waits until the specified long-running operation is done or reaches at most a specified timeout, returning the latest state. If the operation is already done, the latest state is immediately returned. If the timeout specified is greater than the default HTTP/RPC timeout, the HTTP/RPC timeout is used. If the server does not support this method, it returns `google.rpc.Code.UNIMPLEMENTED`. Note that this method is on a best-effort basis. It may return the latest state before the specified timeout (including immediately), meaning even an immediate response is no guarantee that the operation is done.
*/
await gapi.client.aiplatform.operations.wait({name: 'name'});

/*
Fetches the configs of publisher models.
*/
await gapi.client.aiplatform.projects.fetchPublisherModelConfig({name: 'name'});

/*
Gets a GenAI cache config.
*/
await gapi.client.aiplatform.projects.getCacheConfig({name: 'name'});

/*
Sets (creates or updates) configs of publisher models. For example, sets the request/response logging config.
*/
await gapi.client.aiplatform.projects.setPublisherModelConfig({name: 'name'});

/*
Updates a cache config.
*/
await gapi.client.aiplatform.projects.updateCacheConfig({name: 'name'});

/*
Async query using a reasoning engine.
*/
await gapi.client.aiplatform.reasoningEngines.asyncQuery({name: 'name'});

/*
Cancels an AsyncQueryReasoningEngine operation.
*/
await gapi.client.aiplatform.reasoningEngines.cancelAsyncQuery({name: 'name'});

/*
Creates a reasoning engine.
*/
await gapi.client.aiplatform.reasoningEngines.create({});

/*
Deletes a reasoning engine.
*/
await gapi.client.aiplatform.reasoningEngines.delete({name: 'name'});

/*
Executes code statelessly.
*/
await gapi.client.aiplatform.reasoningEngines.executeCode({name: 'name'});

/*
Gets a reasoning engine.
*/
await gapi.client.aiplatform.reasoningEngines.get({name: 'name'});

/*
Lists reasoning engines in a location.
*/
await gapi.client.aiplatform.reasoningEngines.list({});

/*
Updates a reasoning engine.
*/
await gapi.client.aiplatform.reasoningEngines.patch({name: 'name'});

/*
Queries using a reasoning engine.
*/
await gapi.client.aiplatform.reasoningEngines.query({name: 'name'});

/*
Streams queries using a reasoning engine.
*/
await gapi.client.aiplatform.reasoningEngines.streamQuery({name: 'name'});

/*
Evaluates a dataset based on a set of given metrics.
*/
await gapi.client.aiplatform.evaluateDataset({});

/*
Evaluates instances based on a given metric.
*/
await gapi.client.aiplatform.evaluateInstances({});

/*
Generates rubrics for a given prompt. A rubric represents a single testable criterion for evaluation. One input prompt could have multiple rubrics This RPC allows users to get suggested rubrics based on provided prompt, which can then be reviewed and used for subsequent evaluations.
*/
await gapi.client.aiplatform.generateInstanceRubrics({});

/*
Retrieves the project for Vertex AI Express Mode.
*/
await gapi.client.aiplatform.vertexExpress.retrieveExpressProject({});

/*
Signs up the user for Vertex AI Express Mode. If the user is already signed up, the existing ExpressProject will be returned.
*/
await gapi.client.aiplatform.vertexExpress.signUp({});
```

For provenance information see [Provenance section on NPM](https://www.npmjs.com/package/@maxim_mazurok/gapi.client.aiplatform-v1beta1#Provenance:~:text=none-,Provenance,-Built%20and%20signed)
