# Python 02 | 입력과 자료형 변환

> 코드트리 Python 기초 학습 및 입력 데이터 처리 기술 노트.

| 항목 | 내용 |
| --- | --- |
| 학습 범위 | Chapter 2까지 완료(사용자 보고); 대화에서 확인한 입력, split(), map(), 자료형 변환, 언패킹 |
| 검증 상태 | 개념 학습 및 진도 보고 완료; 독립 풀이 및 전체 챕터 세부 목차 확인 전 |
| 예제 | 설명용 코드 및 예상 출력이며 실제 실행 결과나 서버 측정값이 아님 |

## 1. input()과 자료형

`input()`은 표준 입력에서 한 줄을 읽어 문자열(str)을 반환한다. 숫자를 입력해도 자동으로 정수로 바뀌지 않는다.

```python
a = input()  # 입력: 10
print(type(a))  # <class 'str'>
print(a + '20')  # 1020
print(int(a) + 20)  # 30
```

| 변환 함수 | 예시 | 결과 |
| --- | --- | --- |
| `int()` | `int('22')` | `22` |
| `float()` | `float('3.5')` | `3.5` |
| `str()` | `str(22)` | `'22'` |

`int('3.5')`는 ValueError를 발생시킨다. `int(3.5)`는 3으로 소수 부분을 버린다.

## 2. split(): 문자열 분리

문자열 메서드 `split()`은 구분자를 기준으로 분리한 새로운 리스트를 반환한다. 원본 문자열은 변경하지 않는다. 구분자 생략 시 연속된 공백 문자를 하나의 구분으로 처리하고 앞뒤 공백은 무시한다.

```python
text = '10 20 30'
arr = text.split()
print(arr)           # ['10', '20', '30']
print(type(arr))     # <class 'list'>
print(type(arr[0]))  # <class 'str'>
print(text)          # 10 20 30
```

| 예제 | 반환값 |
| --- | --- |
| `'a  b'.split()` | `['a', 'b']` |
| `'a,b,c'.split(',')` | `['a', 'b', 'c']` |
| `'a,,b'.split(',')` | `['a', '', 'b']` |
| `''.split()` | `[]` |

명시적으로 구분자를 지정할 때는 연속된 구분자 사이의 빈 문자열도 포함될 수 있다.

## 3. map(): 요소별 함수 적용

`map(function, iterable)`은 반복 가능한 객체의 각 요소에 함수를 적용하는 이터레이터를 반환한다. Python 3에서는 값을 소비할 때 변환이 이루어지며, 리스트를 자동 생성하지 않는다.

```python
tokens = ['10', '20', '30']
result = map(int, tokens)
print(type(result))  # <class 'map'>
print(list(result))  # [10, 20, 30]
print(list(result))  # [] (이미 소비됨)
```

`map` 객체 자체는 인덱싱할 수 없다. 인덱스로 접근하려면 먼저 리스트로 변환한다. `map(int, ...)`에서 `int`는 적용할 함수 자체이고 `int()`를 먼저 실행하는 것이 아니다.

## 4. 언패킹과 복수 입력

```python
a, b = map(int, input().split())  # 입력: 10 20
print(a + b)  # 30
```

처리 순서: `input()` → `'10 20'` → `split()` → `['10', '20']` → `map(int, ...)` → 언패킹 → `a = 10`, `b = 20`.

일반적인 언패킹에서는 변수 개수와 요소 개수가 일치해야 한다. 맞지 않으면 ValueError가 발생한다.

| 입력 목적 | 코드 |
| --- | --- |
| 정수 하나 | `a = int(input())` |
| 실수 하나 | `a = float(input())` |
| 문자열 두 개 | `a, b = input().split()` |
| 정수 두 개 | `a, b = map(int, input().split())` |
| 문자열 리스트 | `arr = input().split()` |
| 정수 리스트 | `arr = list(map(int, input().split()))` |

## 5. 인프라 자동화 응용

다음은 가상의 서버 이름과 포트 번호를 입력받는 설명용 예제다. 실제 네트워크 연결이나 서버 상태를 점검하지 않는다.

```python
host, port_text = input().split()  # 입력: web01 443
port = int(port_text)
print(f'Server: {host}, Port: {port}')
```

예상 출력: `Server: web01, Port: 443`.

로그 필드 분리, 설정값 처리, 포트 번호 숫자 변환에 같은 원리를 활용할 수 있다. 실제 운영 도구에서는 입력 개수, 숫자 변환 실패 및 포트 범위 검증이 추가로 필요하다.

## 6. 자주 발생하는 오류

| 상황 | 원인 | 해결 |
| --- | --- | --- |
| `int('10 20')` | 한 문자열에 숫자가 두 개 | `split()` 후 개별 변환 |
| `map(int, ['abc'])`를 소비 | 정수 변환 불가능 | 입력 검증 및 예외 처리 |
| `map(int, ['1'])[0]` | map은 인덱싱 불가 | `list()`로 변환 |
| `a, b = '1 2 3'.split()` | 요소 개수 불일치 | 변수 수 또는 입력 형식 확인 |

## 7. 독립 복습 문제 (미평가)

1. `input().split()`의 반환값과 내부 요소의 자료형을 설명한다.
2. `map()`이 리스트와 다른 점 및 `list(map(...))`의 역할을 설명한다.
3. 공백으로 구분된 정수 세 개를 입력받아 합을 출력한다.
4. 서버 이름과 포트 번호를 입력받아 각각 문자열과 정수로 저장하고 출력한다.

## 참고 자료

- [Python 공식 문서 — input()](https://docs.python.org/3/library/functions.html#input)
- [Python 공식 문서 — str.split()](https://docs.python.org/3/library/stdtypes.html#str.split)
- [Python 공식 문서 — map()](https://docs.python.org/3/library/functions.html#map)

코드트리 문제 원문은 복제하지 않았다. Chapter 2 전체 세부 목차는 확인되지 않아 확인된 학습 내용과 보충 예제를 중심으로 기록했다.

[Python 색인](README.md) · [자동화 분야](../README.md)
