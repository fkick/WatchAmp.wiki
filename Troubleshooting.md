Use this page when WatchAmp does not sign in, cannot find music, or playback does not work as expected.

## No Plex, Jellyfin, Navidrome, or Audiobookshelf Libraries

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Error - No Libraries - No Downloads" src="images/error_no_libraries_no_down.png" style="max-height: 500px;" /><br />
      <h5>Error - No Libraries - No Downloads</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Error - No Libraries - With Downloads" src="images/error_no_libraries_with_down.png" style="max-height: 500px;" /><br />
      <h5>Error - No Libraries - With Downloads</h5>
    </td>
  </tr>
</table>

WatchAmp displays the "No Music Libraries" screen when it cannot connect to the active Plex, Jellyfin, Navidrome, Audiobookshelf server. If you are not connected to cellular or Wi-Fi, this message is expected.

If you have locally downloaded tracks, you can access them by clicking the orange **View Downloads** button. This will take you to your **On Device** library. 

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="On Device Library" src="images/Downloads_Library.png" style="max-height: 500px;" /><br />
      <h5>On Device Library</h5>
    </td>
  </tr>
</table>

Once you reestablish network connectivity, you can rescan for available libraries by clicking the **Choose Library** header button in the top right of the screen on the **No Music Libraries** or **Downloads Library** pages and selecting **Rescan** at the bottom of the menu.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Error - No Libraries - No Downloads" src="images/error_no_libraries_no_down.png" style="max-height: 500px;" /><br />
      <h5>Error - No Libraries - No Downloads</h5>
    </td>
     <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Rescan for Libraries" src="images/Rescan_nodown.png" style="max-height: 500px;" /><br />
      <h5>Rescan for Libraries (No Downloads)</h5>
    </td>
  </tr>
</table>

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="On Device Library" src="images/Downloads_Library.png" style="max-height: 500px;" /><br />
      <h5>On Device Library</h5>
    </td>
     <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Rescan for Libraries" src="images/rescan_down.png" style="max-height: 500px;" /><br />
      <h5>Rescan for Libraries (Downloads Exist)</h5>
    </td>
  </tr>
</table>

Check: 
- Apple Watch network connection
- Open the **Choose Library** button and select **Rescan**

## Premium Feature Error

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Premium Restriction" src="images/Premium_Feature.png" style="max-height: 500px;" /><br />
      <h5>Premium Restriction</h5>
    </td>
     <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Settings Premium Active" src="images/Settings-Premium-Active.png" style="max-height: 500px;" /><br />
      <h5>Settings Premium Active</h5>
    </td>
  </tr>
</table>

Some WatchAmp features, such as **Downloads** are restricted to a **WatchAmp Premium** license. Purchase your license in **Settings ➜ Premium** in your WatchAmp's watchOS app or on the **Premium** page in the iPhone Companion App.

## Track Does Not Start

Check these items first:

- Bluetooth headphones are connected to Apple Watch.
- Apple Watch has network access if the track is not downloaded.
- The Plex, Jellyfin, or Navidrome server is online and reachable.
- The selected library contains the track.
- Try a downloaded track to separate network issues from playback issues.

Make sure your Apple Watch has a good network connection over Wi-Fi or cellular. Try enabling Transcoding at **Settings ➜ Playback ➜ Transcode** for a better playback experience. Direct Play can be bandwidth intensive and can sometimes starve watchOS network resources, especially on older devices.

## No Sound

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Volume HUD" src="images/Vol_Hud.png" style="max-height: 500px;" /><br />
      <h5>Volume HUD</h5>
    </td>
  </tr>
</table>

1. Confirm headphones are connected to Apple Watch, not only to iPhone. Or enable **Speaker Playback** in settings.
2. Raise system volume with headphone controls or the **Digital Crown**.
3. Pause and resume playback.
4. Try another track.
5. Disconnect and reconnect the Bluetooth route.

WatchAmp uses Apple Watch system volume. If the system route is muted or very low, raise volume from the Digital Crown or headphones.

