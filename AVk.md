## Basic usage
AVk class is the asynchronous version of the Vk class.
```python
import asyncio
from saya import AVk

vk = AVk(token="")


async def main():
    # Simple message sending.
    await vk.messages.send(
        message="Hello, Saya ^^.",
        peer_id=123123,
        random_id=123123123
    )


if __main__ == "__name__":
    # Start main function
    loop = asyncio.get_event_loop()
    loop.run_until_complete(main())
```
## Calling VK API methods
The method call is similar to the regular Vk class, but since it is an asynchronous call, we add the `await` keyword...
```python
await vk.messages.send(
    message="Hello, Saya ^^.",
    peer_id=123123, random_id=123123123
)
```

To get the answer from the call, just put it in a variable.
```python
response = await vk.users.get(user_ids="akihayase")
print(response)
```

## Receive real-time events
### Simple usage:
```python
async def main():
    async for event in vk.longpoll.listen(True):
        print(event)
```

### Using with functions
```python
@vk.on_message_new
async def get_message(event):
    print(event)

async def main():
    await vk.start_isten()
```

### OOP style
```python
class MyAVk:
    async def message_new(self, event):
        print(event)

async def main():
    await vk.start_listen()

if __name__ == "__main__":
    vk = MyAVk(token="...")
    # ...
```