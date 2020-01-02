Keyboard - a class for creating and editing a keyboard for further sending it to a message

Creation example:
```python
from saya import Keyboard, Button

# Here we create a keyboard object that will be hidden by the user after pressing any button
keyboard = Keyboard(one_time=True)

# add button in keyboard
keyboard.add(Button("text", color=Button.SECONDARY, label="Hello, saya-chan!"))

# Compilation to send keyboard
compiled = keyboard.compile()

# send keyboard to message
vk.messages.send(keyboard=compiled, ...)
```