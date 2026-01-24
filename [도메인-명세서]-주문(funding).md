## 📦 개요
펀딩에서 발생하는 주문 관련 도메인 입니다.
| 항목 | 내용 |
| --- | --- |
| **책임** | 주문 생성, 주문 상태 관리, 상품 스냅샷 관리, 구매 확정 및 취소 flow 제어 |
| **핵심 엔티티** | `Order`, `OrderItem` |
| **특이사항** | 인증/인가 모듈과 멤버 모듈이 분리되어 있어, `buyerId`, `sellerId` 등 식별자 위주로 참조 |

## 📦 엔티티 명세 (Entity Specification)

### 1. Order (주문 기본)
주문 전체의 상태와 결제 요약을 관리하는 Root 엔티티입니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
| :--- | :--- | :---: | :--- | :--- |
| `id` | `Long` | `false` | 주문 고유 PK | `5001` |
| `orderNumber` | `String` | `false` | 비즈니스 주문 번호 | 패턴 `ORD-UUID12앞12자리-LocalDateTime` |
| `buyerId` | `Long` | `false` | 구매자(Member) 식별자 | `101` |
| `totalAmount` | `Money` | `false` | 총 주문 금액 (VO) | 1000원 이상이라는 커스텀 예외 처리 로직 포함 |
| `paymentMethod` | `PaymentMethod`| `false` | 결제 수단 (bc:shared:VO) | `CARD`, `DEPOSIT`, `KAKAO_PAY` 등 |
| `status` | `OrderStatus` | `false` | 주문 전체 상태 (bc:shared:VO) | `PAYMENT_PENDING`, `PAID`, `CONFIRMED`, `CANCELED` |
| `paymentKey` | `String` | `true` | 결제 연동 키 (Payment 도메인 연합용) | `ps_5K1brAEx4v...` |
| `createdAt` | `LocalDateTime`| `false` | 주문 생성 일시 | `2026-01-25 02:00:00` |
| `confirmedAt` | `LocalDateTime`| `true` | 최종 구매 확정 일시 | `2026-01-25 03:00:00` |
| `cancelledAt` | `LocalDateTime`| `true` | 주문 취소 일시 | |

### 2. OrderItem (주문 품목)
주문 내 개별 상품(일반 상품, 펀딩, 쿠폰 등)에 대한 상세 정보를 관리합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
| :--- | :--- | :---: | :--- | :--- |
| `id` | `Long` | `false` | 품목 PK | `9001` |
| `orderId` | `Long` | `false` | 연관 주문 ID (FK) | `5001` |
| `targetSnapshotId`| `Long` | `false` | 주문 당시 상품/컨텐츠 스냅샷 ID | `772` |
| `targetType` | `TargetType` | `false` | 아이템 유형 (bc:shared:VO) | `PRODUCT`, `FUNDING`, `DEPOSIT`, `COUPON` |
| `sellerId` | `Long` | `false` | 판매자/대상자 식별자 | `22` |
| `receiverId` | `Long` | `false` | 수령인/확정 주체 식별자 | `33` |
| `price` | `Money` | `false` | 단가 (bc:shared:VO) | `10000` |
| `quantity` | `Quantity` | `false` | 수량 (bc:shared:VO) | `1` |
| `status` | `OrderStatus` | `false` | 개별 품목 상태 (주문 상태와 동기화) | `PAID` |

---

## 📦 상태 정의 및 전이

### 1. OrderStatus (주문 상태)

| 값 | 설명 | 비고 |
| --- | --- | --- |
| `PAYMENT_PENDING` | 주문 생성 직후, 결제 대기 | 가상계좌나 PG 결제창 진입 전 상태 |
| `ORDERED` | 결제 완료 | 실제 주문 효력 발생 |
| `CONFIRMED` | 구매 확정 | 정산 대상 포함, 취소 불가 상태 |
| `CANCELED` | 주문 취소 | 결제 전/후 취소 처리됨 |

### 2. 주요 상태 전이 메서드

