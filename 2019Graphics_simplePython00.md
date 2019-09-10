``` python
# print something
print('hello')
print("hello")
print("hel'lo")
print('hel"lo', 3, 4, 5)

# 변수
a = 2
b = 3.1
c = a * b
print(c)

# 배열-비스무리한 자료형: list
a = [1, 2, 3, 4]  # list
print(a[0], a[1], a[2])

a = [1, "나는 스트링", 1.1, True]
print(a[0], a[1], a[2], a[3])

### 조건 분기 (if-else)
a, b = 1, 2
print("a가 커유?")
if a > b:
    print("야, a가 커유")
else:
    print("아뉴, b가 커유")

### 반복문
for i in range(0, 10):
    print(i)

a = [1, "나는 스트링", 1.1, True]
print(a)

for i in range(0, 4):
    print(a[i])

for i in range(0, 4, 2):
    print(a[i])

for e in a:
    print(e)

i = 0
while i < 4:
    print(a[i])
    i += 1

#### 메소드
myList = [1, 2]
myList.append(5)
print(myList)

# 리스트에 담긴 원소의 합을 구하라
list_sum = 0
for e in myList:
    list_sum += e
print(list_sum)

list_sum = 0
for i in range(0, len(myList)):
    list_sum += myList[i]
print(list_sum)
```