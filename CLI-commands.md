## DPL built-in and user-provided/custom dynamic playlists
DPL offers a couple of CLI commands:<br>

* **`CLIENT_ID dynamicplaylist playlist play DYNAMICPLAYLIST_ID`**<br>will (re)**start** the dynamic playlist with the provided ID on your player (client).<br>

* **`CLIENT_ID dynamicplaylist playlist add DYNAMICPLAYLIST_ID`**<br>will **only add** tracks from the dynamic playlist with the provided ID to your player (client).<br>

* **`CLIENT_ID dynamicplaylist playlist continue DYNAMICPLAYLIST_ID`**<br>will **continue** the dynamic playlist with the provided ID on your player (client) at the current playlist position.<br>

* **`CLIENT_ID dynamicplaylist playlist stop DYNAMICPLAYLIST_ID`**<br>will **stop adding tracks** from the dynamic playlist with the provided ID to your player (client). Though it's probably faster/easier to stop DPL by simply clearing the playlist on that player.<br>

The **`CLIENT_ID`** is your player's MAC address. It's listed on the LMS *Settings > **Player** > Basic Settings* page.<br>

The **`DYNAMICPLAYLIST_ID`** is basically a **prefix** followed by the **filename** of the dynamic playlist (without the **sql** file extension, spaces or special characters).<br>
*Built-in* dynamic playlists use the prefix `dpldefault_` and *user-provided/custom* dynamic playlists start with the `dplusercustom_` prefix.<br>💡 As an alternative you could hover over the *Play* ▶️ button next to a dynamic playlist in the DPL home menu (web UI) to show the link that contains the dynamicplaylist_id (usually in parameter *p3*).

*Example 1*:<br>
If you have a player with the MAC address 00:af:53:be:82:11 and a **custom** dynamic playlist with the filename "my_genre_mix_1.sql" the CLI command to start this playlist would look like this:<br>

`00:af:53:be:82:11 dynamicplaylist playlist play dplusercustom_my_genre_mix_1`<br><br>

*Example 2*:<br>
If you're using the **KidsPlay** plugin you can start dynamic playlists of your choice by creating macros for preset buttons of devices like Boom or SB Radio.

If you wanted to start the dynamic playlist from Example 1 by pressing preset button 1 on a Boom it'd look something like this:<br>
`power 1; stop; show "line1:Random" "line2:Genre Mix 1" duration:3 centered:1; dynamicplaylist playlist play dplusercustom_my_genre_mix_1;`<br><br>


## Dynamic playlists provided by other plugins

Usually those plugins have their own prefixes (e.g. *dplccustom_* for dynamic playlists created with the [**Dynamic Playlist Creator**](https://github.com/AF-1/lms-dynamicplaylistcreator#dynamic-playlist-creator) plugin). You'll just have to find out the *correct* **dynamicplaylist_id** to use with your CLI command.<br>
In this case the fastest way is to hover over the **Play** button next to a dynamic playlist in the DPL home menu (web UI) to show the link that contains the playlist's **dynamicplaylist_id** (usually in parameter **p3**).