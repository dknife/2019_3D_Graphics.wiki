``` python
# 문자열의 출력
print("hello")
print('hello')
print('hel"lo')
print("hel'lo")

# 변수
a = 5
a = 6
b = 3.1
c = a * b
print(c)

# 배열 - 비스무리한 자료형 list
arr = [1, 2, 3, 4]
print(arr[0], arr[1], arr[2], arr[3])
# 파이썬 리스트와 배열의 가장 큰 차이는 무엇일까?
arr = [1, "OK?", "really?", True, 3.2]
print(arr[0], arr[1], arr[2], arr[3], arr[4])

# 조건 분기 (conditional jump)
# if 조건식 :
#    만족할 때 이걸 수행하시오
a = 1
if a > 2:
    print("2보다 큽니다")
else:
    print("2보다 크지 않습니다")

# if - elif - else
score = 80
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
elif score >= 70:
    print("C")
elif score >= 60:
    print("D")
else:
    print("F")
```