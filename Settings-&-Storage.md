This page explains the WatchAmp's Settings Screen on Apple Watch.

## Server & Home Settings

Use this setting to change Plex Home Users or swap to another Plex server.

If connected to Jellyfin or Navidrome, the server URL is displayed. To connect a different Jellyfin or Navidrome server, use the **Servers** page in the iPhone companion app.

## Library 

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Library Settings" src="images/Music_Library.png" style="max-height: 500px;" /><br />
      <h5>Library Settings</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Library Toggle" src="images/Audiobook_Library.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Library Toggle</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Choose Library" src="images/Choose_library.png" style="max-height: 500px;" /><br />
      <h5>Choose Library</h5>
    </td>
  </tr>
</table>

If you have access to more than one library, use this setting to switch between them. Eligible libraries also include an **Audiobook Library** toggle. Turn it on to browse that library as books and authors instead of music.

## Bluetooth & Speaker Settings

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Bluetooth & Speakers Settings" src="images/Settings-Bluetooth-Speaker.png" style="max-height: 500px;" /><br />
      <h5>Bluetooth & Speakers Settings</h5>
    </td>
  </tr>
</table>

- **Connect Headphones**: Use the **Connect Headphones** button to activate watchOS's BlueTooth Connection screen.

- **Speaker Playback**: Enable this setting to play music on the Apple Watch's external speaker. 

_NOTE: Not all Apple Watches support external speaker for music playback. If you do not hear audio, please try connecting a pair of Bluetooth headphones._

## Playback & Transcoding

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Transcoding Enabled Settings" src="images/Settings-Playback-Transcoding.png" style="max-height: 500px;" /><br />
      <h5>Transcoding Enabled Settings</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Transcode Quality Setting" src="images/Settings-Transcode_Qual.png" style="max-height: 500px;" /><br />
      <h5>Transcode Quality Setting</h5>
    </td>
  </tr>
</table>

Enable or disable server-side transcoding. When enabled, WatchAmp requests an MP3 transcode for streaming and offline playback. Choose 128 kbps, 256 kbps, or 320 kbps quality.

When this setting is disabled, WatchAmp will attempt to Direct Play all music and download original formatted tracks for offline playback. This may result in longer playback start times, codec playback warnings for unsupported codecs, and larger downloaded files. 

While WatchAmp does allow Direct Play for supported codecs, Direct Play can be bandwidth intensive and can sometimes starve watchOS network resources, especially on older devices. It is highly recommended to leave Transcoding enabled for WatchAmp playback.

### Seek Amount, Lyrics, and Sleep Timer

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Seek Setting" src="images/Seek_Amount.png" style="max-height: 500px;" /><br />
      <h5>Seek Setting</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Lyrics Setting" src="images/Lyric_setting.png" style="max-height: 500px;" /><br />
      <h5>Lyrics Setting</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Sleep Timer" src="images/SleepTimer_Setting.png" style="max-height: 500px;" /><br />
      <h5>Sleep Timer</h5>
    </td>
  </tr>
</table>

- **Seek Amount**: choose a 10-, 15-, or 20-second interval for press-and-hold seeking on the Previous and Next controls.
- **Lyric Support**: show a lyrics button on Now Playing when lyrics are available for the current track.
- **Sleep Timer**: pause playback after a selected duration. For audiobooks, WatchAmp can also stop at the end of a chapter.

See [Lyrics, Sleep Timer, and Seeking](Lyrics,-Sleep-Timer,-and-Seeking) for instructions.

## Appearance 

### Plex UltraBlur

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Now Playing With UltraBlur" src="images/Now_Playing.png" style="max-height: 500px;" /><br />
      <h5>Now Playing With UltraBlur</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="UltraBlur Setting" src="images/Settings_UltraBlur_v2.1.png" style="max-height: 500px;" /><br />
      <h5>UltraBlur Setting</h5>
    </td>
  </tr>
</table>

Enable Plex UltraBlur for a more modern and vibrant look using the current artwork's Plex color palette, or disable it to revert to the original design.

