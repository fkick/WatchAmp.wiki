Use this guide to understand how playback, volume, and downloads work in WatchAmp.

## Streaming From Plex & Jellyfin
<p align="center"><img alt="Now Playing" src="https://github.com/user-attachments/assets/1cc6ad6b-9bce-493a-a324-b3f56997afad" /></p>

When your Plex or Jellyfin server is reachable, WatchAmp can stream music directly to Apple Watch. When streaming, WatchAmp will attempt to fast start music playback for supported codecs. If there is enough bandwidth and resources available, WatchAmp will then pre-cache upcoming tracks in the queue to ensure the best playback experience. 

For best results:

- keep Apple Watch connected to WiFi or cellular
- connect Bluetooth headphones before starting playback
- keep the Plex or Jellyfin server awake and reachable
- enable Transcodes in WatchAmp's settings page
- use downloads when you know the network will be unreliable

## Transcoding Audio
<p align="center">
<img  alt="Transcode Settings" src="https://github.com/user-attachments/assets/5a4152fc-d127-421e-942c-632cf4dc5e9e" /></p>

Apple Watch natively supports AAC, MP3, Apple Lossless (ALAC), WAV, and AIFF audio codecs. Apple Watch does not support Direct Play for other formats like FLAC or OPUS. To play these files, you can enable Transcoding in WatchAmp's settings at Settings ➜ General ➜ Transcoding.

<p align="center">
<img alt="Transcode Quality Settings" src="https://github.com/user-attachments/assets/7f6ac823-8fa2-42b6-89bf-0bc43829b713" /></p>

You can switch between 128 kbps and 256 kbps bitrates for transcodes in WatchAmp's Transcode Settings.

_While WatchAmp does support Plex and Jellyfin Direct Play for Apple approved codecs, Direct Play can be very bandwidth intensive and can sometimes starve watchOS network resources, especially on older devices. It is highly recommended to leave Transcoding enabled for WatchAmp playback._

## Local Playback

Downloaded tracks play from Apple Watch storage. Local playback is useful when you are away from your Plex or Jellyfin server, away from a reliable network, or in an area with poor cellular coverage.

Some tracks may be prepared as a local playable file before playback. This can make difficult tracks more reliable on Apple Watch.

## Headphones and Speaker Playback
<p align="center">
<img alt="External Speaker Settings" src="https://github.com/user-attachments/assets/6eb4722d-cb21-4734-b7ef-87751e0cf6bf" /></p>

Bluetooth headphones are recommended for music playback from Apple Watch. watchOS may require or strongly prefer a Bluetooth audio route for long-form audio. Not all Apple Watches support playback over their external speaker.

If playback does not start:

1. Connect Bluetooth headphones to Apple Watch.
2. Start the track again.
3. Wait a moment for the route to connect.
4. Try a downloaded track if streaming still does not start.

## Volume
<p align="center">
<img alt="Volume HUD" src="https://github.com/user-attachments/assets/471983de-d3f4-4e6f-97e5-14865e047d47" /></p>

Use the Digital Crown or headphone controls to change volume.

The volume shown in WatchAmp follows Apple Watch volume. If your headphones change volume, WatchAmp updates to match it.

## Downloads

Downloads provide a local playback option.

Downloaded files are useful when:

- you expect to be offline
- the Plex or Jellyfin server may not be reachable
- streaming is unreliable
- you want to reduce startup delays for specific tracks

_Downloading to Apple Watch can be a slow process, especially if the Apple Watch is paired with a nearby iPhone. It is recommended to completely disable BlueTooth on the paired iPhone in Settings -> Bluetooth and make sure your Apple Watch is connected to WiFi for the best download experience. Extensive downloading may also drain the Apple Watch battery during the download process._

## Downloads Library
<p align="center"><img alt="Choose Library" src="https://github.com/user-attachments/assets/5babc660-9992-4f3c-acf2-ea140d96b957" /></p>

When completed local downloads exist, WatchAmp can expose a Downloads library in the Library flow.

The Downloads library can include:

- Artists
- Albums
- Playlists
- All Downloads

If all downloaded music is removed, the Downloads library will no longer appear.

## Managing Downloads

<p align="center">
<img alt="Downloads Queue" src="https://github.com/user-attachments/assets/3df8ecd5-c25f-4ccb-a125-a65ce7c238df" /> </p>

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
