# 📦 Order(Purchase) 도메인 명세

## 1. 개요
펀딩에서 발생하는 주문 관련 도메인 입니다.
| 항목 | 내용 |
| --- | --- |
| **책임** | 주문 생성, 주문 상태 관리, 상품 스냅샷 관리, 구매 확정 및 취소 flow 제어 |
| **핵심 엔티티** | `Order`, `OrderItem` |
| **특이사항** | 인증/인가 모듈과 멤버 모듈이 분리되어 있어, `buyerId`, `sellerId` 등 식별자 위주로 참조 |

## 2. 엔티티 명세

### 2.1. Order (주문 기본)

주문 전체의 상태와 결제 요약을 관리하는 Root 엔티티입니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `id` | `Long` | false | 주문 고유 PK |  |
| `orderNumber` | `String` | false | 비즈니스 주문 번호 | 패턴 `ORD-UUID12앞12자리-LocalDateTime` |
| `buyerId` | `Long` | false | 구매자(Member) 식별자 |  |
| `totalAmount` | `Money` | false | 총 주문 금액 (VO) | MoneyVo에 1000원 이상이라는 커스텀 예외 처리 로직 추가 |
| `paymentMethod` | `PaymentMethod` | false | 결제 수단 | **bc:shared:VO** - `CARD`, `KAKAO_PAY`, `NAVER_PAY`, `TOSS_PAY`, `ACCOUNT_TRANSFER`, `VIRTUAL_ACCOUNT`, `BANK_TRANSFER`, `DEPOSIT`, `POINT` |
| `status` | `OrderStatus` | false | 주문 전체 상태 | **bc:shared:VO** - `ORDERED`, `PAYMENT_PENDING`, `CONFIRMED`, `CANCELED`, `PARTIAL_CANCELED` |
| `paymentKey` | `String` | true | 결제 연동 키 (Payment 도메인 연합용) |  |
| `createdAt` | `LocalDateTime` | false | 주문 생성 일시 |  |
| `confirmedAt` | `LocalDateTime` | true | 최종 구매 확정 일시 |  |
| `cancelledAt` | `LocalDateTime` | true | 주문 취소 일시 |  |

### 2.2. OrderItem (주문 품목)

주문 내 개별 상품(일반 상품, 펀딩, 쿠폰 등)에 대한 상세 정보를 관리합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `id` | `Long` | false | 품목 PK |  |
| `orderId` | `Long` | false | 연관 주문 ID (FK) |  |
| `targetSnapshotId` | `Long` | false | 주문 당시 상품/컨텐츠 스냅샷 ID |  |
| `targetType` | `TargetType` | false | 아이템 유형 | **bc:shared:VO** - `PRODUCT`,`FUNDING`,`DEPOSIT`,`COUPON`  |
| `sellerId` | `Long` | false | 판매자/대상자 식별자 |  |
| `receiverId` | `Long` | false | 수령인/확정 주체 식별자 |  |
| `price` | `Money` | false | 단가 | **bc:shared:VO** |
| `quantity` | `Quantity` | false | 수량 | **bc:shared:VO** |
| `status` | `OrderStatus` | false | 개별 품목 상태 | |

---

## 3. 상태 정의 및 전이

### 3.1. OrderStatus (주문 상태)

| 값 | 설명 | 비고 |
| --- | --- | --- |
| `PAYMENT_PENDING` | 주문 생성 직후, 결제 대기 | 가상계좌나 PG 결제창 진입 전 상태 |
| `ORDERED` | 결제 완료 | 실제 주문 효력 발생 |
| `CONFIRMED` | 구매 확정 | 정산 대상 포함, 취소 불가 상태 |
| `CANCELED` | 주문 취소 | 결제 전/후 취소 처리됨 |

### 3.2. 주요 상태 전이 메서드

* **`toOrdered(paymentKey)`**: 결제 시스템으로부터 승인 응답을 받은 후 호출됩니다. `PAYMENT_PENDING` 상태에서만 가능합니다.
* **`toConfirmed()`**: 사용자가 구매 확정을 하거나 자동 확정 로직에 의해 호출됩니다. `ORDERED` 상태에서만 가능합니다.
* **`toCancelled()`**: 고객 요청 혹은 시스템 미결제로 인해 취소될 때 호출됩니다. **이미 확정(`CONFIRMED`)된 주문은 취소할 수 없습니다.**

---

## 4. 핵심 비즈니스 로직

### 4.1. 주문 번호 생성 규칙 (`generateOrderNumber`)

중복 방지와 시독성을 위해 아래 조합으로 생성합니다.

* **Prefix**: `ORD-`
* **Random**: UUID 기반 12자리 대문자
* **Timestamp**: `yyyyMMddHHmmss` (생성 시각)

### 4.2. 자동 취소 검증 (`canAutoCancel`)

`PAYMENT_PENDING` 상태의 주문이 특정 시간(`minutes`) 동안 결제되지 않은 경우 시스템에서 자동으로 취소할 수 있는지 여부를 판단합니다.

---

## 5. 도메인 간 연관 관계 (Purchase & Payment)

주문(Purchase) 도메인과 결제(Payment) 도메인은 서로 독립적이지만 `paymentKey`와 이벤트를 통해 느슨하게 결합됩니다.

| 구분 | Purchase (Order) | Payment |
| --- | --- | --- |
| **상태 관리** | `OrderStatus` (비즈니스 흐름) | `PaymentStatus` (돈의 흐름) |
| **연결 고리** | `orderNumber` / `paymentKey` | `orderId` / `paymentKey` |
| **트리거** | 주문서 생성 시 결제 요청 | 결제 완료 시 주문 상태 `ORDERED` 변경 |

---

// 🚨 추가 중

--- 

# 📦 Order(Purchase) 도메인 부속 명세

## 1. 공통 타입 (Shared Enums)

주문 및 결제 프로세스에서 사용되는 비즈니스 분류 체계입니다.

### 1.1. PaymentMethod (결제 수단)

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

### 1.2. TargetType (주문 대상 유형)

`OrderItem`이 참조하는 실제 상품이나 컨텐츠의 종류입니다.

| 값 | 설명 | 비고 |
| --- | --- | --- |
| `PRODUCT` | 일반 상품 | 일반 커머스 아이템 |
| `FUNDING` | 펀딩 상품 | 선물하기 등 펀딩형 아이템 |
| `DEPOSIT` | 예치금 | 예치금 충전 시 사용 |
| `COUPON` | 쿠폰 | 쿠폰 구매 시 사용 |

---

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



---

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

