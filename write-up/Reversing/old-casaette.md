- solved by @YeonHo0718

## 1. Binary Analysis

`file main.bin`의 결과는 `data`로, 일반적인 ELF나 PE 파일이 아니었습니다.
파일의 첫 4바이트를 CHIP-8 명령어로 해석하면 다음과 같습니다.

```text
00E0  CLS
1280  JP 0x280
```

CHIP-8 ROM은 일반적으로 `0x200`에 로드되므로, 이를 기준으로 분석하면 `0x280`을 거쳐 `0x900`의 메인 루틴으로 진입합니다.

## 2. Reverse Engineering

주요 루틴은 다음과 같습니다.

| Address | Description |
| --- | --- |
| `0x282` | 상태 전이 반복 |
| `0x2AC` | 대규모 지연 루프 |
| `0x2C0` | PRNG 상태(`VA`, `VB`) 갱신 |
| `0x322` | 복호화 테이블 선택 |
| `0x900` | 메인 루틴 |
| `0xDD2` | `V9`의 문자를 화면에 출력 |

메인 루틴에서는 `VA`, `VB`의 상태를 일정 횟수만큼 갱신하고, `VA & 7`로 8개의 테이블 중 하나를 선택한다. 이후 테이블에서 읽은 값을 XOR하여 문자를 복호화합니다.

```python
char = table_value ^ VA ^ VB
```

## 3. Cycle Detection

PRNG의 초기 상태는 `(VA, VB) = (0xA7, 0xC3)`이다. 후반부에는 `0x2AC`의 지연 루프로 인해 문자 하나를 출력하기 전에 `255 * (2**32 - 1)`회(약 1.1조 회)의 상태 전이가 필요합니다.

하지만 `VA`, `VB`는 각각 8비트이므로 가능한 상태는 `2**16 = 65536`개뿐이다. 상태 갱신 함수는 결정적이므로 동일한 상태가 다시 등장하면 이후의 상태도 반복됩니다.

`0x2C0`의 상태 갱신을 `step_prng()`로 모델링하면, 딕셔너리에 각 상태의 최초 등장 위치를 저장하여 순환 주기를 구할 수 있습니다.

```python
# step_prng(): 0x2C0의 상태 갱신 루틴을 재현한 함수
state = (0xA7, 0xC3)
seen = {}
states = []

while state not in seen:
    seen[state] = len(states)
    states.append(state)
    state = step_prng(*state)

cycle_start = seen[state]
cycle_length = len(states) - cycle_start
```

초기 상태를 0번째로 계산하면 363번째 상태에서 329번째 상태가 반복되므로 순환 주기는 `363 - 329 = 34`입니다.

```python
def state_at(n):
    if n >= cycle_start:
        n = cycle_start + (n - cycle_start) % cycle_length
    return states[n]
```

이렇게 하면 초기 상태부터 누적 `n`번 전이한 결과를 추가 반복 없이 구할 수 있다. 이미 순환 구간에 진입한 상태라면 `1_095_216_660_225 % 34 = 17`이므로 약 1조 번의 전이를 17번으로 줄일 수 있습니다.

## 4. Flag Extraction

각 문자의 출력 직전까지 누적된 상태 전이 횟수를 `state_at()`에 전달하여 `VA`, `VB`를 구하고, 앞서 확인한 XOR 연산을 적용하면 됩니다.

에뮬레이터에서는 지연 루프를 위 방식으로 최적화한 뒤 `0xDD2`의 출력 루틴에 진입할 때 `V9`의 값과 출력 좌표를 기록하는 방식으로 문자를 추출할 수 있다. 화면상의 순서대로 문자를 이어 붙이면 플래그가 복원됩니다. 

## Flag

```text
THEM?!CTF{0LD_T4P3_N3V3R_D1E5K7}
```
