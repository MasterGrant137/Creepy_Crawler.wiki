# Backend Nesting Error
## Error
```shell
events.js:292
      throw er; // Unhandled 'error' event
      ^
Error [ERR_STREAM_WRITE_AFTER_END]: write after end
    at writeAfterEnd (_http_outgoing.js:668:15)
    at ServerResponse.end (_http_outgoing.js:789:7)
    at ServerResponse.end (/Users/alejandrogrant/Desktop/code_playgrounds/app-acad-projects/key_projects_aa/Creepy_Crawler/react-app/node_modules/compression/index.js:107:21)
    at ProxyServer.<anonymous> (/Users/alejandrogrant/Desktop/code_playgrounds/app-acad-projects/key_projects_aa/Creepy_Crawler/react-app/node_modules/react-dev-utils/WebpackDevServerUtils.js:345:9)
    at ProxyServer.emit (/Users/alejandrogrant/Desktop/code_playgrounds/app-acad-projects/key_projects_aa/Creepy_Crawler/react-app/node_modules/eventemitter3/index.js:210:27)
    at ClientRequest.proxyError (/Users/alejandrogrant/Desktop/code_playgrounds/app-acad-projects/key_projects_aa/Creepy_Crawler/react-app/node_modules/http-proxy/lib/http-proxy/passes/web-incoming.js:165:18)
    at ClientRequest.emit (events.js:315:20)
    at Socket.socketErrorListener (_http_client.js:469:9)
    at Socket.emit (events.js:315:20)
    at emitErrorNT (internal/streams/destroy.js:106:8)
Emitted 'error' event on ServerResponse instance at:
    at writeAfterEndNT (_http_outgoing.js:727:7)
    at processTicksAndRejections (internal/process/task_queues.js:81:21) {
  code: 'ERR_STREAM_WRITE_AFTER_END'
}
```
## Solution
This is the second time I ran into this error, last time was with AWS when I included application/json in the header for my file transfer to my backend (before I embedded the request in formData with other input values). It shut down my entire frontend after being hit just like before; however, this time it was attributed to the structure of my backend routes. I nested all the conditions in my edit route in a manner that was returning something unexpected to my frontend store. So, what I did was reorganize my backend routes so that instead of nesting every condition inside of a higher order condition and returning errors if any of those internal conditions were not met, I paired each error return with its negative condition and returned if that negative condition was met. This solved the issue and made the code far clearer and open to maintenance. 

For reference, instead of doing:
```py
if a in b:
    do something = c
return { 'error': 'unsuccessful' }
    if c in d:
        do something = e
    return { 'error': 'unsuccessful' }
```
I did the following:

```py
if a not in b:
    return { 'error': 'unsuccessful' }

do something = c
if c not in d:
    return { 'error': 'unsuccessful' }
```
---
# Trouble Deploying to Heroku
## Context
+ As I was cleaning up my directory structure, I noticed superfluous node_modules folders in my project root. After deleting them, other errors started to arise, locally and when trying to deploy. I tried several things but finally one error gave me steps to follow in my frontend console:

```shell
To fix the dependency tree, try following the steps below in the exact order:

  1. Delete package-lock.json (not package.json!) and/or yarn.lock in your project folder.
  2. Delete node_modules in your project folder.
  3. Remove "eslint" from dependencies and/or devDependencies in the package.json file in your project folder.
  4. Run npm install or yarn, depending on the package manager you use.
```
---
# Getting ESLint to Work
## Question
+ How do I get ESlint to run in my chosen directory? 
    + I did `npm install —save-dev eslint` and `npx eslint —init`, then configured the *eslintrc.json* in my root but all I have are the warnings that come with the VSCode ESlint extension. The rules I set up in that *eslintrc.json* only work in my top-most directory, not my react-app.
## Answer
+ I deleted all *package.json* files in my root (they had only been created in a previous unsuccessful attempt to get it to work in all directories and were unnecessary bloat), solely keeping the extension on my IDE (VSCode) and then I made a file in my root called `.eslintrc.json`. Next I placed the following code and the linter immediately picked it up and started abiding by the style guide I picked:
  ```json
  {
    "extends": ["airbnb-base"]
  }
  ```
---
# History Order Bug

*CRUD — create, read, update, delete*

*backend routes*
<br>
![backend_routes](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_order_bug_images/backend_routes.png)

At this point, my object is this in the backend:

![backend_terminal](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_order_bug_images/backend_terminal.png)

It's a list of 87 entries ordered how I would like. It is then parsed by json on the frontend here:

![frontend_routes](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_order_bug_images/backend_terminal.png)

The order and functional structure is maintained, the only visible difference being that the indices are visible in the frontend console:

![frontend_console](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_order_bug_images/frontend_console_1.png)

Where the data finally loses its order is in the READ_HISTORY case of my history reducer:

![history_reducer](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_order_bug_images/history_reducer.png)

The data is now ordered by index:

![frontend_console_2](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_order_bug_images/frontend_console_2.png)
<br>
It will also appear as such in my state.

