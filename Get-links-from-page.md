# Get links from page

Original docs can be found at https://docs.dataforseo.com/#get-links-from-page

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\OnPageApi\GetLinksFromPage;


$DFSClient = new DFSClient('login','password');
$model     = new GetLinksFromPage();
$task_id   = '123456789';
$page      = "'/relative/page/on/site.html'";

$completed = $model->setExtraToRequestUrl($task_id)->setExtraToRequestUrl($page)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
