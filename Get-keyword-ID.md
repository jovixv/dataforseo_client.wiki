# Get keyword ID

Original docs can be found at https://docs.dataforseo.com/#get-keyword-id

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
Use DFSClient\Models\CommonApi\GetKeywordId;


$DFSClient = new DFSClient('login','password');
$model     = new GetKeywordId();
$keyword = 'seo';

$completed = $model->setExtraToRequestUrl($keyword)->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
