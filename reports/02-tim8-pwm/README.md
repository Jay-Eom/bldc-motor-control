# 02. TIM8 PWM: 타이머로 LED 제어

## 1. 목표
TIM8의 PWM으로 User LED (D4)를 제어한다.

`while` 루프를 비워 둔 상태에서 LED가 동작하는지 확인해서,
CPU 대신 타이머가 직접 핀을 제어한다는 것을 확인한다.

- 실험 A: 1 Hz, 듀티 50% → 눈에 보이는 깜빡임
- 실험 B: 1 kHz, 듀티 10/50/90% → 밝기 변화

## 2. 관련 회로

**연결**
- PC6 (MCU 29번 핀) → R28 (510Ω) → D4 (Red LED) → GND
- 01-gpio 실험과 같은 회로. PC6의 주인만 GPIO(ODR)에서 TIM8_CH1로 바뀐다.

**동작** (PWM mode 1, Polarity High)
- CNT < CCR1 → CH1 = High → PC6 = 3.3V → **LED ON**
- CNT ≥ CCR1 → CH1 = Low → PC6 = 0V → **LED OFF**

**검증**
- LED가 Active-high라서 Polarity = High (켜짐 = 3.3V)
- LED 전류는 01번과 같다 (약 3 mA, 핀 절대 최대 정격 20 mA 이하)

**출처**
- 연결: [Schematic Diagram Sheet 4](https://www.st.com/resource/en/schematic_pack/mb1419-g431cbu6-c01_schematic.pdf#page=4)
- PC6 = TIM8_CH1 (AF4): [MCU Datasheet Table 13](https://www.st.com/resource/en/datasheet/stm32g431cb.pdf#page=64)
- PWM mode 동작: [Reference Manual 29.3.13](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=1178)

## 3. CubeMX 설정
| 항목 | 설정 |
|---|---|
| MCU | STM32G431CBU6 |
| SYS | Debug: `Serial Wire` |
| PC6 | `TIM8_CH1` |
| TIM8 | Clock Source: `Internal Clock` (16 MHz) |
| TIM8 | Channel1: `PWM Generation CH1` |
| TIM8 | Prescaler: 15999 (실험 A), 15 (실험 B) |
| TIM8 | Counter Period: 999 |
| TIM8 | Pulse: 500 (실험 A), 100 / 500 / 900 (실험 B) |
| TIM8 | Mode: `PWM mode 1` / Polarity: `High` |
| TIM8Clock | HSI 16 MHz, APB2 Timer clock 16 MHz |

**계산식**
```
PWM 주파수 = 타이머 클럭 ÷ ((Prescaler + 1) × (Counter Period + 1))
듀티       = Pulse ÷ (Counter Period + 1)
```

## 4. 코드

**직접 작성** (`USER CODE BEGIN 2`)
```c
HAL_TIM_PWM_Start(&htim8, TIM_CHANNEL_1);  // Start TIM8 CH1 PWM output
```
`while (1)` 안은 비워 둔다.

**CubeMX 생성 코드 구조** (`MX_TIM8_Init()`)

| 단계 | 내용 | 설정값 |
|---|---|---|
| ① 타이머 본체 | `htim8.Init` → `HAL_TIM_PWM_Init()` | Prescaler, Period |
| ② 채널1 | `sConfigOC` → `HAL_TIM_PWM_ConfigChannel()` | Pulse, Polarity |
| ③ 핀 연결 | `HAL_TIM_MspPostInit()` | PC6 = `GPIO_MODE_AF_PP`, `GPIO_AF4_TIM8` |

`MX_TIM8_Init()`은 설정만 하고, 출발은 `HAL_TIM_PWM_Start()`가 한다.

전체 코드: [firmware/02-tim8-pwm](../../firmware/02-tim8-pwm/)

### HAL 구현
`HAL_TIM_PWM_Start()`는 내부에서 세 개의 비트를 켠다. (상태 확인 부분 생략)
```c
TIM_CCxChannelCmd(htim->Instance, Channel, TIM_CCx_ENABLE);  // CC1E = 1
if (IS_TIM_BREAK_INSTANCE(htim->Instance))
{
  __HAL_TIM_MOE_ENABLE(htim);                                // MOE = 1
}
__HAL_TIM_ENABLE(htim);                                      // CEN = 1
```

| 레지스터 | 비트 | 역할 | 출처 |
|---|---|---|---|
| CCER | CC1E | 채널1 출력 허용 | [Reference Manual 29.6.11](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=1258) |
| BDTR | MOE | 전체 출력 허용 (고급 타이머 전용) | [Reference Manual 29.6.20](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=1267) |
| CR1 | CEN | 카운터 시작 | [Reference Manual 29.6.1](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=1235) |

**01번과의 차이**
| | 01번 (GPIO) | 02번 (TIM8) |
|---|---|---|
| PC6 제어 | CPU가 ODR을 반복해서 씀 | TIM8이 하드웨어로 직접 출력 |
| `while` 루프 | 토글 + `HAL_Delay` | 비어 있음 |
| CPU | 대기하느라 묶여 있음 | 출발 명령 후 자유 |

→ 모터 제어에서는 PWM을 타이머 하드웨어에 맡기고, CPU는 제어 계산에 집중한다.

## 5. 측정
<!-- 로직 분석기로 PC6 파형 캡처 후 추가 -->

![PC6 PWM 파형](images/pc6-pwm-waveform.png)

**실험 A** (Prescaler 15999, Period 999)
| Pulse | 계산 주기 | 계산 듀티 | 측정값 | 관찰 |
|---|---|---|---|---|
| 500 | 1 s | 50% |  | 0.5 s 켜짐 / 0.5 s 꺼짐 |
| 100 | 1 s | 10% |  | 켜진 시간이 짧아짐 확인 |

**실험 B** (Prescaler 15, Period 999)
| Pulse | 계산 주파수 | 계산 듀티 | 측정값 | 관찰 |
|---|---|---|---|---|
| 100 | 1 kHz | 10% |  |  |
| 500 | 1 kHz | 50% |  |  |
| 900 | 1 kHz | 90% |  |  |

## 6. 배운 점
- 타이머는 클럭을 세는 장치이고, Prescaler(세는 속도), Period(주기), Pulse(듀티) 세 값으로 PWM이 정해진다.
- 핀의 주인은 바꿀 수 있다. `GPIO_Output`은 CPU, 대체 기능(AF)은 타이머 같은 주변장치가 핀을 제어한다.
- CubeMX 생성 코드는 설정만 하고, 출발 명령(`HAL_TIM_PWM_Start`)은 직접 작성해야 한다.
- 깜빡임이 충분히 빠르면 눈에는 평균 밝기로 보인다. 모터의 평균 전압 제어와 같은 원리다.
- STM32CubeIDE 2.0부터 CubeMX가 분리되어, CubeMX에서 코드 생성 후 CubeIDE로 Import 하는 방식으로 바뀌었다.
