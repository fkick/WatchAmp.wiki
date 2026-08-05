This page explains the WatchAmp's Settings Screen on Apple Watch.

## Server & Home Settings
<p align="center"><img alt="Settings Server" src="https://github.com/user-attachments/assets/43a68388-d7cc-40c4-9509-567f33ad732f" /></p>

Use this setting to change Plex Home Users or swap to another Plex server. 

If connected to a Jellyfin server, the server URL will be displayed, but you will not be able to change users or change servers.

## Library 
<p align="center">
<img alt="Settings Library" src="https://github.com/user-attachments/assets/3a21d7bb-6589-4504-99d3-b462710e6949" />
<img alt="Settings Library Alt" src="https://github.com/user-attachments/assets/e2c8537f-5691-4e1b-a8e5-bc6518e0a44e" /> </p>

If the user has access to more than one Plex or Jellyfin Library, they can use this setting to switch between them.

## Bluetooth & Speaker Settings
<p align="center">
<img alt=Bluetooth & Speakers Settings" src="images/Settings-Bluetooth-Speaker.png" /></p>

- **Connect Headphones**: Use the **Connect Headphones** button to activate watchOS's BlueTooth Connection screen.

- **Speaker Playback**: Enable this setting to play music on the Apple Watch's external speaker. 

_NOTE: Not all Apple Watches support external speaker for music playback. If you do not hear audio, please try connecting a pair of Bluetooth headphones._

## Playback & Transcoding
<p align="center">
<img  alt="Settings Playback & Transcoding" src="https://github.com/user-attachments/assets/5a4152fc-d127-421e-942c-632cf4dc5e9e" /> <img alt="Settings Transcode Quality" src="https://github.com/user-attachments/assets/7f6ac823-8fa2-42b6-89bf-0bc43829b713" /></p>

Enable or disable Plex or Jellyfin Server Side transcoding. When enabled, all music files are transcoded to MP3 for streaming and offline playback. User can choose between 128 kbps or 256 kbps quality settings.

When this setting is disabled, WatchAmp will attempt to Direct Play all music and download original formatted tracks for offline playback. This may result in longer playback start times, codec playback warnings for unsupported codecs, and larger downloaded files. 

While WatchAmp does allow Direct Play for Apple supported codecs, Direct Play can be very bandwidth intensive and can sometimes starve watchOS network resources, especially on older devices. It is highly recommended to leave Transcoding enabled for WatchAmp playback.

## Plex UltraBlur
<p align="center"><img alt="Now Playing" src="https://github.com/user-attachments/assets/1cc6ad6b-9bce-493a-a324-b3f56997afad" /><img alt="Settings UltraBlur" src="images/Settings_UltraBlur_v2.1.png" /></p>

Enable Plex UltraBlur for a more modern and vibrant look or disable it to revert to the original design. This works with both Plex and Jellyfin libraries.

## Storage
<p align="center"><img alt="Settings Downloads" src="https://github.com/user-attachments/assets/b480024d-b2d3-49f6-93aa-da87a330082a" /></p>

View the total number of downloaded and pre-cached songs currently being stored on your watch. Use **Clear Downloads** or **Clear Play Cache** to quickly remove those tracks from your device. 

**WatchAmp v3** includes two new buttons, **Recover Missing Downloads** and **Refresh Download Artwork**.

<p align="center"><img alt="Download Repair Options" src="images/screenshot_setting_download.3.png" /></p>


- **Recover Missing Downloads**: If local downloads disappear during an app update, use this button to rescan the local storage. This button is **Disabled** while streaming or local playback is occurring to avoid corrupting tracks. Simply pause playback on **Now Playing** to enable.
- **Refresh Download Artwork**: If local download album art has disappeared or become corrupted, use this button to force a re-pull of missing artwork from the Plex or Jellyfin server. **Disabled** when streaming or downloading additional tracks due to bandwidth needs. Simply pause playback on **Now Playing** to enable.

WatchAmp currently has a maximum **Download** limit of 10,000 tracks for on device playback, so long as the device has enough storage. **WatchAmp v1** has a limit of 100 tracks for on device playback.

WatchAmp limits playback **Pre-Cache** content to 500 MB of space. 

## Purchase
<p align="center"><img alt="Premium Inactive" src="images/Settings-Premium.png" /> <img alt="Premium Active" src="images/Settings-Premium-Active.png" /></p>

Purchase and check your WatchAmp Premium license status here. To restore previous purchases, please use the WatchAmp iPhone Companion App installed on your iPhone. 

_NOTE: If you have a legacy WatchAmp Premium Annual Subscription, it is automatically upgraded to a Lifetime license at no additional cost. If you have an active legacy Monthly Subscription, it will expire at the end of its period and you will be able to purchase a Lifetime license at that time. Please contact [help@nerdypup.com](mailto:help@nerdypup.com) if there are any questions or issues._


## Sign Out
<p align="center"><img alt="Settings - Sign Out" src="https://github.com/user-attachments/assets/6377373a-ebac-46c6-882b-9fc5adf9e476" /></p>

Use the Sign out button to sign out of your Plex or Jellyfin Server.