`SettlementItem`은 정산 처리의 최소 단위가 되는 도메인 모델로, 주문 상품 정보를 기반으로 결제 및 정산 금액, 처리 상태를 관리합니다.

# 1. 필드 명세 (Field Specifications)
## 1. 기본 필드 (Common Fields)

| 필드명 | 타입 | 설명 | 비고 |
| :--- | :--- | :--- | :--- |
| `id` | `Long` | 정산 항목 식별자 | BaseDomainModel 상속 |
| `type` | `SettlementItemType` | 정산 항목 유형 | **2.1 상태 명세** 참고 |
| `status` | `SettlementItemStatus` | 정산 항목 상태 | **[부록 2]** 참고 |
| `originId` | `Long` | 원천 데이터 ID | 취소/변경 시 참조되는 원본 ID |
| `occurredAt` | `LocalDateTime` | 항목 생성 일시 | 시스템 생성 시점 |
| `expectedDate` | `LocalDate` | 정산 예정일 | 정산 주기 정책에 따른 날짜 |

---

## 2. 상세 정보 그룹 (Value Objects)

### 2.1 주문 정보 (OrderItemInfo)
| 필드명 | 타입 | 설명 | 제약 조건 |
| :--- | :--- | :--- | :--- |
| `sellerId` | `Long` | 판매자 고유 식별자 | 필수 (Not Null) |
| `orderId` | `Long` | 주문 ID | - |
| `orderNumber` | `String` | 주문 번호 | - |
| `orderItemId` | `Long` | 주문 상품 ID | - |
| `quantity` | `Long` | 주문 수량 | 1개 이상 |
| `totalAmount` | `Money` | 총 주문 금액 (판매가 * 수량) | 0원 초과 |
| `orderedAt` | `LocalDateTime` | 고객 주문 일시 | - |

### 2.2 결제 정보 (PaymentInfo)
*`PENDING` 상태에서는 조회 불가*

| 필드명 | 타입 | 설명 | 비고 |
| :--- | :--- | :--- | :--- |
| `paymentKey` | `String` | 외부 결제 고유 키 | PG사 승인 번호 등 |
| `transactionKey` | `String` | 거래 식별 키 | - |
| `paymentMethodType`| `PaymentMethodType`| 결제 수단 | CARD, TRANSFER 등 |
| `paidAt` | `LocalDateTime` | 실제 결제 완료 일시 | - |

### 2.3 금액 정보 (AmountInfo)
*`PENDING` 상태 또는 결제 전 `CANCELLED` 시 조회 불가*

| 필드명 | 타입 | 설명 | 비고 |
| :--- | :--- | :--- | :--- |
| `platformFee` | `Money` | 서비스 이용 수수료 | - |
| `pgFee` | `Money` | 전자결제대행 수수료 | - |
| `settlementAmount` | `Money` | 실 정산 금액 | 입금 예정액 (판매가 - 수수료) |

---

## 3. 정산 및 취소 프로세스 필드

| 필드명 | 타입 | 설명 | 제약 조건 |
| :--- | :--- | :--- | :--- |
| `settlementId` | `Long` | 정산 배치 그룹 ID | `COMPLETED` 상태 필수 |
| `settledAt` | `LocalDateTime` | 정산 처리 완료 시각 | `COMPLETED` 상태 필수 |
| `cancelledAt` | `LocalDateTime` | 결제 취소 시각 | `CANCELLED` 상태 필수 |

---

# 2. 정산 아이템 상태 정의
## 2.1 상태 명세 (State Specifications)
| 상태명 | 의미 | 정의 및 설명 | 비즈니스 규칙 및 제약 |
| :--- | :--- | :--- | :--- |
| **PENDING** | 주문 생성 | 주문이 접수되었으나 아직 결제가 완료되지 않은 초기 상태 | 결제 정보(`PaymentInfo`) 및 금액 정보(`AmountInfo`)가 존재하지 않음 |
| **ACCUMULATED** | 결제 완료 | 결제가 성공적으로 처리되어 정산 대상 데이터로 적재된 상태 | 결제 정보와 수수료 계산이 완료되어 금액 정보가 생성됨 |
| **READY** | 정산 대기 | 정산 확정 처리(구매 확정 등)가 완료되어 정산 실행을 기다리는 상태 | `expectedDate`(정산 예정일)가 확정된 상태 |
| **IN_PROGRESS** | 정산 중 | 실제 정산 지급 처리가 진행 중인 상태 | 정보 수정이 제한되며, 외부 시스템(은행/PG)과 연동 중 |
| **COMPLETED** | 정산 완료 | 판매자에게 대금 지급이 최종 완료된 상태 | `settlementId`와 `settledAt` 정보가 필수로 존재해야 함 |
| **CANCELLED** | 취소됨 | 주문 취소 또는 반품으로 인해 정산이 무효화된 상태 | `cancelledAt` 정보를 포함하며, 정산 대상에서 제외됨 |

