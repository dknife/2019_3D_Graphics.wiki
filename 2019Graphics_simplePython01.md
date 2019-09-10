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

```