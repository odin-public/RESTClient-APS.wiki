This page shows a basic usage patterns for RESTClient APS. More detailed information about each individual feature is available from `Features` section on the right.

## Main RESTClient APS UI

After the installation, main UI can be accessed by pressing a corresponding button on the Firefox toolbar.

**Note:** It is not recommended to have more than one window/tab of RESTClient APS open at the same time, this may cause unexpected behavior (since both instances will access the same SQLite database and preferences storage, more info about them [[can be found here|Frequently-Asked-Questions#how-do-i-clear-settings-and-persistent-data-for-this-extension]]).

The main UI has several distinct areas:

### Top Menu Bar

[[img/ui-top.png]]

**[1]** Left menu bar (bookmarks, authentication, headers, view), **[2]** right menu bar (auto updater, settings, link to official repository).

### Request Panel

[[img/ui-request.png]]

**[3]** Request method selector, **[4]** URL field, **[5]** main send button, **[6]** body text field.

### APS Panel

[[img/ui-aps.png|width=636px]]

**[7]** APS mode selector, **[8]** URL of POA API, **[9]** POA API credentials, **[10]** type of token to fetch, [11] latest token fetcher status message, [12] latest fetched token, [13] manual token refresh button.

### Response Panel

[[img/ui-response.png|width=634px]]

**[14]** Response presentation selector tabs, **[15]** response in currently selected presentation.

### cURL Panel

This panel is only available after enabling the corresponding option in `Settings` menu. It is enabled by default.

[[img/ui-curl.png]]

**[16]** cURL representation of main request (with manual refresh button), **[17]** ditto for token fetch request.

Some basic usage patterns are discussed below.

## Fetching a list of resources available for a certain user on APSC bus

The main function that is added for this fork of RESTClient is an **ability to retrieve APS security token automatically through POA API**. This, is, of course, only possible if the said API is accessible from your own machine ([[more|Features#aps-token-fetching]]).

After clicking the button on Firefox bar, you are taken to the main extension screen (**in this wiki, numbers in brackets [[5]](#request-panel) will refer to the places on the images above**). Say we have the simplest task as an example:

* We want to retrieve a list of resources available for a user on APSC bus

Here are the steps necessary to do that:

1. First of all, we need to enter APSC URL [1]:

 Operation we are trying to perform is done via `GET` verb so no need to adjust anything in the field on the left. As soon as we enter the request URL [1], POA API URL [5] will be derived from it automatically:

 ![poa-api-url](http://kb.sp.parallels.com/Attachments/kcs-45971/5.png)

 You can adjust it, but **it will be reset every time a host part of main URL [1] is changed**.

2. Then we need to make sure our POA API parameters are correct.

 ![poa-api-params](http://kb.sp.parallels.com/Attachments/kcs-45971/6.png)
 
 Here, I've specified username and password for authenticating with POA API. POA `admin` account always has API access.
 
 `Token type` [6] field is set to `Account[, Subscription]`. This means that with parameter `1` we will get a token for user account with ID of `1` and no subscription filetering will be done. If I wanted to issue an API call with subscription filetring, I could specify something like `1 2` which would be user with ID `1` and subscription with ID `2`.
 
 **NOTE:** If you want to simulate requests from application's JS UI, you need to choose `Account[, Subscription]` type and **specify both values** like `1000001 1000002`. If you omit the subscription ID (the second number), you may get results different from those JS UI code gets.

3. Next step is to press `REFRESH TOKEN` [8] button.

 This will initiate the request to POA API and try to retrieve the token we want. If everything is successful, the `APS Token` [7] field will be filled with token:
 
 ![success](http://kb.sp.parallels.com/Attachments/kcs-45971/7.png)
 
 If there's an error, you will most likely see the cause in the `status text` field [9]:
 
 ![error](http://kb.sp.parallels.com/Attachments/kcs-45971/8.png)

4. Now, we retrieved our token.

 We can now press the main `SEND` [2] button to ask APS controller for the desired information.
 
 ![response](http://kb.sp.parallels.com/Attachments/kcs-45971/9.png)
 
 The main response view [10] will be populated with the response and you can use its tabs to toggle between various representations.
 
This pretty much sums up basic usage scenario for RESTClient APS.
