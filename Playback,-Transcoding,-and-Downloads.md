Use this guide to understand how playback, volume, and downloads work in WatchAmp.

## Streaming From Plex, Jellyfin, and Navidrome

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Now Playing" src="images/Now_Playing.png" style="max-height: 500px;" /><br />
      <h5>Now Playing</h5>
    </td>
  </tr>
</table>

When your Plex, Jellyfin, or Navidrome server is reachable, WatchAmp can stream music and audiobooks directly to Apple Watch. When streaming, WatchAmp attempts to fast-start supported codecs. If bandwidth and resources are available, it then pre-caches upcoming queue items to improve playback.

For best results:

- keep Apple Watch connected to WiFi or cellular
- connect Bluetooth headphones before starting playback
- keep the active server awake and reachable
- enable Transcodes in WatchAmp's settings page
- use downloads when you know the network will be unreliable

## Transcoding Audio

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Transcode Settings" src="images/Settings-Playback-Transcoding.png" style="max-height: 500px;" /><br />
      <h5>Transcode Settings</h5>
    </td>
  </tr>
</table>

Apple Watch supports common playable formats including AAC, MP3, Apple Lossless (ALAC), WAV, AIFF, M4A, M4B, and CAF. Direct Play may not work for other formats such as FLAC or OPUS. To play unsupported formats, enable Transcoding at **Settings ➜ Playback ➜ Transcode**.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Transcode Quality Settings" src="images/Settings-Transcode_Qual.png" style="max-height: 500px;" /><br />
      <h5>Transcode Quality Settings</h5>
    </td>
  </tr>
</table>

You can switch between 128 kbps, 256 kbps, and 320 kbps transcode quality in WatchAmp's Playback settings.

_While WatchAmp does support Plex, Jellyfin, and Navidrome Direct Play for Apple approved codecs, Direct Play can be very bandwidth intensive and can sometimes starve watchOS network resources, especially on older devices. It is highly recommended to leave Transcoding enabled for the best WatchAmp playback experience._

## Local Playback

Downloaded tracks and audiobooks play from Apple Watch storage. Local playback is useful when you are away from the server, away from a reliable network, or in an area with poor cellular coverage.

Some tracks may be prepared as a local playable file before playback. This can make difficult tracks more reliable on Apple Watch.

## Headphones and Speaker Playback

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Speaker Settings" src="images/Settings-Bluetooth-Speaker.png" style="max-height: 500px;" /><br />
      <h5>Bluetooth & Speaker Settings</h5>
    </td>
  </tr>
</table>

Bluetooth headphones are recommended for music playback from Apple Watch. watchOS may require or strongly prefer a Bluetooth audio route for long-form audio. Not all Apple Watches support playback over their external speaker.

If playback does not start:

1. Connect Bluetooth headphones to Apple Watch.
2. Start the track again.
3. Wait a moment for the route to connect.
4. Try a downloaded track if streaming still does not start.

## Volume

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Volume HUD" src="images/Vol_Hud.png" style="max-height: 500px;" /><br />
      <h5>Volume HUD</h5>
    </td>
  </tr>
</table>

Use the Digital Crown or headphone controls to change volume.

The volume shown in WatchAmp follows Apple Watch volume. If your headphones change volume, WatchAmp updates to match it.

## Downloads

Downloads provide a local playback option.

Downloaded files are useful when:

- you expect to be offline
- the active server may not be reachable
- streaming is unreliable
- you want to reduce startup delays for specific tracks

_Downloading to Apple Watch can be a slow process, especially if the Apple Watch is paired with a nearby iPhone. It is recommended to completely disable BlueTooth on the paired iPhone in Settings -> Bluetooth and make sure your Apple Watch is connected to WiFi for the best download experience. Extensive downloading may also drain the Apple Watch battery during the download process._

## Downloads Library

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Choose Library" src="images/On_Device_books_music.png" style="max-height: 500px;" /><br />
      <h5>Choose Library</h5>
    </td>
  </tr>
</table>

When completed local downloads exist, WatchAmp can expose a Downloads library for **Music** and **Audiobooks** in the Library flow.

The **Downloads Music** library can include:

- Artists
- Albums
- Playlists
- All Downloads

The **Downloads Books** library can include:

- Authors
- Books
- All Downloads

If all downloaded content is removed, the Downloads libraries will no longer appear.

## Managing Downloads

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Downloads Queue" src="images/Downloads.png" style="max-height: 500px;" /><br />
      <h5>Downloads Queue</h5>
    </td>
  </tr>
</table>

Use the Downloads screen to:

- review local tracks
- play downloaded tracks
- delete downloaded content
- confirm what is available offline

Deleting all downloaded tracks removes the local offline library.

## Offline Listening Tips

- Download music before leaving WiFi.
- If downloads are slow and your iPhone is nearby, completely disable Bluetooth on your iPhone in Settings -> Bluetooth. This forces communication with Apple Watch over WiFi, but may increase battery drain on the Apple Watch.
- Open Downloads once before leaving to confirm the tracks are present.
- Keep Bluetooth headphones paired with Apple Watch.
- Leave enough free storage on Apple Watch for new downloads.
