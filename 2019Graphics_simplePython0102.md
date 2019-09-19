``` python

## 함수
# C style
# returnType functionName(argType1 arg1, argType2 arg2, ..., argTypeB argN) {
#     do something;
#     return result;
# }


def sum_three(a, b, c):
    return a + b + c

res = sum_three(1, 2, 3)
print(res)

def add(a, b):
    res = a + b
    return res


print(add(1, 2))
print(add(1.2, 2.2))
print(add("hello, ", "world"))

```