* **`toOrdered(paymentKey)`**: 결제 시스템으로부터 승인 응답을 받은 후 호출됩니다. `PAYMENT_PENDING` 상태에서만 가능합니다.
* **`toConfirmed()`**: 사용자가 구매 확정을 하거나 자동 확정 로직에 의해 호출됩니다. `ORDERED` 상태에서만 가능합니다.
* **`toCancelled()`**: 고객 요청 혹은 시스템 미결제로 인해 취소될 때 호출됩니다. **이미 확정(`CONFIRMED`)된 주문은 취소할 수 없습니다.**

---

## 📦 핵심 비즈니스 로직

### 1. 주문 번호 생성 규칙 (`generateOrderNumber`)

중복 방지와 시독성을 위해 아래 조합으로 생성합니다.

* **Prefix**: `ORD-`
* **Random**: UUID 기반 12자리 대문자
* **Timestamp**: `yyyyMMddHHmmss` (생성 시각)

### 2. 자동 취소 검증 (`canAutoCancel`)

`PAYMENT_PENDING` 상태의 주문이 특정 시간(`minutes`) 동안 결제되지 않은 경우 시스템에서 자동으로 취소할 수 있는지 여부를 판단합니다.

---

## 📦 도메인 간 연관 관계 (Purchase & Payment)

주문(Purchase) 도메인과 결제(Payment) 도메인은 서로 독립적이지만 `paymentKey`와 이벤트를 통해 느슨하게 결합됩니다.

| 구분 | Purchase (Order) | Payment |
| --- | --- | --- |
| **상태 관리** | `OrderStatus` (비즈니스 흐름) | `PaymentStatus` (돈의 흐름) |
| **연결 고리** | `orderNumber` / `paymentKey` | `orderId` / `paymentKey` |
| **트리거** | 주문서 생성 시 결제 요청 | 결제 완료 시 주문 상태 `ORDERED` 변경 |

---

## 📦 기능 정의 및 현황

| 구분 | 기능 명칭 | 상태 | 상세 설명 |
| :--- | :--- | :---: | :--- |
| **주문** | 주문 생성 | ✅ | 장바구니 기반 복수 아이템 주문 생성 |
| | 주문 확정 | ✅ | 사용자 요청 시 `PAID` → `CONFIRMED` 전이 |
| | 주문 취소 | ✅ | 확정 전 상태에서 결제 취소 API 연동 취소 |
| **결제** | 결제 API 호출 | ✅ | 주문 생성 직후 `bc:money` 결제 시작 요청 |
| | 이벤트 수신 | ✅ | 결제 결과(성공/실패/취소/환불) 이벤트 수신 및 상태 반영 |
| **시스템** | 자동 만료 삭제 | ✅ | 결제 대기 10분 초과 시 스케줄러를 통한 자동 삭제 |
| **검증** | 결제 전 검증 강화 | 🚧 | 중복 결제 및 펀딩 만료 여부 등 검증 로직 추가 예정 |
| **부분취소**| 아이템 부분 취소 | 🚧 | 특정 아이템 취소 시 주문서 재구성 및 부분 환불 로직 예정 |

--- 

## 📦 연동 흐름 도식화 (Integration Flow)

### 1. 주문 및 결제 프로세스
주문 생성부터 결제 완료까지의 데이터 흐름입니다.

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Order as bc:order (Funding)
    participant Money as bc:money (Payment)

    User->>Order: 주문 생성 요청 (POST /api/order/create)
    Order->>Order: Order/OrderItem 생성 (PAYMENT_PENDING)
    Order->>Money: 결제 시작 요청 (POST /api/payments/initiate)
    
    Note over Money: 예치금 차감 또는 PG 연동
    
    Money-->>Order: [Event] PaymentSucceededForOrderEvent 발행
    Order->>Order: 주문 상태 변경 (PAID)
    Order-->>User: 주문 완료 응답
```

### 2. 주문 취소 및 환불 프로세스
사용자가 주문 확정 전에 취소를 요청하는 경우의 흐름입니다.

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Order as bc:order (Funding)
    participant Money as bc:money (Payment)

    User->>Order: 주문 취소 요청 (POST /api/order/cancel)
    Order->>Order: 상태 검증 (CONFIRMED 여부 체크)
    Order->>Money: 결제 취소 요청 (POST /api/payments/cancel)
    
    Money-->>Order: [Event] PaymentRefundedForOrderEvent 발행
    Order->>Order: 주문 상태 변경 (REFUNDED)
    Order-->>User: 취소 완료 응답
```

