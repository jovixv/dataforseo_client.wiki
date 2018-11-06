# Get Amazon ASIN completed tasks

Original docs can be found at https://docs.dataforseo.com/#get-amazon-asin-completed-tasks

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
use DFSClient\DFSClient;
use DFSClient\Models\MerchantApi\Amazon\GetAmazonAsinCompletedTasks;

$DFSClient = new DFSClient('Your Login','Your Password');
$model   = new GetAmazonAsinCompletedTasks();

$completed = $model->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}

```
