# Get Amazon HTML results by task_id

Original docs can be found at https://docs.dataforseo.com/#get-amazon-html-results-by-task_id

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
use DFSClient\DFSClient;
use DFSClient\Models\MerchantApi\Amazon\GetAmazonHtmlResultsByTaskId;

$DFSClient = new DFSClient('Your Login','Your Password');
$model   = new GetAmazonHtmlResultsByTaskId();
$task_id = "2550748410";

$completed = $model->setExtraToRequestUrl($task_id)->setTimeOut(30)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}

```
