# 01. GPIO: HAL vs 레지스터로 LED 제어

## 1. 목표
User LED(D4)를 0.5초 간격으로 반전한다.

같은 동작을 각각 HAL과 레지스터 레벨로 프로그래밍해서,
HAL 함수가 결국 어떤 레지스터를 어떻게 제어하는지 확인한다.

## 2. 관련 회로

**연결**
- PC6 (MCU 29번 핀) → R28 (510Ω) → D4 (Red LED) → GND

**동작** (Push-pull, Active-high)
- ODR bit 6 = 1 → P-MOS ON → PC6 = 3.3V → **LED ON**
- ODR bit 6 = 0 → N-MOS ON → PC6 = 0V → **LED OFF**

**검증**
- LED 전류 = (3.3V − Vf 약 1.8V) ÷ 510Ω ≈ 3 mA
  - 핀 절대 최대 정격 (20 mA)보다 충분히 낮다.

**출처**
- 연결: [Schematic Diagram Sheet 4](https://www.st.com/resource/en/schematic_pack/mb1419-g431cbu6-c01_schematic.pdf#page=4)
- Push-pull: [Reference Manual Figure 25](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=346)
- Vf 약 1.8V: D4 품번이 회로도에 없어서, 일반적인 빨간색 LED의 순방향 전압으로 가정
- 핀 절대 최대 정격: [MCU Datasheet Table 15](https://www.st.com/resource/en/datasheet/stm32g431cb.pdf#page=70)

## 3. CubeMX 설정
| 항목 | 설정 |
|---|---|
| MCU | STM32G431CBU6 |
| SYS | Debug: `Serial Wire` |
| PC6 | `GPIO_Output`, User Label: `LED` |
| PC6 출력 모드 | Push-pull, No pull-up/down (기본값) |

User Label을 `LED`로 붙이면 `main.h`에 아래 매크로가 자동 생성된다.
```c
#define LED_Pin        GPIO_PIN_6
#define LED_GPIO_Port  GPIOC
```

## 4. 코드
`MX_GPIO_Init()` 이후 `while(1)` 안에서 실행된다.
GPIOC 클럭 활성화와 PC6 출력 설정이 먼저 끝나야 레지스터 쓰기가 동작한다.

**HAL**
```c
HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);  // Toggle PC6 via HAL
HAL_Delay(500);                               // Wait 500 ms
```

**레지스터**
```c
GPIOC->ODR ^= (1U << 6);  // Toggle bit 6 of GPIOC output data register
HAL_Delay(500);           // Wait 500 ms
```

전체 코드: [firmware/01-gpio](../../firmware/01-gpio/)

### HAL 함수 내부
`HAL_GPIO_TogglePin()`은 내부에서 두 레지스터를 사용한다.
```c
uint32_t odr = GPIOx->ODR;                                     // Read current output state
GPIOx->BSRR = ((odr & GPIO_Pin) << 16U) | (~odr & GPIO_Pin);  // Reset if high, set if low
```

| 레지스터 | 오프셋 | 역할 | 출처 |
|---|---|---|---|
| ODR | 0x14 | 각 핀의 현재 출력값 (1 = High) | [RM0440 9.4.6](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=357) |
| BSRR | 0x18 | 하위 16비트 = Set, 상위 16비트 = Reset | [RM0440 9.4.7](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=357) |

**두 방식의 차이**
레지스터 버전의 `ODR ^=`는 포트 전체를 읽기 → 반전 → 쓰기 하는 세 단계라,
그 사이에 인터럽트가 같은 포트의 다른 핀을 바꾸면 그 변경이 덮어써질 수 있다.
HAL은 마지막 쓰기를 BSRR로 해서, 대상 핀의 비트만 바뀌고 다른 핀은 건드리지 않는다.
→ 모터 제어처럼 인터럽트가 많은 펌웨어에서는 BSRR 방식이 안전하다.

## 5. 측정
<!-- 로직 분석기로 PC6 파형 캡처 후 추가 -->

![PC6 파형](images/pc6-waveform.png)

| 항목 | 계산값 | 측정값 |
|---|---|---|
| High 시간 | 500 ms |  |
| 주기 | 1 s (토글 500 ms × 2) |  |

## 6. 배운 점
- HAL 함수 한 줄은 결국 ODR·BSRR 레지스터 접근으로 바뀐다.
- 레지스터는 클럭과 핀 설정이 끝난 뒤에만 동작한다. 초기화 순서가 중요하다.
- 🐞 Debug에서는 계속 깜빡이지만, ▶ Run 후에는 몇 번 깜빡이다 멈추고
  USB 재연결 시에는 아예 동작하지 않는 문제를 겪었다.
  이 보드에서 PB8은 BOOT0 겸용 핀이면서 홀/엔코더 입력(Z+/H3)에 연결되어 있어,
  전원 투입 시 BOOT0이 High로 읽혀 부트로더로 진입한 것으로 추정한다. (검증 보류)
  → [troubleshooting/boot0-pb8-conflict](../../troubleshooting/boot0-pb8-conflict.md)
