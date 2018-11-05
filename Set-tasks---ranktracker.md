# Setting Rank Tasks

Original docs can be found at https://docs.dataforseo.com/?php#setting-rank-tasks

**Attention**
Please notice that the **get()** method **isn't used**. The static call ::getAfterMerge() is used instead. Note that **the first setOpt() call should be static**

Method: **::getAfterMerge($pool)** - creates a single payload out of the list of objects, makes a single call to the API, whereas the payload contains arrays with postIds or without, and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

### Use case with several arrays in the payload.

```php

require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\RankTrackerApi\SettingRankTasks;


$DFSClient = new DFSClient('Your Login','Your Password');
$model     = new SettingRankTasks();

$pool=[]; // array with objects.

for($i=0; $i<3; $i++){
  $pool[] = $model::setOpt('site', 'dataforseo.com'.$i)
        ->setOpt('se_id', 22 )
        ->setOpt('loc_id', 1006886)
        ->setOpt('key_id', 62845222)
        ->setPostId($i); //- you can use postId method, if you want set custom id for payload array.
}


// run request to api.
$completed = SettingRankTasks::getAfterMerge($pool);

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}
```        