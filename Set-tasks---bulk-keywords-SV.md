# Set tasks bulk keywords SV

Original docs can be found at https://docs.dataforseo.com/#set-task44

**Attention**
Please notice that the **get()** method **isn't used**. The static call ::getAfterMerge() is used instead. Note that **the first setOpt() call should be static**

Method: **::getAfterMerge($pool)** - creates a single payload out of the list of objects, makes a single call to the API, whereas the payload contains arrays with postIds or without, and returns an object [ResponseCollection](https://github.com/jovixv/dataforseo_client/wiki/ResponseCollection)

### Use case with several arrays in the payload.

```php


require_once '../vendor/autoload.php';

use DFSClient\DFSClient;
use DFSClient\Models\KeywordsDataApi\Bulk_Keyword_Search_Volume\BulkKeywordSearchVolumeSetTask;

$DFSClient = new DFSClient('igrolan@gmail.com', '8CKHKXM8YnGoFJfr');
$model     = new BulkKeywordSearchVolumeSetTask();

$pool=[]; // array with objects.

for($i=0; $i<3; $i++){
    $pool[] = $model::setOpt('language', 'en')
        ->setOpt('loc_name_canonical', 'United States')
        ->setOpt('pingback_url' ,'https://your-server.com/your_pingback_url.php?task_id=$task_id&post_id=$post_id')
        ->setOpt('keys', ['seo', 'dataforseo'])
        ->setPostId($i); //- you can use postId method, if you want set custom id for payload array.
}

// run request to api.
$completed = BulkKeywordSearchVolumeSetTask::getAfterMerge($pool);

if (!$completed->isSuccessful())
    dd($completed);

foreach ($completed as $key=>$item){
    dump($item);
}

```        