The conundrum is the following:
I need to have my indices match the ids for the sake of O(1) lookup time for my patch and delete operations. So, albeit I have been able to maintain the order of the data by spreading entries and newState in my READ_HISTORY case:  `return {...entries,...newState}` instead of using a forEach method, the result is only beneficial for my read operation. 

As you'll see in the following picture, the re-indexing kills any instant lookup time chances:

![frontend_console_3](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_order_bug_images/frontend_console_3.png)

**What I wanted:**
+ O(1) lookup time for UD operations
+ custom ordered backend data
+ minimal dispatches 

**Thought I could:**
+  eliminate the delete and update cases from my switch (they won’t be altering the frontend directly)
+ spread my entries into new state (to preserve the backend ordered data)
+ trigger refresh upon after redirecting to target page 

**Issue that arose:**
+ lost all seamless rendering, had to rely heavily on refresh to update state

## First Fix
+ I made a cached reference object in history_store.js which finally gave a key reference for my UD operations, allowing for O(1) lookup.
    + It prevents me from having to refresh my entire DOM every time an entry is deleted
    + As mentioned, my update operation can seamlessly change a clicked element's data but the order of all the elements on the DOM can only be changed on refresh since that information is coming from the thunk belonging to the read operation.
    + In this instance, the O(1) lookup time is overshadowed by the fact that I refresh upon redirect, so by the time one goes back to history, everything is ordered properly.

## Solution
+ I made my backend return more. Instead of creating a reference object on the frontend to manipulate the DOM then refreshing anytime the history page was accessed to prevent from duplicate key errors in React, I just dispatched the newly ordered content for each CRUD operation. 
+ The database is already being manipulated, all that was added was a more general query to grab all of the entries afterward and a return that type-casted the all the ordered entries into a dictionary as opposed to merely a success message (for `DELETE`) or an individual entry (for `UPDATE` and `CREATE`). `READ` was already outfitted for this activity. This eliminated the following:
    + all window refreshed when accessing history
    + reference object for CRUD operations
    + entry data updates but history does not reorganize

+ The previous way was giving the illusion of a dynamic page by manipulating the DOM directly and refreshing it right before it was re-accessed (e.g., by a search entry being added or by clicking to another page on the site and clicking back). This destroyed any performance benefit the reference object offered and detracted from the UX.
+ In conclusion, the solution to my initial conundrum was to manipulate my backend as usual (e.g., send delete request, have db delete) but return a more thorough response to my frontend (i.e., all entries instead of merely one entry or a success message) for dispatch.
    + One can see how substantial this development was for my application as it eliminated the last of page refreshes governing my site's core functionality (only present for 500 internal server errors now)—a true boon to my application's performance, the user experience, and code readability.

For reference, my history reducer went from:
```js
const initialState = {}
let newState;
let historyCache = {};

export const historyReducer = (state = initialState, action) => {
    newState = {...state};
    switch (action.type) {
        case CREATE_HISTORY:
            const entry = action.payload.history;
            newState[entry.id] = entry;
            return newState;
        case READ_HISTORY:
            const entries = action.payload.history;
            entries.forEach((entry, idx) => historyCache[entry.id] = idx)
            return {...entries,...newState};
        case UPDATE_HISTORY:
            const updateEntry = action.payload.history;
            newState[historyCache[updateEntry.id]].updated_at = updateEntry['updated_at'];
            newState[historyCache[updateEntry.id]].tz = updateEntry.tz;
            newState[historyCache[updateEntry.id]].tz_abbrev = updateEntry['tz_abbrev']
            return newState;
        case DELETE_HISTORY:
            const entryID = action.payload;
            delete newState[historyCache[entryID]];
            return newState;
        default:
            return state;
    }
}
```
to the following:
```js
const initialState = {};

export const historyReducer = (state = initialState, action) => {
    switch (action.type) {
    case CRUD_HISTORY: {
        const entries = action.payload.history;
        return { ...entries };
    }
    default:
        return state;
    }
};
```
---
# History Entry Bug
**Error Type:** Semantic

**Top-Level Description**: My search is not being logged to my database's history table.

