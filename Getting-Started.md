Use this guide the first time you set up WatchAmp.

## Requirements

- Apple Watch paired with your iPhone.
- WatchAmp installed on Apple Watch.
- Plex account with access to a Plex server or a Jellyfin account with access to a Jellyfin server.
- At least one Plex or Jellyfin music library. Non-music libraries will not work.
- Bluetooth headphones for Apple Watch playback.
- WiFi or cellular access when streaming.

## Install WatchAmp

1. Install the companion app on iPhone.
2. Use the companion app setup guide if the watch app is not installed automatically.
3. Confirm WatchAmp appears on Apple Watch.
4. Open WatchAmp on Apple Watch.

If the watch app does not appear, open the companion app and follow its watch installation guidance.

## Sign In to Plex

### Using WatchAmp watchOS App 
<p align="center"><img alt="Plex Signin on Watch" src="images/Watch_SignIn_Plex.png" />
<img alt="WatchAmp Plex Pin" src="https://github.com/user-attachments/assets/8e9a9b56-791a-46c7-a200-d79a42852720" /></p>


1. Open WatchAmp on Apple Watch.
2. Start the Plex sign-in flow.
3. WatchAmp requests a Plex PIN.
4. Use your phone, tablet, or computer to visit https://plex.tv/link and enter the PIN with your Plex account.
5. Return to Apple Watch and wait for sign-in to finish.

### Using WatchAmp iPhone Companion App 
<p align="center"><img height="600" alt="Plex Signin on iPhone" src="images/Servers_Login.png" />
<img height="600" alt="WatchAmp Plex Pin" src="images/Servers_Plex.png" /></p>

1. Open the WatchAmp companion app on iPhone.
2. Navigate to the **Servers** page and select **Plex**.
3. Press the **Start Plex Sign In** Button
4. WatchAmp requests a Plex PIN.
5. Use your iPhone, tablet, or computer to visit https://plex.tv/link and enter the PIN with your Plex account.
6. Return to **WatchAmp** on the **iPhone** and it will confirm that login is successful.
7. Once authenticated on iPhone, open **WatchAmp** on your Apple Watch. It will automatically connect to your Plex server with the authentication token from your iPhone.

_No Plex usernames or passwords are stored or transfered between iPhone and Apple Watch. Only the token provided by the Plex server after authentication is transfered to the Apple Watch._


## Sign In to Jellyfin
<p align="center"><img height="600" alt="Jellyfin Signin on Watch" src="images/Servers_Jelly.png" />
<img height="600" alt="Jellyfin Quick Connect on Watch" src="images/Servers_Jelly_QC.png" /></p>

1. Open the WatchAmp companion app on iPhone.
2. Navigate to the **Servers** page and select **Jellyfin**.
3. Enter the URL of your Jellyfin server in the **Server URL** field. Include the **http://** or **https://** in the URL. 
4. You can choose to use either a **User/Password** login flow or **Quick Connect** if your server supports it.
5. If using a **User/Password** login, enter the **username** and **password** in the proper fields and click **Connect to Jellyfin**.
6. If using **Quick Connect**, select **Quick Connect** and then the **Start Quick Connect Process** button to generate a code. Then login to your server's web gui and authenticate the **Quick Connect** request.
7. Once authenticated on iPhone, open **WatchAmp** on your Apple Watch. It will automatically connect to your Jellyfin server with the authentication token from your iPhone.

_No Jellyfin usernames or passwords are stored or transfered between iPhone and Apple Watch. Only the token provided by the Jellyfin server after authentication is transfered to the Apple Watch._


## Select a Server

After sign-in, WatchAmp shows Plex or Jellyfin servers available to your account.
<p align="center"><img alt="Server List" src="https://github.com/user-attachments/assets/0daf98fb-013e-4118-94a0-640bf75376f1" /></p>


1. Choose a reachable Plex or Jellyfin server.
2. Wait for WatchAmp to load your libraries.

## Select a Music Library
<p align="center"><img alt="Choose Library" src="https://github.com/user-attachments/assets/5babc660-9992-4f3c-acf2-ea140d96b957" /></p>

1. Open the **Library** tab.
2. Choose a music library.

<p align="center"><img alt="Choose Music Library" src="images/screenshot_library_v3.png" />
<img alt="Search" src="https://github.com/user-attachments/assets/2e2776c0-2ce9-43fc-942b-7f51b86e5e5c" />
<img alt="Browse Artists" src="https://github.com/user-attachments/assets/10f3e03a-ec60-4dfb-ab5a-366e582ae7ba" />
<img alt="Artist List" src="https://github.com/user-attachments/assets/d45ebdb4-b31c-4202-9c9d-f070150e3fa3" /> </p>


3. Browse artists, albums, playlists, or search.

If local downloads exist, WatchAmp may also expose a Downloads library so you can browse downloaded music without relying on network access.

## Start Playback
<p align="center">
<img alt="Now Playing" src="https://github.com/user-attachments/assets/5e83dd4a-5e3b-4471-920e-ba17130e67da" />

</p>


1. Connect Bluetooth headphones to Apple Watch.
2. Pick a track, album, playlist, or downloaded item.
3. Start playback.
4. Use **Now Playing** to pause, resume, skip, or adjust volume.
5. Long press on the album artwork to reveal additional commands such as **Add to Favorites, View Artist,** or **View Album**.

## Before You Leave Home

- Open WatchAmp and confirm your Plex or Jellyfin library loads.
- Start one track while your headphones are connected.
- Download music you want to play offline.
- Confirm downloaded tracks appear in Downloads. 
- Put Apple Watch into Airplane Mode and Disable WiFi to test offline download playback.
- Make sure Apple Watch has enough battery for playback.
