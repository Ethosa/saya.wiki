The Uploader is a class for convenient file uploads.

## Methods reference
-   [Import](https://github.com/Ethosa/saya/wiki/Uploader#import)
-   [Basic usage](https://github.com/Ethosa/saya/wiki/Uploader#basic-usage)
-   [album_photo](https://github.com/Ethosa/saya/wiki/Uploader#upload-photo-to-the-album)
-   [audio](https://github.com/Ethosa/saya/wiki/Uploader#upload-audio)
-   [chat_photo](https://github.com/Ethosa/saya/wiki/Uploader#upload-and-update-conversation-photo)
-   [cover_photo](https://github.com/Ethosa/saya/wiki/Uploader#upload-and-update-group-cover-photo)
-   [document](https://github.com/Ethosa/saya/wiki/Uploader#upload-document)
-   [document_message](https://github.com/Ethosa/saya/wiki/Uploader#upload-document-to-the-message)
-   [message_photo](https://github.com/Ethosa/saya/wiki/Uploader#upload-photo-to-the-message)

## Import
```python
from saya import Uploader  # for `Uploader.format` method
```

## Basic usage
```python
vk = Vk(...)
response = vk.uploader.METHOD_NAME(...)
response = Uploader.format(response, response_type)
# response_type can be "photo", "video", "doc", etc. default is "photo"
```

### Upload photo to the album
```python
response = vk.uploader.album_photo(["file.png"], ALBUM_ID, group_id=GROUP_ID, caption="hello saya")
# group_id and caption is optional.
```

### Upload audio
```python
response = vk.uploader.audio(
    "rock.ogg", artist="Saya", title="Rock"
)
# artist and title is optional
```

### Upload and update conversation photo
```python
response = vk.uploader.chat_photo(
    "cover.png", CHAT_ID, crop_x=0, crop_y=0,
    crop_width=None
)
# crop params is optional.
```

### Upload and update group cover photo
```python
response = vk.uploader.cover_photo(
    "cover.png", GROUP_ID,
    crop_x=0, crop_y=0, crop_x2=795, crop_y2=200
)
# crop params is optional.
```

### Upload document
```python
response = vk.uploader.document(
    "documents.7z", group_id=0, title="",
    tags="", return_tags=0, is_wall=False
)
```

### Upload document to the message
```python
response = vk.uploader.document_message(
    "audio.ogg", PEER_ID, doc_type="audio_message",
)
response = Uploader.format(response, "doc")
vk.messages.send(attachment=response, peer_id=PEER_ID, random_id=111222)
```

### Upload photo to the message
```python
response = vk.uploader.message_photo(["file1.png", "file2.png"], peer_id=123)
# format response to "photo1_1,photo1_2"
photos = Uploader.format(response, "photo")
# send result
vk.messages.send(attachment=photos, peer_id=123, random_id=111222)
```
