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

## Add Example Data to Cosmos DB

We've defined a container in our database called Bookmarks. We want to store a URL and ID in each item, like a list of web page bookmarks.

You'll add data to the new container using Data Explorer.

In Data Explorer, the new database appears in the Containers pane. Expand the func-io-learn-db database, expand the Bookmarks collection, select Items, and then select New Item.

Replace the default content of the new item with the following JSON.

```JSON
{
    "id": "docs",
    "url": "https://docs.microsoft.com/azure"
}
```

Add at least five different more web pages you would like to have in your DB.
We will later access these values by a Azure Function, so choose id which is easy to remember.

## Add a Function in your Function App

Now we want to access the Cosmos DB, through an Input Binding in your Function

Create a new Function:

![](https://github.com/obsercuri/AzureFunctionDemo/blob/master/images/addfunction_inportal.png)

You can name it how ever you want. Leave the authentication at function level

Now go to the "Integrate" section of your newly created Function:
![](https://github.com/obsercuri/AzureFunctionDemo/blob/master/images/integrate.png)

Add a new Input:
![](https://github.com/obsercuri/AzureFunctionDemo/blob/master/images/input_binding_cos.png)

IMPORTANT: Click on "new" next to _Azure Cosmos DB account connection_ 
-> Select subscription and the created Cosmos DB account

## Add the [code](https://github.com/obsercuri/AzureFunctionDemo/blob/master/find-bookmark.js) to the Azure Function
```JavaScript
module.exports = function (context, req) {
    
    const bookmark = context.bindings.bookmark
    
    if(bookmark){
            context.res = {
            body: { "url": bookmark.url },
            headers: {
            'Content-Type': 'application/json'
            }
        };
    }
    else {
        
        context.res = {
            status: 404,
            body : "No bookmarks found",
            headers: {
            'Content-Type': 'application/json'
            }
        };
    }

    context.done();
};
```

## Try it out
1. Select Get function URL at the top right, select default (Function key), and then select Copy to copy the function's URL.
2. Paste the function URL you copied into your browser's address bar. Add the query string value &id=docs to the end of this URL and press the Enter key on your keyboard to execute the request. You should see a response that includes a URL to that resource.
3. Replace &id=docs with &id=missing, and observe the response.