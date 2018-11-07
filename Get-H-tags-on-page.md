# Get H tags on page

Original docs can be found at https://docs.dataforseo.com/#get-h-tags-on-page

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\OnPageApi\GetHTagsOnPage;


$DFSClient = new DFSClient('login','password');
$task_id   = '123456789';
$page = "'/page/on/site.html'";

$completed = $model->setExtraToRequestUrl($task_id)->setExtraToRequestUrl($page)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
