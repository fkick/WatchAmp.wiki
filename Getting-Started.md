Use this guide the first time you set up WatchAmp.

## Requirements

- Apple Watch paired with your iPhone.
- WatchAmp installed on Apple Watch.
- A Plex, Jellyfin, Navidrome, or Audiobookshelf account with access to a compatible server.
- At least one music or audiobook library on that server.
- Bluetooth headphones for Apple Watch playback.
- WiFi or cellular access when streaming.

## Install WatchAmp

1. Install the companion app on iPhone.
2. Use the companion app setup guide if the watch app is not installed automatically.
3. Confirm WatchAmp appears on Apple Watch.
4. Open WatchAmp on Apple Watch.

If the watch app does not appear, open the companion app and follow its watch installation guidance.

## Sign In to Plex

You can connect to Plex using the **Plex Pin** method on either the Apple Watch or the iPhone companion app.

### Using WatchAmp watchOS App 

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Watch Sign-In Options" src="images/Watch_SignIn_Plex.png" style="max-height: 500px;" /><br />
      <h5>Watch Sign-In Options</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="WatchAmp Plex Pin" src="images/Plex_Sign_in.png" style="max-height: 500px;" /><br />
      <h5>Plex Pin on Watch</h5>
    </td>
  </tr>
</table>


1. Open WatchAmp on Apple Watch.
2. Start the Plex sign-in flow.
3. WatchAmp requests a Plex PIN.
4. Use your phone, tablet, or computer to visit https://plex.tv/link and enter the PIN with your Plex account.
5. Return to Apple Watch and wait for sign-in to finish.

### Using WatchAmp iPhone Companion App 

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Plex Sign in on iPhone" src="images/Servers_Login.png" style="max-height: 600px;" /><br />
      <h5>Plex Sign-in on iPhone</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="WatchAmp Plex Pin" src="images/Servers_Plex.png" style="max-height: 600px;" /><br />
      <h5>Plex Pin on iPhone</h5>
    </td>
  </tr>
</table>

1. Open the WatchAmp companion app on iPhone.
2. Navigate to the **Servers** page and select **Plex**.
3. Press the **Start Plex Sign In** Button
4. WatchAmp requests a Plex PIN.
5. Use your iPhone, tablet, or computer to visit https://plex.tv/link and enter the PIN with your Plex account.
6. Return to **WatchAmp** on the **iPhone** and it will confirm that login is successful.
7. Once authenticated on iPhone, open **WatchAmp** on your Apple Watch. It will automatically connect to your Plex server with the authentication token from your iPhone.

_No Plex usernames or passwords are stored or transfered between iPhone and Apple Watch. Only the token provided by the Plex server after authentication is transfered to the Apple Watch._


## Sign In to Jellyfin

You can connect Jellyfin on Apple Watch with **Quick Connect**, or use the iPhone companion app.

### Apple Watch Quick Connect

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Watch Sign-In Options" src="images/Watch_SignIn_Plex.png" style="max-height: 500px;" /><br />
      <h5>Watch Sign-In Options</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Jellyfin Quick Connect on Watch" src="images/Watch_SignIn_Jelly_QC.png" style="max-height: 500px;" /><br />
      <h5>Jellyfin Quick Connect</h5>
    </td>
  </tr>
</table>

1. On Apple Watch, choose **Sign In with Jellyfin**.
2. Enter the Jellyfin server URL, including **http://** or **https://**.
3. Choose **Continue** to receive a Quick Connect code.
4. On another device signed in to your Jellyfin server, approve the code in Jellyfin's Quick Connect flow.
5. Return to WatchAmp and wait for sign-in to finish.

### iPhone Companion App

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Jellyfin Sign-in" src="images/Servers_Jelly.png" style="max-height: 600px;" /><br />
      <h5>Jellyfin Sign-In</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Jellyfin Quick Connect on Phone" src="images/Servers_Jelly_QC.png" style="max-height: 600px;" /><br />
      <h5>Jellyfin Quick Connect</h5>
    </td>
  </tr>
</table>

1. Open the WatchAmp companion app and choose **Servers** > **Jellyfin**.
2. Enter the server URL, or use **Automatically Find Server** when available.
3. Choose **Password** or **Quick Connect**.
4. Complete sign-in, then allow the companion app to send the connection to Apple Watch.

_No Jellyfin usernames or passwords are stored or transfered between iPhone and Apple Watch. Only the token provided by the Jellyfin server after authentication is transfered to the Apple Watch._

## Sign In to Navidrome

You can connect Navidrome on Apple Watch using **Quick Connect** and the **Navidrome Jellyfin API**, or use the iPhone companion app.

NOTE: Navidrome Quick Connect is experimental. It requires Navidrome's Jellyfin API, server 0.64 or later and may not support every feature.

