Use this page when WatchAmp does not sign in, cannot find music, or playback does not work as expected.

## No Plex or Jellyfin Music Libraries
<p align="center">
<img height="300" alt="Error - No Libraries - No Downloads" src="https://github.com/user-attachments/assets/07aeb70e-f8d6-49f1-8132-01ba237cd9f3" />
<img height="300" alt="Error - No Libraries - With Downloads" src="https://github.com/user-attachments/assets/a0e1c837-b790-4f37-937a-783392c6c0eb" /></p>

WatchAmp will display the "No Music Libraries" screen when it cannot connect to a Plex or Jellyfin server. If you are not connected to a Cellular or WiFi network, this message is to be expected. 

If you have locally downloaded tracks, you can access them by clicking the orange **View Downloads** button. This will take you to your **On Device** library. 

<p align="center"><img alt="On Device Library" src="https://github.com/user-attachments/assets/2e374bdd-e7d9-4ad9-93be-2ccaf7abfa17"</></p>

Once you reestablish network connectivity, you can rescan for available libraries by clicking the **Choose Library** header button in the top right of the screen on the **No Music Libraries** or **Downloads Library** pages and selecting **Rescan** at the bottom of the menu.

<p align="center">
<img height="300" alt="Error - No Libraries - No Downloads" src="https://github.com/user-attachments/assets/07aeb70e-f8d6-49f1-8132-01ba237cd9f3" /> 
<img height="300" height="514" alt="Rescan for Libraries" src="https://github.com/user-attachments/assets/3fc59dc8-b138-488d-8803-57e43083cab7" /> </p>

<p align="center">
<img height="300" alt="On Device Library" src="https://github.com/user-attachments/assets/2e374bdd-e7d9-4ad9-93be-2ccaf7abfa17" />
<img height="300" alt="Rescan With Local Downloads" src="https://github.com/user-attachments/assets/031bc424-95e9-4b19-8b6a-cf43a205144f" />
</p>

Check: 
- Apple Watch network connection
- Open the **Choose Library** button and select **Rescan**

## Premium Feature Error
<p align="center">
<img height="300" alt="Premium Restriction" src="images/Premium_Feature.png" />
<img height="300" alt="Settings Premium Active" src="images/Settings-Premium-Active.png" />

</p>

Some WatchAmp features, such as **Downloads** are restricted to a **WatchAmp Premium** license. Purchase your license in **Settings ➜ Premium** in your WatchAmp's watchOS app or on the **Premium** page in the iPhone Companion App.

## Track Does Not Start

Check these items first:

- Bluetooth headphones are connected to Apple Watch.
- Apple Watch has network access if the track is not downloaded.
- The Plex or Jellyfin server is online and reachable.
- The selected Plex or Jellfyin library contains the track.
- Try a downloaded track to separate network issues from playback issues.

Make sure your Apple Watch has a good network connection either over WiFi or Celluar. Try enabling Transcoding in WatchAmp's settings at Settings ➜ Playback ➜ Transcode for a better playback experience. Direct Play can be very bandwidth intensive and can sometimes starve watchOS network resources, especially on older devices.

## No Sound
<p align="center">
<img alt="Volume HUD" src="https://github.com/user-attachments/assets/471983de-d3f4-4e6f-97e5-14865e047d47" /></p>

1. Confirm headphones are connected to Apple Watch, not only to iPhone. Or enable **Speaker Playback** in settings.
2. Raise system volume with headphone controls or the **Digital Crown**.
3. Pause and resume playback.
4. Try another track.
5. Disconnect and reconnect the Bluetooth route.

WatchAmp uses Apple Watch system volume. If the system route is muted or very low, raise volume from the Digital Crown or headphones.

## Speaker Playback Does Not Work
<p align="center">
<img alt="External Speaker Settings" src="https://github.com/user-attachments/assets/6eb4722d-cb21-4734-b7ef-87751e0cf6bf" /></p>

Check:
- the **Speaker Playback** setting is enabled in WatchAmps's settings. 

Not all Apple Watches support external speaker playback for music. If audio does not play through the watch speaker, connect headphones and start the track again.

## Codec Unsupported Notice
<p align="center"><img alt="Codec Notice" src="https://github.com/user-attachments/assets/3b57cd3f-f609-4261-9259-52ccef5fa85a" /></p>

Apple Watch natively supports AAC, MP3, Apple Lossless (ALAC), WAV, and AIFF audio codecs. Apple Watch does not support Direct Play for other formats like FLAC or OPUS. 

To play these files, you can enable Transcoding in WatchAmp's settings at Settings ➜ Playback ➜ Transcode.


## Playback Stops or Skips 

Apple Watch may need a moment to connect or switch the audio route when playback begins. If using Direct Play, the network connection may not be fast enough for streaming.

Try:

1. Keep headphones connected before starting playback.
2. Enable Transcoding in WatchAmp's settings.
3. Download the track and play it locally.
4. Test another file to rule out media compatibility.

## Plex Sign-In Does Not Complete

Check:

- the PIN was claimed with the correct Plex account
- Apple Watch has network access
- the Plex authentication page completed successfully
- the PIN has not expired

Restart the sign-in flow if the PIN expires.