--- 

## 📦 Order(Purchase) 도메인 부속 명세

### 1. 공통 타입 (Shared Enums)

주문 및 결제 프로세스에서 사용되는 비즈니스 분류 체계입니다.

#### 1.1. PaymentMethod (결제 수단)

주문 시 선택 가능한 결제 방식입니다.

| 값 | 설명 | 상세 내용 |
| --- | --- | --- |
| `CARD` | 카드 결제 | 신용카드 / 체크카드 |
| `KAKAO_PAY` | 카카오페이 | 카카오페이 간편결제 |
| `NAVER_PAY` | 네이버페이 | 네이버페이 간편결제 |
| `TOSS_PAY` | 토스페이 | 토스 간편결제 |
| `ACCOUNT_TRANSFER` | 계좌이체 | 실시간 계좌이체 |
| `VIRTUAL_ACCOUNT` | 가상계좌 | 가상계좌 입금 |
| `BANK_TRANSFER` | 무통장 입금 | 은행 창구 또는 ATM 무통장 입금 |
| `DEPOSIT` | 예치금 결제 | 서비스 내부 예치금 사용 |
| `POINT` | 포인트 결제 | 서비스 내부 포인트 사용 |

#### 1.2. TargetType (주문 대상 유형)

`OrderItem`이 참조하는 실제 상품이나 컨텐츠의 종류입니다.

| 값 | 설명 | 비고 |
| --- | --- | --- |
| `PRODUCT` | 일반 상품 | 일반 커머스 아이템 |
| `FUNDING` | 펀딩 상품 | 선물하기 등 펀딩형 아이템 |
| `DEPOSIT` | 예치금 | 예치금 충전 시 사용 |
| `COUPON` | 쿠폰 | 쿠폰 구매 시 사용 |

## 2. 값 객체 (Value Objects)

도메인의 핵심 비즈니스 제약 조건을 포함하는 불변 객체입니다.

### 2.1. Money (금액)

금액 계산 및 정합성을 보장하는 객체입니다. (`Java Record` 사용)

* **제약 조건**:
* `null` 불가.
* 음수 금액 불가 (`signum < 0`).
* **최소 주문 금액**: 1,000원 이상이어야 함.


* **주요 기능**:
* 사칙 연산 (`plus`, `minus`): 연산 시마다 새로운 객체 반환 (불변성).
* 비교 연산 (`isLessThan`, `isGreaterThan` 등).



### 2.2. Quantity (수량)

상품의 개수를 정의하는 객체입니다.

* **제약 조건**:
* 최소 1개 이상이어야 함. (0개 이하일 경우 `IllegalArgumentException` 발생)


## 3. 엔티티와 VO의 관계도

주문 도메인 내에서 위 타입들이 어떻게 활용되는지 요약한 구조입니다.

| 엔티티 | 필드 | 타입 | 역할 |
| --- | --- | --- | --- |
| **Order** | `totalAmount` | `Money` | 주문 전체의 총액 및 최소 결제 금액 검증 |
|  | `paymentMethod` | `PaymentMethod` | 결제 방식 분기 처리 |
| **OrderItem** | `price` | `Money` | 개별 품목의 단가 관리 |
|  | `quantity` | `Quantity` | 최소 1개 이상의 수량 보장 |
|  | `targetType` | `TargetType` | 상품/펀딩 등 도메인 로직 분기 |

---

## 📦 향후 개선 사항 (Future Improvements)
*   **검증 강화**: 결제 요청 전 이미 결제된 주문인지, 해당 펀딩이 만료되었는지에 대한 철저한 유효성 검사 추가.
*   **부분 취소 구현**: `PARTIAL_CANCELED` 상태 도입 및 부분 취소 후 남은 금액에 대한 신규 주문 생성 메커니즘 구축.
*   **만료 정책 고도화**: 단순 삭제 방식에서 이력 보존을 위한 상태 변경 방식으로의 전환 검토.