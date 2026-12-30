# 컴퓨터구조 과제 3: `ori` 명령어 추가

단일 사이클 MIPS CPU의 제어 유닛에 `ori`(OR Immediate) 명령어를 추가했다.

## 바꾼 내용

`ori`의 opcode는 `001101`이다. 메인 디코더가 이 값을 보고 아래 제어 신호를 만든다.

```verilog
6'b001101: controls = 8'b1_0_1_0_0_0_11;
```

8비트의 순서는 `reg_write`, `reg_dst`, `alu_src`, `branch`, `mem_write`, `mem_to_reg`, `alu_op`(2비트)이다.

| `alu_op` | 의미 |
|---|---|
| `00` | 덧셈 |
| `01` | 뺄셈 |
| `10` | R-type, `funct` 값을 보고 정함 |
| `11` | OR (`ori`) |

## 신호 흐름

`3423000F` (`ori $3, $1, 15`)
→ opcode `001101`
→ `alu_op = 11`
→ `alu_ctrl = 001`
→ `10 | 15 = 15`

## 실행

Icarus Verilog와 GNU Make가 필요하다.

```sh
cd class_05_assignment
make
```

시뮬레이션 출력은 [`result`](result)에 있다. PC `0x0000000c`에서 `ori`의 결과인 15를 볼 수 있다.
