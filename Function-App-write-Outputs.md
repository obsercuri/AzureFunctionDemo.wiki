# Create an Output Binding

## Create an new function 

Add again with a click on the "+" icon

Let's repeat what we did in the preceding unit to add an Azure Cosmos DB input binding.

1. Make sure our new function, add-bookmark, is selected in the Functions list.
2. Select Integrate in the left pane to open the integration tab.
3. Select New Input in the Inputs column to display the list of all possible input binding types.
4. Select Azure Cosmos DB in the list, followed by Select.

![](https://github.com/obsercuri/AzureFunctionDemo/blob/master/images/input_binding_cos.png)

## Add two output binding to the function

Create the connection to the Cosmos DB
![](https://github.com/obsercuri/AzureFunctionDemo/blob/master/images/output_binding_cos.png)

Now we want to write the new entry to a Queue in this example we won't do anything with it. But from there you could trigger another function and use the queue entry to do something.

Create a new Output Binding for the Storage Account:
![](https://github.com/obsercuri/AzureFunctionDemo/blob/master/images/output_binding_storage_queue.png)

> IMPORTANT: To add the storage account click on new and choose the storage which you created at the beginning with the function app


## Add the [code](https://github.com/obsercuri/AzureFunctionDemo/blob/master/add-bookmark.js) the the function



