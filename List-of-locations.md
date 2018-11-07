# List of locations

Original docs can be found at https://docs.dataforseo.com/#list-of-locations

Method: **get()** - calls api and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

```php

require_once '../../../vendor/autoload.php';

use DFSClient\DFSClient;
Use DFSClient\Models\CommonApi\ListOfLocations;


$DFSClient = new DFSClient('login','password');
$model     = new ListOfLocations();
$country_iso_code = 'US';

$completed = $model->setExtraToRequestUrl($country_iso_code )->get();

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```