+ [Bug Manifestation](#bug-manifestation)
+ [Possible Bug Origin](#possible-bug-origin)

**Frontend**

The entry is made here
*frontend_display*
<br>
![frontend_display](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/frontend_display.png)

I send the relevant data from my search form's onChange event and dispatch in my searchHandler function
*frontend_search_page_component*
<br>
![frontend_search_page_component](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/frontend_display.png)


It's sent to my store and processed by my thunk and reducer
*frontend_history_thunk*
<br>
![frontend_history_thunk](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/frontend_history_thunk.png)

*frontend_history_reducer*
<br>
![frontend_history_reducer](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/frontend_history_reducer.png)

By this point, I'm receiving all the values I expect. Initially, I faced an issue with new Date() unexpectedly returning an object albeit appearing as a string; however, that was rectified. Here is what my console looks like:

*frontend_console*
<br>
![frontend_console](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/frontend_console.png)

**Backend**

### Bug Manifestation
This route is hit:

*backend_history_routes*
<br>
![backend_history_routes](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/backend_history_routes.png)

The print statement doesn't make it inside of the conditional, as evinced in my terminal:

*backend_terminal*
<br>
![backend_terminal](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/backend_terminal.png)
This makes me think that the form may not be validating as expected.

### Possible Bug Origin
The route summons the following form:

*backend_search_form*
<br>
![backend_search_form](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/backend_search_form.png)

Here are relevant snippets from my database tables:

*backend_histories_table*
<br>
![backend_histories_table](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/backend_histories_table.png)

*backend_users_table*
<br>
![backend_users_table](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/problem_solving_images/history_entry_bug_images/backend_users_table.png)

### Solution
+ csrf token in routes
    + or can't post
+ trailing slash in store request
    + prevented need to use `strict_slashes=False`
      to address Flask trailing comma error
+ keys dispatched in search page must match backend route and form keys
    + or can't post
+ headers in post
    + or can't post
+ visit needs to allow null
    + or can't post
---
# Heroku Auto Deploy Bug

## Solution

I migrated my db to Heroku again and got GitHub actions in order:

```shell
heroku run -a creepy-crawler-1 flask seed undo
heroku run -a creepy-crawler-1 flask db migrate
heroku run -a creepy-crawler-1 flask db upgrade
heroku run -a creepy-crawler-1 flask seed all
```

```
GitHub Actions
	- Repo key
	- Block of code for yml
```
---
# AWS Integration Bug
## Questions and Answers

**Q1**: Logging formData directly prints an empty object. How do I check if I appended to formData correctly if it's not serializable?
**A1**: 
```js
for (let key of formData.values()) {
    console.log(key);
}
```

**Q2**: My request is dying between my frontend and backend. How do I rectify the following errors, the latter which shuts down my entire frontend server?
```shell
Could not proxy request /creepycrawler/users/2 from localhost:3000 to http://localhost:5000

Error [ERR_STREAM_WRITE_AFTER_END]: write after end 
```
**A2**:
```js
/* 
Remove this from your requesting thunk.
The form data has its content type
(e.g., image/jpg) so this throws it off.
*/
headers: {
    'Content-Type': 'application/json'
},
```

**Q3**: How do I fix the error `hex attribute doesn't exist on uuid4`?
**A3**: In s3_helpers.py, invoke uuid4 (i.e., `uuid.uuid4().hex`).

**Q4**: How do I fix the following error?
```shell
An error occurred (InvalidAccessKeyId) when calling the PutObject
operation: The AWS Access Key Id you provided does not exist in
our records.
```
**A4**:
+ Change `Block public access (bucket settings)` in `Permissions` section of s3 bucket to the following.
	```
	Block all public access
		Off
	Block public access to buckets and objects granted through new access control lists (ACLs)
		Off
	Block public access to buckets and objects granted through any access control lists (ACLs)
		Off
	Block public access to buckets and objects granted through new public bucket or access point policies
		Off
	Block public and cross-account access to buckets and objects through any public bucket or access point policies
		Off
	```
+ Change `Bucket policy` settings, also located in `Permissions` section of s3 bucket to the following.
	```json
	{
		"Version": "2012-10-17",
		"Statement": [
			{
				"Sid": "Stmt1420751757000",
				"Effect": "Allow",
				"Principal": {
					"AWS": "*"
				},
				"Action": "s3:*",
				"Resource": "arn:aws:s3:::NAME_OF_BUCKET/*"
			}
		]
	}
	```

Useful Tips
+ In order to immediately identify the origin of the bug (ie., aws account settings or my code), I uploaded manually to my bucket on my browser and tried the view the image url. It gave back a concise error telling me I wasn't authorized to view the upload.
	```
	<Error>
	<Code>AccessDenied</Code>
	<Message>Access Denied</Message>
	<RequestId>7WDFCD7875TP6ABH</RequestId>
	<HostId>G9bv6r48cWIZhHj3JL9hozikFIm/V/0q/Z8nqrNNtgnF1jplgIk+KEtcMn9yBJkzQgN1ro99qYw=</HostId>
	</Error>
	```
+ Initially, I wasn't able to have latest credentials recognized. I had changed my credentials several times for various reasons and when I wrote the following debugging code into my program, it evinced that aws wasn't getting my most recent access key ID.
	```py
	def upload_media(userID)
		import boto3
		print(boto3.set_stream_logger('botocore', level='DEBUG'))
	```
	+ The print was a comprehensive debug log with one part that particularly stood out: 
		```shell
		<!-- This did not match my most current access key ID -->
		</Message><AWSAccessKeyId>12345EXAMPLE</AWSAccessKeyId>
		```
	+ I shut down all of my servers and restarted my shell. This addressed the previous error, but that's when I first encountered the `<Message>Access Denied</Message>` error. This would foreshadow what I would later view on my aws account when I uploaded manually. As aforementioned, this was rectified by changing my `Bucket policy` settings.