## Speaker Playback Does Not Work

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Bluetooh & Speaker Settings" src="images/Settings-Bluetooth-Speaker.png" style="max-height: 500px;" /><br />
      <h5>Bluetooh & Speaker Settings</h5>
    </td>
  </tr>
</table>

Check:
- the **Speaker Playback** setting is enabled in WatchAmps's settings. 

Not all Apple Watches support external speaker playback for music. If audio does not play through the watch speaker, connect headphones and start the track again.

## Unable to download E-AC3 audiobooks from Audiobookshelf

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="E-AC-3 Download Error" src="images/eac3download_error.png" style="max-height: 500px;" /><br />
      <h5>E-AC-3 Download Error with Audiobookshelf</h5>
    </td>
  </tr>
</table>

Currently, Audiobookshelf servers do not support transcoding media for downloaded content, only streaming content. As watchOS does not support direct play of E-AC-3 media content, E-AC-3 downloads are unavailable from Audiobookshelf. Please stream or preconvert these titles to another format instead.

## Codec Unsupported Notice

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Codec Notice" src="images/Codec_Notice.png" style="max-height: 500px;" /><br />
      <h5>Codec Notice</h5>
    </td>
  </tr>
</table>

Apple Watch supports common playable formats including AAC, MP3, Apple Lossless (ALAC), WAV, AIFF, M4A, M4B, and CAF. Direct Play may not work for other formats such as FLAC or OPUS.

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

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Unable to Connect To Server" src="images/Unable_Connect.png" style="max-height: 500px;" /><br />
      <h5>Unable to Connect To Server</h5>
    </td>
  </tr>
</table>

WatchAmp has a network connection but cannot see the active Plex, Jellyfin, or Navidrome server.

Check:

- the account has access to the server
- the server is online
- remote access or local network access is available for the server.
- the server has at least one music library

If the server has multiple connection URLs, the current network may only reach one of them.

_NOTE: Jellyfin and Navidrome remote access must be configured on their servers when you are connecting outside your local network._

## Library Is Empty

Check:

- a music or audiobook library is selected, not a movie or TV library
- the active server has scanned the library
- the selected account has permission to view the library
- the Apple Watch can reach the server

If downloads exist, use the appropriate **On Device** library as an offline fallback.

## No Lyrics Button

Turn on **Settings ➜ Playback ➜ Lyric Support**, then start the track again. The lyrics button appears only when the active provider supplies lyrics for that specific track.

## Audiobook Is Not Recognized or Has No Chapters

In **Settings ➜ Library**, turn on **Audiobook Library** for the server library. Chapter availability depends on the source metadata and server. Plex-hosted MP3 audiobooks may expose individual part files instead of embedded OverDrive chapter markers.

See [Audiobooks](Audiobooks) for the supported audiobook controls.

## Search Results Are Unexpected

Clear the search field and submit the search again. If the server is slow or unreachable, wait a moment and retry.

## Downloads Do Not Appear

WatchAmp v3 includes a new **Recover Missing Downloads** button.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Download Repair Options" src="images/screenshot_setting_download.3.png" style="max-height: 500px;" /><br />
      <h5>Download Repair Options</h5>
    </td>
  </tr>
</table>

If local downloads disappear during an app update, use this button to rescan the local storage. This button is **Disabled** while streaming or local playback is occurring to avoid corrupting tracks. Simply pause playback on **Now Playing** to enable.

Also Check:

- the download completed successfully
- the file was not deleted from the Downloads screen
- the downloaded item still has usable metadata
- the app has enough local storage

Only completed downloads appear in the local Downloads library.

## Downloads Missing Artwork When Offline

WatchAmp v3 and later includes a new **Refresh Download Artwork** button.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Download Repair Options" src="images/screenshot_setting_download.3.png" style="max-height: 500px;" /><br />
      <h5>Download Repair Options</h5>
    </td>
  </tr>
</table>

If local download album art has disappeared or become corrupted, use this button to force a re-pull of missing artwork from the active server. **Disabled** when streaming or downloading additional tracks due to bandwidth needs. Simply pause playback on **Now Playing** to enable.

