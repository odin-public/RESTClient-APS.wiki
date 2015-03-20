## Can I have both RESTClient and RESTClient APS installed at the same time?

**I strongly recommend against it**. This fork is based heavily on the original RESTClient and therefore they both have similar preferences and databases. This may and will cause various conflicts. 

If you notice some strange issues after the installation, perform the following steps (**this will wipe all data about RESTClient and RESTClient APS from your Firefox, including saved requests, history and preferences**):

* Go to `Addons` and remove both extensions.
* Close Firefox (*do not restart it yet*).
* Go to your Firefox profile folder. [This KBA may help](https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data#w_how-do-i-find-my-profile).
* Remove `restclient.sqlite`.
* Open `prefs.js`. Remove all lines that start with `user_pref("extension.restclient.`.
* Start Firefox and re-install the extension.

After that, any conflicts will be gone. If any issues remain, they are not related to conflicts.