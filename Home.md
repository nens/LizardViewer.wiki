The LizardViewer is a QGIS plugin for downloading data from the Lizard API into QGIS. For more information about Lizard see: https://www.lizard.net/

## Installation

Releases of the plugin are available at the Lizard QGIS plugin repository. To add the plugin open QGIS and via the menu bar go to `Plugins > Manage And Install Plugins'. Go to 'Settings' ('extra' in Dutch version). Add a plugin repository ('plug-in opslagplaatsen' in Dutch) with name: 'Lizard' and URL: ``https://plugins.lizard.net/plugins.xml`` and reload. Go to 'all' and install the plugin by selecting 'LizardViewer'. New versions of the plugin are upgradeable via the same menu.

The plugin works with QGIS 2.14 and up, it is recommended to use the latest version of the 2.14 release (the plugin is tested against this version).

## View data

You can access the plugin functionality via the plugin menu in QGIS ('Plugins' -> 'Lizard Viewer' -> 'Lizard Viewer'), or, via the button on the toolbar (the Lizard icon, represented by a blue-green circle with a white lizard in it). There are 2 options for viewing data: viewing private data and viewing public data.

### Private data

In order to view private data, use the first tab of the plugin, 'Private data' (the default).

Click on the 'Log in' button. A pop up will appear in which you'll have to enter your Lizard account information.
After a correct log in, you'll get a message 'Logged in' and will be logged in.

Select the data type you want to view from the 'Data type' dropdown menu.

Select the area of which you want to view the data from the 'Area' dropdown menu. There are currently 2 options: 'Current view' (default) and 'All data'.

Press 'View data' to view the data. An asynchronous API call will be made. After downloading all the selected data, a message will be shown in QGIS to notify the user.

### Public data

In order to view public data, use the first tab of the plugin, 'Public data' (the default).

Select the data type you want to view from the 'Data type' dropdown menu.

Select the area of which you want to view the data from the 'Area' dropdown menu. There are currently 2 options: 'Current view' (default) and 'All data'.

Press 'View data' to view the data. An asynchronous API call will be made. After downloading all the selected data, a message will be shown in QGIS to notify the user.