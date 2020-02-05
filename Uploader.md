The Uploader is a class for convenient file uploads.

## Upload photo to the message
```python
from saya import Uploader

# upload photos and get response
response = vk.uploader.message_photo(["file1.png", "file2.png"], peer_id=123)
# format response to ["photo1_1", "photo1_2"]
photos = Uploader.format(response, "photo")
# send result
vk.messages.send(attachment=",".join(photos), peer_id=123, random_id=111222)
```
