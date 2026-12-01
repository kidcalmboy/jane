# Python 01 | 출력과 문자열 포매팅

> Python 기초 문법을 인프라 자동화의 출력 및 보고서 작성과 연결하는 기술 노트.

| 항목 | 내용 |
| --- | --- |
| 학습일 | 2026-11-30 |
| 학습 범위 | 코드트리 Novice Low Chapter 1(출력), 대화에서 학습한 출력 문법 |
| 확인 범위 | 기본 출력, 변수, sep, end, % 포매팅, 줄바꿈 |
| 검증 상태 | 기본 문법 및 % 포매팅 답안 확인. end 복합 사용 오개념 교정, 보충 시험 및 f-string 독립 사용은 재검증 전 |
| 예제 | 아래 코드는 개념 설명용이며 실제 서버 측정값이나 실행 로그가 아님 |

## 1. print()의 역할

print()는 객체를 문자열로 변환하여 기본적으로 표준 출력(stdout)에 기록하는 내장 함수다. 여러 객체를 출력할 수 있으며, 기본적으로 객체 사이에는 공백을, 마지막에는 줄바꿈을 삽입한다.

@@@python
a = 10
b = 20
print(a)
print(a, b)
print("Hello", "Python")
@@@

예상 출력:

@@@text
10
10 20
Hello Python
@@@

주요 인자는 다음과 같다.

@@@python
print(*objects, sep=" ", end="\n", file=None, flush=False)
@@@

| 인자 | 역할 | 기본값 |
| --- | --- | --- |
| objects | 출력할 객체들 | 0개 이상 |
| sep | 객체 사이에 삽입할 문자열 | 공백 1개 |
| end | 모든 객체 출력 후 삽입할 문자열 | 줄바꿈 |
| file | 출력할 텍스트 스트림 | None (표준 출력) |
| flush | 출력 버퍼를 즉시 비울지 지정 | False |

file과 flush는 참고용 확장 개념이며 오늘 독립 검증 범위에는 포함하지 않는다.

## 2. 문자열, 숫자, 변수 출력

@@@python
server = "Ubuntu"
port = 22
print("Server:", server)
print("SSH port:", port)
print(10 + 20)
print("10 + 20")
@@@

예상 출력:

@@@text
Server: Ubuntu
SSH port: 22
30
10 + 20
@@@

따옴표 안의 내용은 문자열 리터럴이다. 따옴표 없이 변수명을 쓰면 해당 변수의 값이 출력되며, 산술식은 계산 결과가 출력된다. print()는 int나 float를 직접 출력할 수 있다.

주의: 문자열 연결 연산자 +는 문자열끼리 사용할 수 있지만, 문자열과 정수를 바로 연결하면 TypeError가 발생한다. 여러 값을 쉼표로 전달하거나 f-string을 사용한다.

## 3. sep: 값 사이의 구분자

@@@python
a, b = 10, 20
print(a, b)
print(a, b, sep="")
print(a, b, sep="-")
print(a, b, sep=",")
print(a, b, sep="\n")
@@@

예상 출력:

@@@text
10 20
1020
10-20
10,20
10
20
@@@

sep은 같은 print() 호출 내에서 객체 사이에만 삽입된다. 객체가 하나뿐이면 sep은 삽입되지 않는다.

## 4. end: 출력 마지막의 문자

@@@python
print("Hello", end=" ")
print("World")
print("Hello", end="")
print("World")
@@@

예상 출력:

@@@text
Hello World
HelloWorld
@@@

end를 지정하면 기본 줄바꿈이 대체된다. end="!"는 느낌표만 붙이며 줄바꿈을 추가하지 않는다.

### sep과 end를 함께 사용

@@@python
print(1, 2, sep=":", end="!")
print(3, 4, sep="-")
@@@

예상 출력:

@@@text
1:2!3-4
@@@

출력 흐름:

@@@text
첫 번째 호출: 1 + : + 2 + !
두 번째 호출: 3 + - + 4 + \n
전체 스트림: 1:2!3-4\n
@@@

느낌표 뒤에서 줄바꿈하려면 직접 포함해야 한다.

@@@python
print(1, 2, sep=":", end="!\n")
print(3, 4, sep="-")
@@@

예상 출력:

@@@text
1:2!
3-4
@@@

| 비교 | sep | end |
| --- | --- | --- |
| 위치 | 객체 사이 | 모든 객체 뒤 |
| 기본값 | 공백 | 줄바꿈 |
| 대표 활용 | 구분된 필드, 여러 줄 출력 | 여러 호출을 한 줄에 연결 |

## 5. 이스케이프 문자

문자열 안에서 역슬래시와 특정 문자의 조합은 특별한 의미를 갖는다.

| 표현 | 의미 |
| --- | --- |
| `\n` | 줄바꿈 |
| `\t` | 수평 탭 |
| `\\` | 역슬래시 자체 |
| `\"` | 큰따옴표 |
| `\'` | 작은따옴표 |

