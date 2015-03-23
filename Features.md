## Basic RESTClient

So if you didn't yet notice, this thing is a HTTP REST debugger :smiley:. It allows one to craft arbitrary HTTP requests and send them to servers to see what the result will be.

That's the basic principle of it, any other functions (bookmarks, APS token fetcher) are sugar that is only there to enhance the experience.

RESTClient APS is a fork that is designed to be non-intrusive and therefore provides a stock RESTClient experience if user desires so (just set APS mode to disabled, instructions below).

**The most basic workflow to send HTTP request would be:**

1. Select the request method in <a href="UI-&-Basic-Usage#request-panel" target="_blank">[3]</a> 
2. Enter the request URL in <a href="UI-&-Basic-Usage#request-panel" target="_blank">[4]</a>
3. If you want to include request body (e.g. for `POST` request), enter the text in <a href="UI-&-Basic-Usage#request-panel" target="_blank">[6]</a>
4. Press the main request sending button <a href="UI-&-Basic-Usage#request-panel" target="_blank">[5]</a>

[[img/send-basic-request.png]]

The response panel <a href="UI-&-Basic-Usage#response-panel" target="_blank">[15]</a>, will fill up with data and you can use its tabs <a href="UI-&-Basic-Usage#response-panel" target="_blank">[14]</a> to switch between representations.

If you are looking for additions to your HTTP debugging stack, I'd highly recommend [Fiddler](http://www.telerik.com/download/fiddler) (for cases when you want to capture requests sent by something other than browser extensions)

## APS Token Fetching

## cURL Integration

## Bookmarks

## History

## Auto Updater