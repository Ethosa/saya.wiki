You could already see on the README page that VkScript translates Python code into the VKScript code.

Import:
```python
from saya import VkScript
```

Now create a variable in which there will be python code.
```python
script = """
# This is comment
test_var = 0
for i in range(1, 100):
    test_var = i * i + test_var*i
return test_var
"""
```
Now we will try to translate the code.
```python
print(VkScript().translate(script))
```
## With Execute
We have translated the code. But is it possible to run it in VK? It is possible.
```python
response = vk.execute(VkScript().translate(script))
print(response)
```