``` python
### 반복문 - for
sum = 0
for i in range(0, 10, 2):
    sum += i
    print(i)
print(sum)

arr = [5, 3, 2, 1, 10]
print(arr)

# 배열의 내용을 각각 출력해 보라.
for idx in range(0, 5, 1):
    print(arr[idx])

# step을 생략하면 step=1로 처리된다.
for idx in range(0, 5):
    print(arr[idx])

# 배열의 원소 개수가 바뀌면?
arr.append(7)
arr.append(8)
print(arr)

# 좋은 내장함수 len(list) -> 리스트의 원소 개수를 리턴한다.
print(len(arr))
for i in range(0, len(arr)):
    print(arr[i])

# for each
for e in arr:
    print(e)


arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# while 문을 이용하여 arr의 합을 구하라.
sum = 0
idx = 0
while idx < len(arr):
    sum += arr[idx]
    idx += 1
print(sum)

```