### Apple Watch Quick Connect

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Watch Sign-In Options" src="images/Watch_SignIn_Plex.png" style="max-height: 500px;" /><br />
      <h5>Watch Sign-In Options</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Navidrome Quick Connect on Watch" src="images/Watch_SignIn_Nav_QC.png" style="max-height: 500px;" /><br />
      <h5>Navidrome Quick Connect</h5>
    </td>
  </tr>
</table>

1. On Apple Watch, choose **Sign In with Navidrome**.
2. Enter the Navidrome server URL, including **http://** or **https://**.
3. Choose **Continue** to receive a Quick Connect code.
4. On another device signed in to your Navidrome server, approve the code in Navidrome's Quick Connect flow.
5. Return to WatchAmp and wait for sign-in to finish.

### iPhone Companion App

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Navidrome Sign-in" src="images/Servers_Navidrome.png" style="max-height: 600px;" /><br />
      <h5>Navidrome Sign-In</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Jellyfin Quick Connect on Phone" src="images/Servers_Nav_QC.png" style="max-height: 500px;" /><br />
      <h5>Navidrome Quick Connect</h5>
    </td>
  </tr>
</table>

1. Open **Servers** and choose **Navidrome**.
2. Enter the Navidrome server URL, including **http://** or **https://**.
3. Choose **Password** and enter your username and password, or choose **Quick Connect** if your server has Navidrome's Jellyfin API enabled.
4. Complete the connection and wait for the credentials to be sent to Apple Watch.

## Sign In to Audiobookshelf

You can connect Audiobookshelf on Apple Watch or through the use of the iPhone companion app.


### Apple Watch Sign In

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Watch Sign-In Options" src="images/Watch_SignIn_Plex.png" style="max-height: 500px;" /><br />
      <h5>Watch Sign-In Options</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobookshelf Sign In on Watch" src="images/Watch_SignIn_ABS.png" style="max-height: 500px;" /><br />
      <h5>Audiobookshelf Sign In</h5>
    </td>
  </tr>
</table>

1. On Apple Watch, choose **Sign In with Audiobookshelf**.
2. Enter the Audiobookshelf server URL, including **http://** or **https://**.
3. Next, enter your server's username and password and then click **Sign In**


### iPhone Companion App

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobookshelf Sign In" src="images/Servers_ABS.png" style="max-height: 600px;" /><br />
      <h5>Audiobookshelf Sign In</h5>
    </td>
  </tr>
</table>

1. Open **Servers** and choose **Audiobookshelf**.
2. Enter the Audiobookshelf server URL, including **http://** or **https://**.
3. Next, enter your server's username and password and then click **Connect Audiobookshelf**
4. Complete the connection and wait for the credentials to be sent to Apple Watch.

## Select a Server

After sign-in, WatchAmp shows Plex, Jellyfin, Navidrome servers available to your account. You can only connect to one media server at a time.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Server List" src="images/server_list.png" style="max-height: 500px;" /><br />
      <h5>Server List</h5>
    </td>
  </tr>
</table>

1. Choose the reachable active server.
2. Wait for WatchAmp to load your libraries.

## Select a Music or Audiobooks Library

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Choose Library" src="images/Choose_library.png" style="max-height: 500px;" /><br />
      <h5>Choose Library</h5>
    </td>
  </tr>
</table>

1. Open the **Library** tab.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
   <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Choose Music Library" src="images/screenshot_library_v3.png" style="max-height: 500px;" /><br />
      <h5>Choose Music Library</h5>
    </td>
</table>

2. Choose a music or audiobook library.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
     <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Browse By Letter" src="images/Browse_Letter.png" style="max-height: 500px;" /><br />
      <h5>Browse By Letter</h5>
    </td>
    </td>
     <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Browse Artists" src="images/Browse_Artists.png" style="max-height: 500px;" /><br />
      <h5>Browse Artists</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Search" src="images/Search.png" style="max-height: 500px;" /><br />
      <h5>Search</h5>
    </td>
  </tr>
</table>

3. Browse Hubs for Artists, Albums, Playlists, Books, Authors, or use the Search page. Libraries marked as **Audiobook Library** in Settings use Books and Authors Hubs instead of Artists and Albums.

If local downloads exist, WatchAmp may also expose a Downloads library for music and books so you can browse downloaded content without relying on network access.

## Start Playback

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Now Playing" src="images/Now_Playing.png" style="max-height: 500px;" /><br />
      <h5>Now Playing</h5>
    </td>
  </tr>
</table>

1. Connect Bluetooth headphones to Apple Watch.
2. Pick a track, album, playlist, or downloaded item.
3. Start playback.
4. Use **Now Playing** to pause, resume, skip, or adjust volume.
5. Long press on the album artwork to reveal additional commands such as **Add to Favorites, View Artist,** or **View Album**.

## Before You Leave Home

- Open WatchAmp and confirm your library loads.
- Start one track while your headphones are connected.
- Download music you want to play offline.
- Confirm downloaded tracks appear in Downloads. 
- Put Apple Watch into Airplane Mode and Disable WiFi to test offline download playback.
- Make sure Apple Watch has enough battery for playback.
