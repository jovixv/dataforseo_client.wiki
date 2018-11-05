Amazon API provides TOP100 results from Amazon results pages based on a keyword (product). Moreover, you can get HTML of results pages by using Amazon HTML API. Using the Amazon ASIN for a particular product you can get a full list of ASINs assigned to different modifications of this product (ASIN is the unique identifier of a product assigned by Amazon).

The operating principle of the Amazon API is similar to that of the Rank Tracker API. The main difference is that with Amazon API you don’t receive all completed results at once. What you receive is a list of task_id of completed results, so each result should be requested separately using its task_id. This is due to huge amounts of data included in each Amazon API task.
Tasks with higher priority are processed faster. Therefore, the delivery of such results takes less time.

***

### Amazon 
* [Set Amazon tasks](https://github.com/jovixv/dataforseo_client/wiki/Set-Amazon-tasks)
* [Get Amazon completed tasks](https://github.com/jovixv/dataforseo_client/wiki/Get-Amazon-completed-tasks)
* [Get Amazon results by task_id](https://github.com/jovixv/dataforseo_client/wiki/Get-Amazon-results-by-task_id)
### Amazon HTML
* [Set Amazon HTML tasks](https://github.com/jovixv/dataforseo_client/wiki/Set-Amazon-HTML-tasks)
* [Get Amazon HTML completed tasks](https://github.com/jovixv/dataforseo_client/wiki/Get-Amazon-HTML-completed-tasks)
* [Get Amazon HTML results by task_id](https://github.com/jovixv/dataforseo_client/wiki/Get-Amazon-HTML-results-by-task_id)
### Amazon ASIN
* [Set Amazon ASIN tasks](https://github.com/jovixv/dataforseo_client/wiki/Set-Amazon-ASIN-tasks)
* [Get Amazon ASIN completed tasks](https://github.com/jovixv/dataforseo_client/wiki/Get-Amazon-ASIN-completed-tasks)
* [Get Amazon ASIN results by task_id](https://github.com/jovixv/dataforseo_client/wiki/Get-Amazon-ASIN-results-by-task_id)

