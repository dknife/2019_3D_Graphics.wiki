``` python
# functions in python

# C style
#returnType functionName(argType arg, argType arg...) {
#    do something;
#    return something;
#}


def my_func(arg1, arg2):
    print(arg1, arg2)
    return arg1 + arg2


result = my_func(1, 2)
print(result)

result = my_func([1, 2], [3, 4])
print(result)


def operations(a, b):
    res1 = a + b
    res2 = a - b
    res3 = a * b
    res4 = a / b
    return res1, res2, res3, res4


a, b, c, d = operations(5, 2)
print(a, b, c, d)

a = 1
b = 2
a, b = b, a
print(a,b)
```