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