## 2.2 상태 전이 다이어그램
```mermaid
stateDiagram-v2
    [*] --> PENDING : 주문 생성

    PENDING --> CANCELLED : [결제 전 취소]<br/>사용자가 결제창 닫음 등

    note right of PENDING
        확정 데이터:
        - 주문 정보 (orderId, orderItemId, orderNumber, orderedAt, totalAmount, quantity, occuredAt, sellerId)
    end note
    
    PENDING --> ACCUMULATED : 결제 완료
    note right of ACCUMULATED
        확정 데이터:
        - 결제 정보( paymentKey, transactionKey, paymentMethodType, paidAt)
        - 금액 정보 (platformFee, pgFee, settlementAmount)
        - 예상 정산일 (expectedDate)
    end note

    %% 2. 결제 후 취소 (새로운 - 객체 생성 트리거)
    ACCUMULATED --> CANCEL_ITEM : [취소 이벤트 발생]
    READY --> CANCEL_ITEM : [취소 이벤트 발생]
    IN_PROGRESS --> CANCEL_ITEM : [취소 이벤트 발생]
    COMPLETED --> CANCEL_ITEM : [취소 이벤트 발생]

    state CANCEL_ITEM <<choice>>
    CANCEL_ITEM : 마이너스(-) 금액의 신규 객체 생성
    note right of CANCEL_ITEM
        추가 초기 데이터:
        - 원천 정산 ID (originId)
        - 정산 금액 ((negative) settlementAmount)
        - 취소 시각 (cancelledAt)
    end note
    
    note right of CANCELLED
        - 정산 시 무시
    end note
    
    ACCUMULATED --> READY : 구매 확정 (User/System)
    note right of READY
        - 구매 확정일 (comfirmedAt)
    end note

    READY --> IN_PROGRESS : 정산 배치 시작 (Scheduler)
    note right of IN_PROGRESS
        확정 데이터:
        - 정산 ID (settlementId)
        - 실제 정산 기준일 (settledDate)
    end note

    IN_PROGRESS --> COMPLETED : 송금 성공 (API Response)
    note right of COMPLETED
        - 실제 완료 시각 (completedAt)
    end note
```

---

## 2.2 상태 전환 흐름 (State Transition)

1. **정상 흐름**: 
   `PENDING` → `ACCUMULATED` → `READY` → `IN_PROGRESS` → `COMPLETED`
   
2. **취소 흐름**: 
   - `PENDING` 상태에서 취소 시 바로 `CANCELLED` (금액 정보 없음)
   - `ACCUMULATED` 또는 `READY` 상태에서 취소 시 `CANCELLED` (기존 정산 데이터 역분개 필요)

3. **조회 제약 사항**:
   * **금액 조회**: `ACCUMULATED` 상태 이후부터 가능합니다.
   * **정산 결과 조회**: `COMPLETED` 상태에서만 정산 ID 및 완료 일시 확인이 가능합니다.

# 3. 도메인 비즈니스 규칙

1. **상태 무결성**: 
   - `PENDING` 상태일 때는 결제/금액/정산 관련 데이터가 모두 비어있어야 합니다.
2. **조회 권한**: 
   - 정산 완료 정보(`settlementId` 등)는 `COMPLETED` 상태에서만 접근 가능합니다.
   - 금액 정보(`AmountInfo`)는 `PENDING` 상태에서는 접근할 수 없습니다.
   - 결제 정보(`PaymentInfo`)는 `PENDING` 상태에서는 접근할 수 없습니다.
3. **생성 규칙**: 
   - `createPaymentItem` 호출 시 수량은 최소 1개, 금액은 0원보다 커야 합니다.

# [부록 1] 정산 항목 유형 정의 (SettlementItemType)
| 항목 유형 (Type) | 수수료 반영 | 금액 부호 | 산정 로직 |
|:---|:---|:---|:---|
| ITEM_PAYMENT | YES | + | totalAmount × 고정 요율(%) 기반 신규 계산 |
| DEDUCTION_REFUND | YES | - | originId 데이터의 금액/수수료를 복사 후 -1 곱함 |