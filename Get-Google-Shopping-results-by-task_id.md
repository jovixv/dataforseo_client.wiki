# Get SERP results by task_idGet Google Shopping results by task_id

Original docs can be found at https://docs.dataforseo.com/#get-google-shopping-results-by-task_id

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
use DFSClient\DFSClient;
use DFSClient\Models\MerchantApi\Google_Shopping\GetGoogleShoppingResultsByTaskId;

$DFSClient = new DFSClient('Your Login','Your Password');
$model   = new GetGoogleShoppingResultsByTaskId();
$task_id = "2550748410";

$completed = $model->setExtraToRequestUrl($task_id)->setTimeOut(30)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}

```
