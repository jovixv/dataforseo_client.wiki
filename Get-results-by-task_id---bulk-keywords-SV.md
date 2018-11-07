# Get results by task_id bulk keywords SV

Original docs can be found at https://docs.dataforseo.com/#get-results-by-task_id46

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php
require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\KeywordsDataApi\Bulk_Keyword_Search_Volume\BulkKeywordSearchVolumeGetResultsByTaskId;


$DFSClient = new DFSClient('Your Login','Your Password');
$model     = new BulkKeywordSearchVolumeGetResultsByTaskId();
$task_id = '123456789';

$completed = $model->setExtraToRequestUrl($task_id)->get(); // if you want add task_id, use ->setExtraToRequestUrl($task_id);

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
