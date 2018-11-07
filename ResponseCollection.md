ResponseCollection is an object responsible for data processing after execution of the HTTP request. 

It's returned after you call the following methods: get(), getAfterMerge()

At the moment only two behaviors of this class can be singled out: 

1. After obtaining json, the **response** property is assigned with a decoded json, but you don't have to always call the response since the class is using a magical method __get(), which directly calls the response property. That allows calling this object with the decoded json DFS. However, it's not a mandatory condition, so you can use the response instead.  

2. The second feature is the implementation of Traversable in the form of the ItteratorAgregate, which means that while passing the parameter by this object for each cycle, you will be getting the main result of the selected API. By default, the path to this data is set in each model by the mandatory $pathToMainData parameter. If you want to set your own path, use the setPathToMainData(), which we described in the Abstract Model, but you must call it before choosing the get() or getAfterMerge methods.