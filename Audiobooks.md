# Audiobooks

WatchAmp can browse, stream, download, and resume audiobooks from supported Plex, Jellyfin, Navidrome, and Audiobookshelf libraries. Audiobook support is still considered to be in **beta** and may have some unexpected playback issues. 

_NOTE: Due to both watchOS and Audiobookshelf transcode limitations for downloaded content, Audiobooks with EAC3 codec media cannot be downloaded to WatchAmp form an Audiobookshelf server. Please either preconvert to AAC/MP3 or use Plex/Navidrome/Jellyfin for EAC3 audiobooks.__

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Now Playing" src="images/AudioBooks.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Now Playing</h5>
    </td>
  </tr>
</table>

## Set Up an Audiobook Library

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Library Setting" src="images/Audiobook_Library.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Library Setting</h5>
    </td>
  </tr>
</table>

1. On Apple Watch, open **Settings**.
2. Open the **Library** section.
3. Turn on **Audiobook Library** for the library that contains books.
4. Return to **Library** and choose the audiobook library.

When a library has the **Audiobook Library** setting enabled, Library Hub names will change to **Authors** and **Books** instead of **Artists** and **Albums**. Also, **albums** with multiple tracks (ie MP3/FLAC multitrack audiobooks) in the library are treated as a single virtual **Book** and will display as a single media file in the library view and in the play queue. Play progress and total content time is based on the full length of the album rather than a track. Audiobook controls for speed and chapter navigation are now displayed on the Now Playing page for these virtual **Books**.

Turning off the **Audiobook Library** setting will revert the library to a Music library and album display and labels will return. Single **Books** will revert to albums with multiple tracks, etc.

Jellyfin **Book** type libraries, and libraries named as "Book", "Books", or "Audiobooks" from any media server will automatically enable this **Audiobook Library** setting on first use. All Audiobookshelf libraries will default ot the **Audiobook** library type.

When there is locally downloaded content from Music and Audiobook libraries on the watch, WatchAmp will now split the content into **Downloaded Music** and **Downloaded Books** libraries.

## Playing a Book

Select a book from your library to begin playback. If a queue is already active, WatchAmp offers to replace it, play the book next, or add it later. WatchAmp remembers progress for audiobooks and resumes from your last saved position when possible.

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Library View" src="images/Books_Library.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Library View</h5>
    </td>
  </tr>
</table>

## Now Playing Controls

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Now Playing Screen" src="images/AudioBooks.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Now Playing Screen</h5>
    </td>
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Speed Controls" src="images/Playback_Speed.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Speed Controls</h5>
    </td>
     <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Chapter Controls" src="images/Book_Chapters.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Chapter Controls</h5>
    </td>
  </tr>
</table>

When an audiobook is playing, the Now Playing screen includes these additional controls:

- **Playback Speed**: choose 1×, 1.25×, 1.5×, 1.75×, or 2×.
- **Chapters**: open the chapter list and tap a chapter to jump to it. The current chapter is identified in the list.
- **View Author** and **View Book**: long press the artwork to navigate to the current book or author.
- **Sleep Timer**: choose a duration or stop at the end of the current chapter.

## Long Press Controls

<table align="center" style="border: none; border-collapse: collapse;">
  <tr style="border: none; background: none;">
    <td align="center" style="border: none; background: none; padding: 10px;">
      <img alt="Audiobook Long Press Controls" src="images/Audiobook_long_press.png" style="max-height: 500px;" /><br />
      <h5>Audiobook Long Press Controls</h5>
    </td>
  </tr>
</table>

When a user long presses on an audiobook file, they are presented with the following controls:

- **Play Book**: immediately adds the audiobook to the play queue and starts playbook.
- **Play Next**: adds the audiobook to the play queue as the next track.
- **Play Later** adds the audiobook to the play queue after all other items in the current queue.
- **Download**: downloads all parts of the audiobook to the Apple Watch.
- **Add to Favorites**: adds the audiobook to the local **Favorites** playlist.

## Chapters

Chapter availability depends on the server and the source file metadata. WatchAmp will attempt to read embedded chapters in M4B Audiobook files and MP3 files that contain ID3 metadata with Overdrive Chapter Markers. If no embedded chapters are available, WatchAmp may use a book's individual Parts as navigable sections.

Unfortunately, Plex strips out Overdrive Chapter Marker ID3 tags, so Overdrive Chapter Marker ID3 is only available on Jellyfin and Navidrome hosted libraries. With Plex servers, WatchAmp always treats the individual part files as chapters for MP3 Audiobooks.

For Audiobookshelf libraries, WatchAmp will use the chapters provided by the server.

## Offline Audiobooks

Download a book or its parts to listen without network access. Downloaded books are grouped together in Downloads and are kept separate from downloaded music in the on-device library picker.

See [Playback, Transcoding, and Downloads](Playback,-Transcoding,-and-Downloads) for general offline playback guidance.
