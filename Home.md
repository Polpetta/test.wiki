## Classes

<dl>
<dt><a href="#Database">Database</a></dt>
<dd><p>Created by davide on 04/01/17.</p>
</dd>
<dt><a href="#RedditController">RedditController</a></dt>
<dd><p>Reddit controller. This class takes events from the view and purge all
the already processed posts. If there is a new post, it will emit an event.</p>
</dd>
<dt><a href="#RedditController">RedditController</a></dt>
<dd></dd>
<dt><a href="#RedditModel">RedditModel</a></dt>
<dd><p>Reddit model. This, for the moment, it&#39;s an empty class.</p>
</dd>
<dt><a href="#RedditView">RedditView</a></dt>
<dd><p>Fetch the data from Reddit and sends event every polling interval.</p>
</dd>
<dt><a href="#RedditView">RedditView</a></dt>
<dd></dd>
<dt><a href="#Config">Config</a></dt>
<dd><p>Created by davide on 29/12/16.</p>
</dd>
<dt><a href="#RedditDataHandler">RedditDataHandler</a></dt>
<dd><p>Created by davide on 04/01/17.</p>
</dd>
</dl>

<a name="Database"></a>

## Database
Created by davide on 04/01/17.

**Kind**: global class  
<a name="RedditController"></a>

## RedditController
Reddit controller. This class takes events from the view and purge all
the already processed posts. If there is a new post, it will emit an event.

**Kind**: global class  

