# 11강 · 모듈과 실행 환경

## 이번 강의의 목표

10강에서 만든 CSV 요약 프로그램을 여러 파일로 나누어 관리한다.

- `import`로 다른 파일의 기능 가져오기
- 표준 라이브러리와 외부 패키지의 차이 이해하기
- 가상환경 만들기
- 실행 명령 기록하기
- 다른 사람이 실행할 수 있도록 README 작성하기

이번 강의도 정답 코드를 그대로 복사하기보다 설명을 읽고 직접 작성한다.

## 1. 모듈이란?

파이썬 파일 하나를 모듈이라고 생각할 수 있다.

```python
# score_summary.py
def add(a, b):
    return a + b
```

```python
# main.py
from score_summary import add

result = add(3, 4)
print(result)
```

`score_summary.py`는 기능을 제공하고, `main.py`는 그 기능을 사용한다.
파일을 나누면 각 부분의 책임을 확인하기 쉽고 기능을 재사용할 수 있다.

## 2. `import`와 `from ... import ...`

```python
import csv

reader = csv.DictReader(file)
```

`import csv`는 `csv` 모듈 전체를 가져온다.

```python
from csv import DictReader

reader = DictReader(file)
```

`from ... import ...`는 필요한 기능만 가져온다. 직접 만든 모듈도 같은 방식으로 가져올 수 있다.

```python
from score_summary import summarize_scores
```

가져오는 파일은 보통 실행하는 파일과 같은 폴더에 둔다.

## 3. 표준 라이브러리와 외부 패키지

파이썬에 기본으로 포함된 기능을 표준 라이브러리라고 한다.

- `csv`: CSV 파일 처리
- `math`: 수학 계산
- `datetime`: 날짜와 시간
- `pathlib`: 파일 경로 처리

표준 라이브러리는 보통 별도 설치 없이 사용할 수 있다. 외부 패키지는 필요할 때 설치하며, 어떤 패키지가 필요한지 기록해야 실행 환경을 재현할 수 있다.

## 4. 가상환경

프로젝트마다 필요한 패키지 버전이 다를 수 있다. 가상환경은 프로젝트별로 독립된 파이썬 환경을 만드는 방법이다.

PowerShell에서 프로젝트 폴더로 이동한 뒤 실행한다.

```powershell
python -m venv .venv
```

가상환경 활성화:

```powershell
.\.venv\Scripts\Activate.ps1
```

활성화되면 터미널 앞에 보통 `(.venv)`가 표시된다. 종료하려면 다음 명령을 사용한다.

```powershell
deactivate
```

이번 강의의 CSV 프로그램은 표준 라이브러리만 사용하므로 패키지 설치는 필요하지 않다. 그래도 가상환경의 목적과 명령을 연습한다.

## 5. 실행 명령과 현재 폴더

프로젝트를 다음처럼 구성한다고 하자.

```text
project/
├─ score_summary.py
├─ main.py
├─ scores.csv
└─ README.md
```

`main.py`를 실행하는 명령은 다음과 같다.

```powershell
python main.py
```

상대 경로인 `scores.csv`는 현재 터미널 위치를 기준으로 찾기 때문에 실행 위치가 중요하다.

```powershell
Get-Location
```

## 6. CSV 요약 프로그램을 모듈로 나누기

### `score_summary.py`

- CSV 행 목록을 받아 점수의 개수, 합계, 최댓값을 계산하는 함수 작성
- 계산만 담당하고 `print()`는 하지 않기
- 빈 목록이면 `(0, 0, None)`을 반환하도록 처리

### `main.py`

- `csv.DictReader`로 `scores.csv` 읽기
- 읽은 행을 리스트로 저장하기
- `score_summary` 모듈의 함수를 import하기
- 함수 결과를 출력하기
- 원본 CSV는 수정하지 않기

`DictReader`는 한 번 읽으면 끝나는 반복자이므로, 출력과 계산에 모두 사용하려면 먼저 `rows = list(reader)`로 저장해야 한다.

## 7. README 작성

README에는 다른 사람이 프로그램을 실행하는 데 필요한 내용을 기록한다.

1. 프로그램의 목적
2. 필요한 파이썬 버전
3. 가상환경 생성 및 활성화 명령
4. 실행 명령
5. CSV 파일의 열 이름과 형식
6. 프로그램이 출력하는 결과

README는 코드를 대신 설명하는 문서가 아니라, 처음 보는 사람이 실행할 수 있게 안내하는 문서다.

## 8. 직접 작성하는 실습 문제

### 문제 1 · 간단한 모듈 만들기

`calculator.py` 파일을 만들고 두 수의 합계와 평균을 계산하는 함수를 작성한다. `main.py`에서 두 함수를 import하여 실행 결과를 출력한다.

### 문제 2 · CSV 요약 함수 분리

10강에서 작성한 `summarize_scores()` 함수를 `score_summary.py`로 옮긴다. 함수 안에서는 출력하지 않고 결과만 반환한다.

### 문제 3 · 실행 파일 만들기

`main.py`에서 `scores.csv`를 읽는다. CSV 행을 리스트로 보관한 뒤 모듈의 요약 함수를 호출한다. 행 수, 합계, 최댓값을 각각 출력한다.

### 문제 4 · 빈 파일 처리

데이터 행이 없는 CSV 파일을 준비한다. 프로그램이 `ZeroDivisionError`를 발생시키지 않고 행 수 0, 합계 0, 최댓값 `None`을 출력하도록 만든다.

### 문제 5 · README 작성

누군가가 저장소를 처음 내려받았다고 가정한다. 가상환경 생성, 활성화, 프로그램 실행 순서를 README에 글로 작성한다.

### 문제 6 · 실행 재현 확인

터미널에서 README에 적은 명령을 순서대로 직접 실행한다. 명령을 빠뜨리거나 잘못 적은 부분이 있으면 README를 수정한다.

## 9. 오늘 배운 내용 확인

다음 질문에 자신의 말로 답한다.

1. 모듈을 여러 파일로 나누면 어떤 점이 좋아지는가?
2. `import csv`와 `from csv import DictReader`의 차이는 무엇인가?
3. 표준 라이브러리와 외부 패키지는 어떻게 다른가?
4. 가상환경을 사용하는 이유는 무엇인가?
5. `python main.py`를 실행할 때 현재 폴더가 중요한 이유는 무엇인가?
6. `DictReader`를 리스트로 저장하지 않고 두 번 사용하면 어떤 문제가 생기는가?
7. README에 실행 명령을 기록해야 하는 이유는 무엇인가?

## 통과 기준

- 모듈 파일과 실행 파일을 직접 분리한다.
- `import`로 함수를 가져와 실행한다.
- 빈 CSV와 정상 CSV를 모두 처리한다.
- 가상환경 생성과 실행 명령을 설명한다.
- 다른 사람이 따라 할 수 있는 README를 작성한다.

통과 기준을 충족하면 다음 강의는 Git 작업 기록과 브랜치 관리로 이어간다.