### Artwork Display

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Artwork Setting" src="images/Artwork_Setting.png" style="max-height: 500px;" /><br />
      <h5>Artwork Setting</h5>
    </td>
  </tr>
</table>

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Artwork Display Off" src="images/Artwork_off.png" style="max-height: 500px;" /><br />
      <h5>Artwork Display Off</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Expanded Artwork" src="images/Artwork_expanded.png" style="max-height: 500px;" /><br />
      <h5>Expanded Artwork</h5>
    </td>
     <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Full Screen Artwork" src="images/Artwork_full.png" style="max-height: 500px;" /><br />
      <h5>Full Screen Artwork</h5>
    </td>
  </tr>
</table>

Choose how Now Playing behaves after a few seconds without interaction:

- **Off** keeps the normal controls visible.
- **Expanded Artwork** shows larger artwork with title and artist over the background.
- **Full Screen Artwork** lets artwork fill the screen.

## Storage

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Download Storage Settings" src="images/Settings_storage_1.png" style="max-height: 500px;" /><br />
      <h5>Download Storage Settings</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Cache Storage Settings" src="images/Settings_storage_2.png" style="max-height: 500px;" /><br />
      <h5>Cache Storage Settings </h5>
    </td>
  </tr>
</table>

In the **Storage Settings** page, you can view the total number of downloaded and pre-cached songs currently being stored on your watch. Use **Clear Downloads** and **Clear Play Cache** to quickly removed downloaded and cached tracks and artwork from your watch.

**WatchAmp v3** and later includes two new buttons, **Recover Missing Downloads** and **Refresh Download Artwork**. **WatchAmp v4.3** and later includes a new **Clear Chapter Cache** option.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Download Storage Settings" src="images/screenshot_setting_download.3.png" style="max-height: 500px;" /><br />
      <h5>Download Recovery Settings</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Clear Chapter Cache Settings" src="images/Settings_storage_2.png" style="max-height: 500px;" /><br />
      <h5>Clear Chapter Cache Settings</h5>
    </td>
  </tr>
</table>

- **Recover Missing Downloads**: If local downloads disappear during an app update, use this button to rescan the local storage. This button is **Disabled** while streaming or local playback is occurring to avoid corrupting tracks. Simply pause playback on **Now Playing** to enable.
- **Refresh Download Artwork**: If local download album art has disappeared or become corrupted, use this button to force a re-pull of missing artwork from the active server. **Disabled** when streaming or downloading additional tracks due to bandwidth needs. Simply pause playback on **Now Playing** to enable.
- **Clear Chapter Cache**: Use this button to clear local chapter metadata from the watch when users have Audiobook libraries.

WatchAmp currently has a maximum **Download** limit of 10,000 tracks for on device playback, so long as the device has enough storage. **WatchAmp v1** has a limit of 100 tracks for on device playback.

WatchAmp limits playback **Pre-Cache** content to 500 MB of space. 

## Purchase

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="No WatchAmp Premium License" src="images/Settings-Premium.png" style="max-height: 500px;" /><br />
      <h5>No WatchAmp Premium License</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="WatchAmp Premium License Active" src="images/Settings-Premium-Active.png" style="max-height: 500px;" /><br />
      <h5>WatchAmp Premium License Active</h5>
    </td>
  </tr>
</table>

Purchase and check your WatchAmp Premium license status here. To restore previous purchases, please use the WatchAmp iPhone Companion App installed on your iPhone. 

_NOTE: If you have a legacy WatchAmp Premium Annual Subscription, it is automatically upgraded to a Lifetime license at no additional cost. If you have an active legacy Monthly Subscription, it will expire at the end of its period and you will be able to purchase a Lifetime license at that time. Please contact [help@nerdypup.com](mailto:help@nerdypup.com) if there are any questions or issues._


## Sign Out

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Sign Out Button" src="images/Sign_Out.png" style="max-height: 500px;" /><br />
      <h5>Sign Out Button</h5>
    </td>
  </tr>
</table>

Use the Sign Out button to sign out of the active server.