* [RedditController](#RedditController)
    * [new RedditController(subredditName, pollingTime)](#new_RedditController_new)
    * [._checkNews(listOfNews)](#RedditController+_checkNews) ℗
    * [.getNewPosts()](#RedditController+getNewPosts)

<a name="new_RedditController_new"></a>

### new RedditController(subredditName, pollingTime)
The RedditController constructor.


| Param | Type | Description |
| --- | --- | --- |
| subredditName | <code>string</code> | Subreddit name where fetch the posts |
| pollingTime | <code>int</code> | Interval in milliseconds between every fetch |

<a name="RedditController+_checkNews"></a>

### redditController._checkNews(listOfNews) ℗
This private method that checks if there are new posts. In order to achieve
this it uses a database as a cache, where it stores the post's id. If
the id isn't in the database an event is triggered, because this is a
new post.
In order to work properly it needs to use two promises: the first is to
check if the id is already in the database, the second to add if it's
not present, finally triggering a new event.
The event is a 'incomingPost' event, and it'll contain a object that
it's the new post. In order to speed up the post processing, some not
useful fields are deleted.

**Kind**: instance method of <code>[RedditController](#RedditController)</code>  
**Access:** private  

| Param | Type | Description |
| --- | --- | --- |
| listOfNews | <code>Promise</code> | A list of news fetched from Reddit |

<a name="RedditController+getNewPosts"></a>

### redditController.getNewPosts()
This method will subscribe to the view, in particular to the 'newPosts'
event and it'll start the polling from Reddit.

**Kind**: instance method of <code>[RedditController](#RedditController)</code>  
<a name="RedditController"></a>

## RedditController
**Kind**: global class  

* [RedditController](#RedditController)
    * [new RedditController(subredditName, pollingTime)](#new_RedditController_new)
    * [._checkNews(listOfNews)](#RedditController+_checkNews) ℗
    * [.getNewPosts()](#RedditController+getNewPosts)

<a name="new_RedditController_new"></a>

### new RedditController(subredditName, pollingTime)
The RedditController constructor.


| Param | Type | Description |
| --- | --- | --- |
| subredditName | <code>string</code> | Subreddit name where fetch the posts |
| pollingTime | <code>int</code> | Interval in milliseconds between every fetch |

<a name="RedditController+_checkNews"></a>

### redditController._checkNews(listOfNews) ℗
This private method that checks if there are new posts. In order to achieve
this it uses a database as a cache, where it stores the post's id. If
the id isn't in the database an event is triggered, because this is a
new post.
In order to work properly it needs to use two promises: the first is to
check if the id is already in the database, the second to add if it's
not present, finally triggering a new event.
The event is a 'incomingPost' event, and it'll contain a object that
it's the new post. In order to speed up the post processing, some not
useful fields are deleted.

**Kind**: instance method of <code>[RedditController](#RedditController)</code>  
**Access:** private  

| Param | Type | Description |
| --- | --- | --- |
| listOfNews | <code>Promise</code> | A list of news fetched from Reddit |

<a name="RedditController+getNewPosts"></a>

### redditController.getNewPosts()
This method will subscribe to the view, in particular to the 'newPosts'
event and it'll start the polling from Reddit.

**Kind**: instance method of <code>[RedditController](#RedditController)</code>  
<a name="RedditModel"></a>

## RedditModel
Reddit model. This, for the moment, it's an empty class.

**Kind**: global class  
<a name="RedditView"></a>

## RedditView
Fetch the data from Reddit and sends event every polling interval.

**Kind**: global class  

* [RedditView](#RedditView)
    * [new RedditView(subredditName, pollingInterval, redditModel)](#new_RedditView_new)
    * [._getNewPosts()](#RedditView+_getNewPosts) ⇒ <code>Promise</code> ℗
    * [.startPolling()](#RedditView+startPolling)

<a name="new_RedditView_new"></a>

### new RedditView(subredditName, pollingInterval, redditModel)
Construct a RedditView object.


| Param | Type | Description |
| --- | --- | --- |
| subredditName | <code>string</code> | Subreddit name where fetch the posts |
| pollingInterval | <code>int</code> | Interval in milliseconds between every fetch |
| redditModel | <code>[RedditModel](#RedditModel)</code> | A redditModel |

<a name="RedditView+_getNewPosts"></a>

### redditView._getNewPosts() ⇒ <code>Promise</code> ℗
It get new posts from reddit of a given subreddit.

**Kind**: instance method of <code>[RedditView](#RedditView)</code>  
**Returns**: <code>Promise</code> - - The promise with new posts data  
**Access:** private  
<a name="RedditView+startPolling"></a>

### redditView.startPolling()
Start the reddit polling with a given polling interval. At the end of the
interval a event is emitted. The event name is 'newPosts'.
The argument that the event send it's a promise with a list of posts.

**Kind**: instance method of <code>[RedditView](#RedditView)</code>  
<a name="RedditView"></a>

## RedditView
**Kind**: global class  

* [RedditView](#RedditView)
    * [new RedditView(subredditName, pollingInterval, redditModel)](#new_RedditView_new)
    * [._getNewPosts()](#RedditView+_getNewPosts) ⇒ <code>Promise</code> ℗
    * [.startPolling()](#RedditView+startPolling)

<a name="new_RedditView_new"></a>

### new RedditView(subredditName, pollingInterval, redditModel)
Construct a RedditView object.


| Param | Type | Description |
| --- | --- | --- |
| subredditName | <code>string</code> | Subreddit name where fetch the posts |
| pollingInterval | <code>int</code> | Interval in milliseconds between every fetch |
| redditModel | <code>[RedditModel](#RedditModel)</code> | A redditModel |

<a name="RedditView+_getNewPosts"></a>

### redditView._getNewPosts() ⇒ <code>Promise</code> ℗
It get new posts from reddit of a given subreddit.

**Kind**: instance method of <code>[RedditView](#RedditView)</code>  
**Returns**: <code>Promise</code> - - The promise with new posts data  
**Access:** private  
<a name="RedditView+startPolling"></a>

### redditView.startPolling()
Start the reddit polling with a given polling interval. At the end of the
interval a event is emitted. The event name is 'newPosts'.
The argument that the event send it's a promise with a list of posts.

**Kind**: instance method of <code>[RedditView](#RedditView)</code>  
<a name="Config"></a>

## Config
Created by davide on 29/12/16.

**Kind**: global class  
<a name="RedditDataHandler"></a>

## RedditDataHandler
Created by davide on 04/01/17.

**Kind**: global class  
