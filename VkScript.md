You could already see on the README page that VkScript translates Python code into the VKScript code.

## Reference
-   [Basic usage](https://github.com/Ethosa/saya/wiki/VkScript#basic-usage)
-   [Now support](https://github.com/Ethosa/saya/wiki/VkScript#now-support)
-   [Execute usage](https://github.com/Ethosa/saya/wiki/VkScript#with-execute)
-   [Async usage](https://github.com/Ethosa/saya/wiki/VkScript#async)

## Basic usage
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

## Now support
- Translate variables.
- "for" cycle (with range function, enumerate function or list object).
- Translate function (without arguments).
- usage API.method(arg1=smth, arg2=123) instead of API.method({"arg1": smth, "arg2": 123}).
- list.index(), list.append(), list.pop() etc.
- ternary operators.

## With Execute
We have translated the code. But is it possible to run it in VK? It is possible.
```python
response = vk.execute(VkScript().translate(script))
print(response)
```

```python
response = vk.pyexecute(script)
print(response)
```

## Async
You can also call the translate method with async.
```python
vks = VkScript()
response = await vks.atranslate()
print(response)
```