## Unable to Add More Downloads to Download Queue

WatchAmp currently has a maximum **Download** limit of 10,000 tracks for on device playback, so long as the device has enough storage. WatchAmp v1 has a limit of 100 tracks for on device playback.

## Download Seems Stuck or Slow on WiFi

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Downloads in Progress" src="images/Downloads.png" style="max-height: 500px;" /><br />
      <h5>Downloads in Progress</h5>
    </td>
  </tr>
</table>

Try these steps:

1. Keep Apple Watch near your iPhone or connected to WiFi.
2. Try temporarily turning off your iPhone's Bluetooth in System -> Settings when downloading files. Do **not** just disable in **Control Center**.
<p align="center">
<img height="496" alt="iPhone Bluetooth Settings" src="https://github.com/user-attachments/assets/84ca91b4-e88e-4b9f-8133-b495e1cc5c92" /> </p>

3. Confirm the active server is reachable.
4. Cancel the download and start it again.
5. Free storage on Apple Watch if space is low.
6. Restart WatchAmp if the screen does not update.

Sometimes watchOS will try to route network traffic over Bluetooth to a paired iPhone instead of WiFi. If your iPhone is nearby, this can cause your Apple Watch to download more slowly. Turning off your iPhone's Bluetooth in System -> Settings should force traffic over WiFi.

## Downloads Stuck At 0.0 MB

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Download Queue Stuck" src="images/Downloads_Stuck.png" style="max-height: 500px;" /><br />
      <h5>Download Queue Stuck</h5>
    </td>
  </tr>
</table>

WatchAmp prioritizes active streams over downloads and will pause downloads when bandwidth is needed for streaming playback or pre-caching of an upcoming track. Large format codecs, like ALAC, can put stress on watchOS's network resources, so downloads may progress slowly. To force downloads to continue, clear WatchAmp's play queue on the Queue tab.

## Playback Pre-Cache does not surpase 500 MB of space. 

WatchAmp limits playback **Pre-Cache** content to 500 MB of space. If additional content needs to cache, it will automatically prune the oldest content as needed.

## Cannot Install WatchAmp on Apple Family Watch

Sometimes an iPhone is unable to directly install third party applications on an **Apple Family Watch**. This is an Apple bug. The workaround is to open the **App Store** on the watch directly and install WatchAmp from there.

## Cannot Sign in to Plex, Jellyfin, or Navidrome on Apple Family Watch from Family iPhone

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Plex Pin Sign-In" src="images/Plex_Sign_in.png" style="max-height: 500px;" /><br />
      <h5>Plex Pin Sign-In</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Jellyfin Quick Connect" src="images/Watch_SignIn_Jelly_QC.png" style="max-height: 500px;" /><br />
      <h5>Jellyfin Quick Connect</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Navidrome Quick Connect" src="images/Watch_SignIn_Nav_QC.png" style="max-height: 500px;" /><br />
      <h5>Navidrome Quick Connect</h5>
    </td>
  </tr>
</table>

Due to how Apple Family Watches are paired with a family member's iPhone, you cannot use the iPhone Companion app to sign in to a media server. Please use the on watch Plex Pin or Quick Connect methods to sign in to Plex, Jellyfin, or Navidrome.

## Cancelling Premium Subscription (Pre v2.5)
If you have a legacy WatchAmp Premium Annual Subscription, it is automatically upgraded to a Lifetime license at no additional cost. If you have an active legacy Monthly Subscription, it will expire at the end of its period and you will be able to purchase a Lifetime license at that time. Please contact [help@nerdypup.com](mailto:help@nerdypup.com) if there are any questions or issues.

## Restore Purchases

Use **Restore Purchases** in the purchase window if you already purchased a Premium Lifetime license on the same Apple account but Premium access is not active.

## Quick Fix Checklist

1. Connect Bluetooth headphones to Apple Watch.
2. Confirm Apple Watch has WiFi or cellular service.
3. Confirm the active server is online.
4. Try a downloaded track.
5. Restart WatchAmp.
6. Restart Apple Watch if audio routing still appears stuck.