## Server Does Not Appear
<p align="center">
<img alt="Error Unable to Connect to Server" src="https://github.com/user-attachments/assets/257e46b0-3909-406a-8117-e41db5419aeb" />
</p>

WatchAmp has a network connection but cannot see the Plex or Jellyfin Server. 

Check:

- the Plex or Jellyfin account has access to the server
- the server is online
- remote access or local network access is available for the server.
- the server has at least one music library

If the server has multiple connection URLs, the current network may only reach one of them.

_NOTE: Jellyfin server remote access must be manually configured on the Jellyfin server._

## Library Is Empty

Check:

- a music library is selected, not a movie or TV library
- the Plex or Jellyfin server has scanned the library
- the selected account has permission to view the library
- the Apple Watch can reach the server

If downloads exist, use the Downloads library as an offline fallback.

## Search Results Are Unexpected

Clear the search field and submit the search again. If the server is slow or unreachable, wait a moment and retry.

## Downloads Do Not Appear

WatchAmp v3 includes a new **Recover Missing Downloads** button.

<p align="center"><img alt="Download Repair Options" src="images/screenshot_setting_download.3.png" /></p>

If local downloads disappear during an app update, use this button to rescan the local storage. This button is **Disabled** while streaming or local playback is occurring to avoid corrupting tracks. Simply pause playback on **Now Playing** to enable.

Also Check:

- the download completed successfully
- the file was not deleted from the Downloads screen
- the downloaded item still has usable metadata
- the app has enough local storage

Only completed downloads appear in the local Downloads library.

## Downloads Missing Artwork When Offline

WatchAmp v3 includes a new **Refresh Download Artwork** button.

<p align="center"><img alt="Download Repair Options" src="images/screenshot_setting_download.3.png" /></p>

If local download album art has disappeared or become corrupted, use this button to force a re-pull of missing artwork from the Plex or Jellyfin server. **Disabled** when streaming or downloading additional tracks due to bandwidth needs. Simply pause playback on **Now Playing** to enable.

## Unable to Add More Downloads to Download Queue

WatchAmp currently has a maximum **Download** limit of 10,000 tracks for on device playback, so long as the device has enough storage. WatchAmp v1 has a limit of 100 tracks for on device playback.

## Download Seems Stuck or Slow on WiFi
<p align="center">
<img alt="Downloads in Progress" src="https://github.com/user-attachments/assets/3df8ecd5-c25f-4ccb-a125-a65ce7c238df" /> </p>

Try these steps:

1. Keep Apple Watch near your iPhone or connected to WiFi.
2. Try temporarily turning off your iPhone's Bluetooth in System -> Settings when downloading files. Do **not** just disable in **Control Center**.
<p align="center">
<img height="496" alt="iPhone Bluetooth Settings" src="https://github.com/user-attachments/assets/84ca91b4-e88e-4b9f-8133-b495e1cc5c92" /> </p>

3. Confirm the Plex or Jellyfin server is reachable.
4. Cancel the download and start it again.
5. Free storage on Apple Watch if space is low.
6. Restart WatchAmp if the screen does not update.

Sometimes watchOS will try to route network traffic over Bluetooth to a paired iPhone instead of WiFi. If your iPhone is nearby, this can cause your Apple Watch to download more slowly. Turning off your iPhone's Bluetooth in System -> Settings should force traffic over WiFi.

## Downloads Stuck At 0.0 MB
<p align="center">
<img alt="Download Queue Stuck" src="https://github.com/user-attachments/assets/3d897edb-3702-46ce-b3e1-ebf37cf16560" /></p>

WatchAmp prioritizes active streams over downloads and will pause downloads when bandwidth is needed for streaming playback or pre-caching of an upcoming track. Large format codecs, like ALAC, can put stress on watchOS's network resources, so downloads may progress slowly. To force downloads to continue, clear WatchAmp's play queue on the Queue tab.

## Playback Pre-Cache does not surpase 500 MB of space. 

WatchAmp limits playback **Pre-Cache** content to 500 MB of space. If additional content needs to cache, it will automatically prune the oldest content as needed.

## Cannot Install WatchAmp on Apple Family Watch

Sometimes an iPhone is unable to directly install third party applications on an **Apple Family Watch**. This is an Apple bug. The workaround is to open the **App Store** on the watch directly and install WatchAmp from there.

## Cannot Sign in to Jellyfin on Apple Family Watch

Due to the nature of Jellyfin authentication, Apple Family Watches without a directly paired iPhone are not currently supported.

## Cancelling Premium Subscription (Pre v2.5)
If you have a legacy WatchAmp Premium Annual Subscription, it is automatically upgraded to a Lifetime license at no additional cost. If you have an active legacy Monthly Subscription, it will expire at the end of its period and you will be able to purchase a Lifetime license at that time. Please contact [help@nerdypup.com](mailto:help@nerdypup.com) if there are any questions or issues.

## Restore Purchases

Use **Restore Purchases** in the purchase window if you already purchased a Premium Lifetime license on the same Apple account but Premium access is not active.

## Quick Fix Checklist

1. Connect Bluetooth headphones to Apple Watch.
2. Confirm Apple Watch has WiFi or cellular service.
3. Confirm the Plex or Jellyfin server is online.
4. Try a downloaded track.
5. Restart WatchAmp.
6. Restart Apple Watch if audio routing still appears stuck.
