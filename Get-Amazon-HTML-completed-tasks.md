# Get Amazon HTML completed taskss

Original docs can be found at https://docs.dataforseo.com/#get-amazon-html-completed-tasks

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\MerchantApi\Amazon\GetAmazonHtmlCompletedTasks;

$DFSClient = new DFSClient('Your Login','Your Password');
$model = new GetAmazonHtmlCompletedTasks();

$completed = $model->get(); // if you want add task_id, use ->setExtraToRequestUrl($task_id);

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}


```
