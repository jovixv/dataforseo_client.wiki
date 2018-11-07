# Get images on page

Original docs can be found at https://docs.dataforseo.com/#get-images-on-page

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\OnPageApi\GetImagesOnPage;


$DFSClient = new DFSClient('login','password');
$model     = new GetImagesOnPage();
$task_id   = '123456789';
$page = "'/page/on/site.html'";

$completed = $model->setExtraToRequestUrl($task_id)->setExtraToRequestUrl($page)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
