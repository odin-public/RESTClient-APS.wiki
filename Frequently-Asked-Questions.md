## Can I have both RESTClient and RESTClient APS installed at the same time?

**I strongly recommend against it**. This fork is based heavily on the original RESTClient and therefore they both have similar preferences and databases. This may and will cause various conflicts. 

If you notice some strange issues while both extensions are installed at the same time, remove both extensions and perform the [procedure on this page](#how-do-i-clear-settings-and-persistent-data-for-this-extension) that will clear any data that may cause conflicts. If any issues remain, they are not related to conflicts between RESTClient extensions.

## How do I clear settings and persistent data for this extension?

Sometimes it's necessary to reset state of RESTCLient APS extension to defaults. To do that, preferences and SQLite database need to be removed.

* This will wipe **all data that is related RESTClient and RESTClient APS**, such as: request history, bookmarks, settings and preferences.
* **Note:** This will **not** remove or alter any data that is not relevant to RESTClient and RESTClient APS extensions if you perform the procedure correctly.

Here are the steps:

* Remove RESTClient APS extension through Firefox `Addons` menu.
* Close Firefox (_make sure to close all its windows you may have open_).
* Go to your Firefox profile folder. [This KBA may help](https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data#w_how-do-i-find-my-profile).
* Remove `restclient.sqlite`.
* Open `prefs.js` with any text editor. Remove all lines that start with `user_pref("extension.restclient.`.
* Start Firefox and re-install the extension.

## Are there any plans to support compatibility for Firefox below version 30?

No, that is not and most likely will never be planned. You should not use obsolete browser (any software, actually) versions. 

If you are an **administrator** at an enterprise, extended support release (`esr` channel) of Firefox can be [downloaded here](https://www.mozilla.org/en-US/firefox/organizations/all/). It is in your best interests that your users the most up-to-date versions of software.

If you are an **individual**, I suggest using `stable` release channel (it can be installed even without `Administrator`-level machine access), you can download [latest version here](https://www.mozilla.org/en-US/firefox/all/).

## Are there any plans for a similar extension for Google Chrome?

Not at that time. My humble opinion on this is that Chrome can not be considered a good browser.

If someone wants to make that happen, I will gladly provide any information that may help in developing such an extension.

## Why do you have `Username` and `Password` fields <a href="UI-&-Basic-Usage#aps-panel" target="restclientApsUI">[9]</a> on APS panel? It seems to work fine without them.

It only works fine because authentication is disabled for OA API (that is usually done on testing environments, unlike the picture below, host whitelist is also enabled when that is the case):

[[img/oa-api-noauth.png]]

_It is always better to have this feature and not need it than need it and not have it_.

## Why is auto-refresh mode set to 25 minutes? Why not 20, 15 or 7.5 minutes instead?

That is because APS token expires every `30` minutes by default and therefore slightly lower timeout was chosen here. [Read more about it here](http://kb.odin.com/en/124302).