```python
print("Ubuntu\nLinux\nServer")
print("Name\tPort")
print("C:\\logs")
print("He said \"Hello\"")
```

예상 출력 (탭 표시 폭은 환경에 따라 달라진다):

```text
Ubuntu
Linux
Server
Name    Port
C:\logs
He said "Hello"
```

여러 변수를 한 줄씩 출력하는 방법:

```python
a = "Ubuntu"
b = "Linux"
c = "Server"
print(a, b, c, sep="\n")
```

## 6. 문자열 포매팅과 소수점 표현

변수의 값을 문자열에 삽입하거나 출력 자릿수를 지정할 때 문자열 포매팅을 사용한다.

```python
a = 3.141592
print("%.2f" % a)
print("{:.2f}".format(a))
print(f"{a:.2f}")
```

세 코드 모두 예상 출력은 3.14다.

| 방식 | 구문 | 특징 |
| --- | --- | --- |
| % 포매팅 | %.2f % a | 기존 코드에서 볼 수 있는 방식 |
| format() | "{:.2f}".format(a) | 문자열의 format 메서드 |
| f-string | f"{a:.2f}" | 표현식과 서식을 문자열에 직접 지정 (Python 3.6+) |

%.2f의 %는 변환 지정 시작, .2는 소수 자릿수, f는 고정소수점 형식을 뜻한다. f-string에서 : 뒤는 서식 지정 부분이다.

서식은 표시 결과를 반올림하지만 변수 자체를 변경하지 않는다. 부동소수점의 표현 오차 때문에 일부 경계값에서는 십진수의 직관과 다른 반올림 결과가 나올 수 있다.

```python
a = 15.6789
print(f"{a:.2f}")
print(a)
```

예상 출력:

```text
15.68
15.6789
```

### 추가 참고: 정렬과 폭

```python
print(f"{'CPU':<10}{35.7823:>8.2f}%")
```

<10은 최소 폭 10에서 왼쪽 정렬, >8.2f는 최소 폭 8에서 오른쪽 정렬 및 소수점 두 자리 표시다. 정렬은 추가 예제이며 독립 학습 확인 범위 밖이다.

## 7. 인프라 자동화 응용 — 서버 상태 출력

다음 예제는 실제 서버를 조회하지 않고, 가상의 값을 통해 사람이 읽기 쉬운 점검 결과를 출력하는 방법을 보여 준다.

```python
server = "Ubuntu"
cpu = 35.7823
memory = 67.1234
port = 22

print("SERVER STATUS")
print("Server:", server)
print(f"CPU Usage: {cpu:.2f}%")
print(f"Memory Usage: {memory:.2f}%")
print(f"SSH Port: {port}")
```

예상 출력:

```text
SERVER STATUS
Server: Ubuntu
CPU Usage: 35.78%
Memory Usage: 67.12%
SSH Port: 22
```

실무에서는 실제 CPU·메모리 사용량 수집, 예외 처리, 상태 판정, 타임스탬프 및 로그 관리를 별도로 구현해야 한다. print() 자체가 서버 상태를 수집하거나 서비스 정상 여부를 검증하는 것은 아니다.

구분자 출력은 사람이 읽는 결과에는 유용하지만 CSV 파일은 값에 쉼표·줄바꿈이 포함될 수 있으므로 csv 모듈을 사용하고, 장기적인 운영 로그는 logging 모듈을 고려한다.

## 8. 이해도 확인 및 오개념 교정

작성한 답안에서 기본 출력, sep, 공백 end, % 포매팅, 한 번의 print()로 여러 줄 출력은 올바르게 해결했다.

보완한 부분: end="!"를 사용하고도 다음 호출이 새 줄에서 시작한다고 생각했으나, end는 기본 줄바꿈을 대체한다. 줄바꿈까지 의도하면 end="!\n"을 지정한다.

추가 복습: 복합 end/sep과 f-string은 아직 독립 재검증하지 않았다.

### 복습 문제

1. print("A", end="")와 print("B", end="!") 뒤에 print("C")를 실행하면 어떤 결과가 나오는가?
2. 두 값 사이에는 줄바꿈을 넣고, 출력 마지막에는 느낌표와 줄바꿈을 함께 넣으려면?
3. 소수점 두 자리로 표시해도 변수 원래 값이 유지되는 이유는?
4. 임의의 서버 이름, CPU·메모리 수치를 f-string으로 포매팅해 출력하라.

## 9. 참고 자료

- [Python 공식 문서 — print()](https://docs.python.org/3/library/functions.html#print)
- [Python 공식 문서 — 입력과 출력](https://docs.python.org/3/tutorial/inputoutput.html)
- [Python 공식 문서 — 문자열 리터럴](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals)

코드트리의 원문 문제나 해설을 복제하지 않았으며, 대화에서 직접 확인한 학습 범위와 일반 Python 문법 보충 예제를 정리했다.

[Python 색인](README.md) · [자동화 분야](../README.md)
