## Installation

The repository this wiki is attached to is considered to be an official RESTClient APS project homepage. All updates are released through this repository in the `Releases` section (this section also includes changelogs). Any other sources are considered untrusted.

:warning: **Do not install browser extensions from untrusted sources!** :warning:

> Firefox extensions have far greater access than normal JavaScript code on web pages. Extension's access is almost equal to the access of Firefox itself on your machine (i.e. running an untrusted extension is almost the same as running some shady binary from darknet :open_mouth:).

To install the extension from TLS-secured source (GitHub repository), simply navigate to the `Releases` section of the official repository, select a release and click on the attached `.xpi` file:

[[img/download-xpi-link.png]]

Here is the link to the latest version: [RESTClient APS latest release](../releases/latest).

Accept any prompts Firefox may show. Restart Firefox. After a restart, a distinct icon will be shown on the Firefox toolbar:

[[img/toolbar-icon.png]]

Firefox `Addons` menu will be populated with the corresponding entry:

[[img/addons-entry.png]]

Upon pressing `More`:

[[img/addons-entry-more.png]]

If the toolbar icon does not appear, you may need to open Firefox menu (burger button: [[img/burger.png]]) and choose `Customize`. After that, drag the icon onto the desired place on the toolbar and press `Customize` again to save changes.

## Upgrade

All versions of RESTClient APS support upgrades. In addition to that, you can upgrade to RESTClient APS from the original RESTClient (you will need to remove it first and not all data will be retained).

Even though the upgrade is supported, it is always better to perform a clean installation of the new version to avoid any issues (**clean installation is the scenario that is tested the most during development**).

Upgrade procedure is simple: you need to use a link (or a downloaded file) to the new version (from the official repository) and initiate the installation.

* **Note:** From (target) **version 1.3** and up , it is recommended to open [Browser Toolbox](https://developer.mozilla.org/en-US/docs/Tools/Browser_Toolbox) on `Console` tab right after restarting Firefox during upgrade. That way, if an issue occurs you will be able to submit screenshot of that log in a support request in the [issues](../issues) section. Here is the example log for **successful clean installation**:

[[img/log-clean-install.png]]

And here is a failed upgrade:

[[img/log-upgrade-fail.png]]

* **Note:** The only way to know if the upgrade has failed except log (which was not introduced before v1.3) is to go into `about:config` in Firefox and check that the value of option `extension.restclient.version` is the same as the version you see next to RESTClient APS logo in the top right corner of a main extension window.
