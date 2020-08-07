# Welcome to the NextKiwiChat wiki!

### Allows you to embed a KiwiIRC IRC client with a shortcode.
## Demo https://kiwichat.ml/demo-nextkiwichat
## Installation
Simply download and extract it into your plugins folder.
Configure your settings in the nextkiwichat.php
Upload the “nextkiwichat” folder to the “/wp-content/plugins/” directory.
Activate the plugin through the “Plugins” menu in WordPress.
Place “[nextkiwichat]” shortcode in your pages or posts.

### releases https://github.com/KiwiChat/NextKiwiChat/archive/1.0.zip
### [download](https://kiwichat.github.io/wordpress/plugins/nextkiwichat.zip)

## Settings

Edit nextkiwichat.php 

## Change
`width & height the chat size`
`plugins = conference Integrates the Jitsi Meet conference software into KiwiIRC.`
`host = your irc server`
`channel = your chat channel`
`theme = color style of your chat room: sky radioactive dark nightswatch osprey coffee`

`$nick = __('User??', 'nextkiwichat'); User?? = default username - registered users will have their username`

Place  **[nextkiwichat]**  shortcode in your pages or posts.

Advanced Settings: (no need to edit the code) `[nextkiwichat width="100%" height="550px" server="irc.freenode.com" channel="#code" theme="radioactive"]`