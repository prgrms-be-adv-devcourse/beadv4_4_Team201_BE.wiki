정산 아이템은 주문 상품 단위의 원천 거래를 바탕으로, 플랫폼 수수료와 PG 수수료를 계산하여 실제 판매자에게 지급해야 할 금액을 기록하는 최소 회계 단위입니다.

---

# 1. 필드 명세 (Field Specifications)
## 1.1 식별자 및 연관 정보

| 필드명 | 타입 | 설명 | 제약 사항 |
|:---|:---|:---|:---|
| `id` | `Long` | 정산 아이템 고유 식별자 | PK |
| `orderItemId` | `Long` | 주문 상품 식별자 | **비즈니스 유니크 키 (1:1)** |
| `orderId` | `Long` | 주문 식별자 | 추적용 연관 키 |
| `orderNumber` | `String` | 비즈니스 주문 번호 | CS 및 외부 대조용 스냅샷 |
| `sellerId` | `Long` | 판매자 식별자 | 정산 지급 대상 결정 키 |
| `settlementId` | `Long` | 정산 마스터 식별자 | IN_PROGRESS 진입 시 할당 (FK) |
| `originId` | `Long` | 원천 정산 아이템 ID | DEDUCTION_REFUND 유형 시 필수 참조 (Self-Ref) |
| `paymentKey` | `String` | PG 결제 식별자 | 결제 건 전체 식별 키 |
| `transactionKey` | `String` | PG 트랜잭션 식별자 | **멱등성 보장용 키 (Idempotency Key)** |

## 1.2 비즈니스 금액 및 속성

| 필드명 | 타입 | 설명 | 비고 |
|:---|:---|:---|:---|
| `type` | `SettlementItemType` | 정산 발생 원인 | [부록 1] 참고 |
| `status` | `SettlementItemStatus` | 진행 상태 | ACCUMULATED, READY, IN_PROGRESS, COMPLETED, CANCELLED |
| `settlementDate` | `LocalDateTime` | 정산 예정일 | 정산 프로세스 실행 가능 기준일 |
| `totalAmount` | `Money` | 총 판매 금액 | 상품가 × 수량 |
| `platformFee` | `Money` | 플랫폼 수수료 | 우리 서비스 중개 이용료 (₩) |
| `pgFee` | `Money` | PG 결제 수수료 | 결제 대행사 수수료 (₩) |
| `settlementAmount`| `Money` | **최종 정산 금액** | `totalAmount - platformFee - pgFee` |

---

# 2. 상태 정의 및 전이 시나리오 (State Transitions)
## 2.1 상태 정의
1. ACCUMULATED: 결제 완료 후 가산정 데이터 생성 완료.
2. READY: 배송 완료/구매 확정 등 비즈니스 정산 조건 충족.
3. IN_PROGRESS: 정산 마스터에 포함되어 지급 승인 절차가 진행 중인 상태.
4. COMPLETE: 판매자 계좌 입금 완료.
5. CANCELLED: 정산 전 단계에서 취소되어 무효화됨.

## 2.2 취소 및 환불 처리 시나리오

주문 취소 시점의 정산 아이템 상태에 따라 처리 방식이 물리적 취소 또는 회계적 상쇄로 분기됩니다.

| 상황 | 원천 아이템 상태 | 조치 사항 (Action) | 비고 |
|:---|:---|:---|:---|
| 정산 확정 전 취소 | ACCUMULATED, READY | 기존 아이템 상태를 **CANCELLED**로 변경 | 정산 대상에서 제외 | 
| 정산 중/후 환불 | IN_PROGRESS, COMPLETED | DEDUCTION_REFUND 타입의 신규 아이템 생성 | 차기 정산 시 마이너스 차감 |

---

# 3. 핵심 비즈니스 규칙 (Business Rules)
## 3.1 데이터 불변성 (Immutability)
- IN_PROGRESS 이상의 상태가 된 아이템은 금액 필드를 절대 수정할 수 없습니다.
- 오류 정정이나 환불이 필요한 경우 반드시 반대 성격의 `DEDUCTION_REFUND` 아이템을 생성합니다.

## 3.2 역산 및 추적 원칙 (Traceability)
- DEDUCTION_REFUND 생성 시, 과거 수수료율 정책과의 충돌을 방지하기 위해 당시 적용된 수수료를 그대로 역산`(* -1)` 합니다.
- originId를 통해 결제와 취소 간의 데이터 이력(Lineage)을 명확히 보존합니다.

## 3.3 이월 정산 (Carry-over)
- 특정 주기 내 합산 금액이 마이너스(-)인 경우, 해당 잔액은 READY 상태로 이월되거나 차기 정산 주기에 합산되어 차감됩니다.

---

# 4. 주요 도메인 로직 (Core Methods)

- calculate(): 유형별 수수료 정책에 따른 금액 산출 및 검증.
- ready(): 구매 확정 등 조건 충족 시 상태를 READY로 전환.
- linkMaster(masterId): 정산 마스터와 결합 시 IN_PROGRESS로 전환 및 settlementId 할당.
- cancel(): 정산 확정 전 단계에서 데이터 무효화.
- complete(): 지급 완료 시 COMPLETED로 전환.

---
# 5. 부록
## [부록 1] 정산 항목 유형 정의 (SettlementItemType)
| 항목 유형 (Type) | 수수료 반영 | 금액 부호 | 산정 로직 |
|:---|:---|:---|:---|
| ITEM_PAYMENT | YES | + | totalAmount × 고정 요율(%) 기반 신규 계산 |
| DEDUCTION_REFUND | YES | - | originId 데이터의 금액/수수료를 복사 후 -1 곱함 |

- **[계산 규칙]** 모든 수수료는 **반올림(Round)** 처리하여 1원 단위로 확정합니다.
- **[정합성 검증]** `totalAmount = platformFee + pgFee + settlementAmount` 공식을 상시 만족해야 합니다.

## [부록 2] 금액 산정 상세 로직 (고정 요율제 기준)
| 필드명 | 산정 공식 | 비고 |
| :--- | :--- | :--- |
| **platformFee** | `totalAmount` × `fixedPlatformFeeRate` | 서비스 이용료 (판매자별/전체 고정 요율) |
| **pgFee** | `totalAmount` × `pgFeeRate` | 결제 수단별(카드, 계좌이체 등) 계약 요율 |
| **settlementAmount** | `totalAmount` - (`platformFee` + `pgFee`) | 판매자 최종 지급액 |
