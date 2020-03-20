# Welcome to the AzureFunctionDemo

Create a Function and a CosmosDB

## Function App

| Property | Value | Description |
|----------|:-----:|------------:|
| Function App name| Globally unique name| Name that identifies your new function app. Valid characters are a-z, 0-9, and -|
| Publish| Code| Option to publish code files or a Docker container.|
| Runtime Stack| Node.js| The sample code in this module is written in JavaScript.|
| Region | West Europe | nearest to you |

## Cosmos DB

| Property      | Value         | Description|
| ------------- |:-------------:| ----------:|
| Account name  | globally uniq.| unique name to identify this Azure Cosmos DB  |
| API     | Core SQL | Possibilities: SQL (document database), Gremlin (graph database), MongoDB, Azure Table, Cassandra |
| Location | West Europe      |  nearest to you |

### Add a Cosmos DB - Document Container

1. Go to Azure Cosmos DB
2. Select Data Explorer -> new container
3. Add these values:

| Property      | Value         | Description|
| ------------- |:-------------:| ----------:|
| Database ID  | func-io-learn-db | Database names must contain from 1 through 255 characters  |
| Container ID | Bookmarks	| Enter Bookmarks as the name for our new collection. |
| Partition key | /id     |  nearest to you |


