# Payment 이벤트 상세 명세

> 📄 **상위 문서**: [Payment 도메인 명세](https://github.com/prgrms-be-adv-devcourse/beadv4_4_Team201_BE/wiki/%EA%B2%B0%EC%A0%9C-%EB%AA%A8%EB%93%88-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84)

---

## 목차

- [1. Payment → Order 이벤트](#1-payment--order-이벤트)
- [2. Payment → Funding 이벤트](#2-payment--funding-이벤트)
- [3. Payment → Wallet 이벤트](#3-payment--wallet-이벤트)
- [4. Payment → 외부 PG 이벤트](#4-payment--외부-pg-이벤트)
- [5. Order → Payment 이벤트](#5-order--payment-이벤트)
- [6. Wallet → Payment 이벤트](#6-wallet--payment-이벤트)

---

## 1. Payment → Order 이벤트

### PaymentSucceededForOrderEvent

결제 성공 시 Order 도메인에 전달하여 주문 상태를 갱신합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `orderId` | `String` | false | 주문 ID | `"order_xyz789"` |
| `userId` | `String` | false | 결제자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 결제 금액 | `10000` |
| `paymentMethod` | `PaymentMethod` | false | 결제 수단 | `WALLET` |
| `paidAt` | `Instant` | false | 결제 완료 시각 | `"2024-01-23T10:30:00Z"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440001",
  "eventType": "PaymentSucceededForOrderEvent",
  "occurredAt": "2024-01-23T10:30:00Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "orderId": "order_xyz789",
  "userId": "user_001",
  "amount": 10000,
  "paymentMethod": "WALLET",
  "paidAt": "2024-01-23T10:30:00Z"
}
```

---

### PaymentFailedForOrderEvent

결제 실패 시 Order 도메인에 전달하여 주문 상태를 갱신하고 재시도 여부를 판단합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `orderId` | `String` | false | 주문 ID | `"order_xyz789"` |
| `userId` | `String` | false | 결제자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 시도한 결제 금액 | `10000` |
| `paymentMethod` | `PaymentMethod` | false | 시도한 결제 수단 | `WALLET` |
| `failedAt` | `String` | false | 실패 발생 지점 | `"WALLET_DEBIT"` |
| `reason` | `String` | false | 실패 사유 | `"잔액 부족"` |
| `retryable` | `Boolean` | false | 재시도 가능 여부 | `true` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440002",
  "eventType": "PaymentFailedForOrderEvent",
  "occurredAt": "2024-01-23T10:30:05Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "orderId": "order_xyz789",
  "userId": "user_001",
  "amount": 10000,
  "paymentMethod": "WALLET",
  "failedAt": "WALLET_DEBIT",
  "reason": "잔액 부족",
  "retryable": true
}
```

---

### PaymentCancelledForOrderEvent

결제 취소 완료 시 Order 도메인에 전달하여 주문 상태를 갱신합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `orderId` | `String` | false | 주문 ID | `"order_xyz789"` |
| `userId` | `String` | false | 결제자 ID | `"user_001"` |
| `refundedAmount` | `BigDecimal` | false | 환불 금액 | `10000` |
| `refundedTo` | `PaymentMethod` | false | 환불 대상 | `WALLET` |
| `cancelledAt` | `Instant` | false | 취소 완료 시각 | `"2024-01-23T11:00:00Z"` |
| `cancelledBy` | `String` | false | 취소 주체 | `"USER"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440003",
  "eventType": "PaymentCancelledForOrderEvent",
  "occurredAt": "2024-01-23T11:00:00Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "orderId": "order_xyz789",
  "userId": "user_001",
  "refundedAmount": 10000,
  "refundedTo": "WALLET",
  "cancelledAt": "2024-01-23T11:00:00Z",
  "cancelledBy": "USER"
}
```

---

## 2. Payment → Funding 이벤트

### PaymentSucceededForFundingEvent

펀딩 결제 성공 시 Funding 도메인에 전달하여 Contribution을 생성합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `orderId` | `String` | false | 주문 ID | `"order_xyz789"` |
| `fundingId` | `String` | false | 펀딩 ID | `"fund_001"` |
| `userId` | `String` | false | 후원자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 후원 금액 | `50000` |
| `paymentMethod` | `PaymentMethod` | false | 결제 수단 | `WALLET` |
| `paidAt` | `Instant` | false | 결제 완료 시각 | `"2024-01-23T10:30:00Z"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440004",
  "eventType": "PaymentSucceededForFundingEvent",
  "occurredAt": "2024-01-23T10:30:00Z",
  "correlationId": "corr_fund789",
  "paymentId": 1001,
  "orderId": "order_xyz789",
  "fundingId": "fund_001",
  "userId": "user_001",
  "amount": 50000,
  "paymentMethod": "WALLET",
  "paidAt": "2024-01-23T10:30:00Z"
}
```

---

### PaymentCancelledForFundingEvent

펀딩 결제 취소 시 Funding 도메인에 전달하여 Contribution을 취소합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `orderId` | `String` | false | 주문 ID | `"order_xyz789"` |
| `fundingId` | `String` | false | 펀딩 ID | `"fund_001"` |
| `userId` | `String` | false | 후원자 ID | `"user_001"` |
| `refundedAmount` | `BigDecimal` | false | 환불 금액 | `50000` |
| `cancelledAt` | `Instant` | false | 취소 완료 시각 | `"2024-01-23T11:00:00Z"` |
| `cancelReason` | `String` | true | 취소 사유 | `"사용자 요청"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440005",
  "eventType": "PaymentCancelledForFundingEvent",
  "occurredAt": "2024-01-23T11:00:00Z",
  "correlationId": "corr_fund789",
  "paymentId": 1001,
  "orderId": "order_xyz789",
  "fundingId": "fund_001",
  "userId": "user_001",
  "refundedAmount": 50000,
  "cancelledAt": "2024-01-23T11:00:00Z",
  "cancelReason": "사용자 요청"
}
```

---

## 3. Payment → Wallet 이벤트

### PaymentWalletDebitRequestEvent

결제 처리를 위해 Wallet 도메인에 잔액 차감을 요청합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `walletId` | `String` | false | 지갑 ID | `"wallet_001"` |
| `userId` | `String` | false | 사용자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 차감 요청 금액 | `10000` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"1001_debit"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440006",
  "eventType": "PaymentWalletDebitRequestEvent",
  "occurredAt": "2024-01-23T10:29:55Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "walletId": "wallet_001",
  "userId": "user_001",
  "amount": 10000,
  "idempotencyKey": "1001_debit"
}
```

---

### PaymentWalletCreditRequestEvent

환불 처리를 위해 Wallet 도메인에 잔액 충전을 요청합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `walletId` | `String` | false | 지갑 ID | `"wallet_001"` |
| `userId` | `String` | false | 사용자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 충전 요청 금액 | `10000` |
| `reason` | `CreditReason` | false | 충전 사유 | `REFUND` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"1001_credit"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440007",
  "eventType": "PaymentWalletCreditRequestEvent",
  "occurredAt": "2024-01-23T10:59:55Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "walletId": "wallet_001",
  "userId": "user_001",
  "amount": 10000,
  "reason": "REFUND",
  "idempotencyKey": "1001_credit"
}
```

**CreditReason 값:**

| 값 | 설명 |
|----|------|
| `REFUND` | 결제 취소 환불 |
| `CHARGE` | 예치금 충전 |
| `COMPENSATION` | 보상 지급 |

---

## 4. Payment → 외부 PG 이벤트

> **Note:** 외부 PG 연동은 이벤트 기반이 아닌 동기 API 호출 방식입니다. 아래는 내부 기록/모니터링용 이벤트입니다.

### PgPaymentRequestedEvent

외부 PG에 결제 승인을 요청했음을 기록합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `pgProvider` | `String` | false | PG사 | `"TOSS"` |
| `pgPaymentKey` | `String` | false | PG 결제 키 | `"tgen_abc..."` |
| `amount` | `BigDecimal` | false | 요청 금액 | `50000` |
| `requestedAt` | `Instant` | false | 요청 시각 | `"2024-01-23T10:29:50Z"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440017",
  "eventType": "PgPaymentRequestedEvent",
  "occurredAt": "2024-01-23T10:29:50Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "pgProvider": "TOSS",
  "pgPaymentKey": "tgen_abc123",
  "amount": 50000,
  "requestedAt": "2024-01-23T10:29:50Z"
}
```

---

### PgPaymentConfirmedEvent

외부 PG에서 결제 승인 응답을 받았음을 기록합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `pgProvider` | `String` | false | PG사 | `"TOSS"` |
| `pgPaymentKey` | `String` | false | PG 결제 키 | `"tgen_abc..."` |
| `pgTransactionId` | `String` | false | PG 거래 ID | `"txn_12345"` |
| `amount` | `BigDecimal` | false | 승인 금액 | `50000` |
| `confirmedAt` | `Instant` | false | 승인 시각 | `"2024-01-23T10:30:00Z"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440018",
  "eventType": "PgPaymentConfirmedEvent",
  "occurredAt": "2024-01-23T10:30:00Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "pgProvider": "TOSS",
  "pgPaymentKey": "tgen_abc123",
  "pgTransactionId": "txn_12345",
  "amount": 50000,
  "confirmedAt": "2024-01-23T10:30:00Z"
}
```

---

### PgPaymentFailedEvent

외부 PG에서 결제 실패 응답을 받았음을 기록합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `pgProvider` | `String` | false | PG사 | `"TOSS"` |
| `pgPaymentKey` | `String` | false | PG 결제 키 | `"tgen_abc..."` |
| `pgErrorCode` | `String` | false | PG 오류 코드 | `"CARD_LIMIT_EXCEEDED"` |
| `pgErrorMessage` | `String` | false | PG 오류 메시지 | `"카드 한도 초과"` |
| `failedAt` | `Instant` | false | 실패 시각 | `"2024-01-23T10:30:00Z"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440019",
  "eventType": "PgPaymentFailedEvent",
  "occurredAt": "2024-01-23T10:30:00Z",
  "correlationId": "corr_xyz789",
  "paymentId": 1001,
  "pgProvider": "TOSS",
  "pgPaymentKey": "tgen_abc123",
  "pgErrorCode": "CARD_LIMIT_EXCEEDED",
  "pgErrorMessage": "카드 한도 초과",
  "failedAt": "2024-01-23T10:30:00Z"
}
```

---

## 5. Order → Payment 이벤트

### OrderPaymentRequestEvent

Order 도메인에서 결제 처리를 요청합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `orderId` | `String` | false | 주문 ID | `"order_xyz789"` |
| `userId` | `String` | false | 주문자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 결제 요청 금액 | `10000` |
| `paymentType` | `PaymentType` | false | 결제 유형 | `FUNDING` |
| `paymentMethod` | `PaymentMethod` | false | 결제 수단 | `WALLET` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"550e8400-e29b-..."` |
| `metadata` | `Map<String, String>` | true | 추가 정보 | `{"fundingId": "fund_001"}` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440015",
  "eventType": "OrderPaymentRequestEvent",
  "occurredAt": "2024-01-23T10:29:50Z",
  "correlationId": "corr_xyz789",
  "orderId": "order_xyz789",
  "userId": "user_001",
  "amount": 10000,
  "paymentType": "FUNDING",
  "paymentMethod": "WALLET",
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440000",
  "metadata": {
    "fundingId": "fund_001"
  }
}
```

---

### OrderCancelRequestEvent

Order 도메인에서 결제 취소를 요청합니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `orderId` | `String` | false | 주문 ID | `"order_xyz789"` |
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `userId` | `String` | false | 요청자 ID | `"user_001"` |
| `cancelReason` | `String` | false | 취소 사유 | `"사용자 요청"` |
| `cancelledBy` | `String` | false | 취소 주체 | `"USER"` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"cancel_550e8400..."` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440016",
  "eventType": "OrderCancelRequestEvent",
  "occurredAt": "2024-01-23T10:59:50Z",
  "correlationId": "corr_xyz789",
  "orderId": "order_xyz789",
  "paymentId": 1001,
  "userId": "user_001",
  "cancelReason": "사용자 요청",
  "cancelledBy": "USER",
  "idempotencyKey": "cancel_550e8400-e29b-41d4-a716-446655440000"
}
```

**cancelledBy 값:**

| 값 | 설명 |
|----|------|
| `USER` | 사용자 직접 취소 |
| `SYSTEM` | 시스템 자동 취소 (타임아웃 등) |
| `ADMIN` | 관리자 취소 |

---

## 6. Wallet → Payment 이벤트

### WalletDebitCompletedEvent

Wallet 도메인에서 잔액 차감이 완료되었음을 알립니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `walletId` | `String` | false | 지갑 ID | `"wallet_001"` |
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `userId` | `String` | false | 사용자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 차감 금액 | `10000` |
| `balanceAfter` | `BigDecimal` | false | 차감 후 잔액 | `40000` |
| `transactionId` | `String` | false | 지갑 거래 ID | `"wtx_001"` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"1001_debit"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440008",
  "eventType": "WalletDebitCompletedEvent",
  "occurredAt": "2024-01-23T10:29:58Z",
  "correlationId": "corr_xyz789",
  "walletId": "wallet_001",
  "paymentId": 1001,
  "userId": "user_001",
  "amount": 10000,
  "balanceAfter": 40000,
  "transactionId": "wtx_001",
  "idempotencyKey": "1001_debit"
}
```

---

### WalletDebitFailedEvent

Wallet 도메인에서 잔액 차감이 실패했음을 알립니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `walletId` | `String` | false | 지갑 ID | `"wallet_001"` |
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `userId` | `String` | false | 사용자 ID | `"user_001"` |
| `requestedAmount` | `BigDecimal` | false | 요청 금액 | `10000` |
| `currentBalance` | `BigDecimal` | false | 현재 잔액 | `5000` |
| `failureReason` | `String` | false | 실패 사유 | `"INSUFFICIENT_BALANCE"` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"1001_debit"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440009",
  "eventType": "WalletDebitFailedEvent",
  "occurredAt": "2024-01-23T10:29:58Z",
  "correlationId": "corr_xyz789",
  "walletId": "wallet_001",
  "paymentId": 1001,
  "userId": "user_001",
  "requestedAmount": 10000,
  "currentBalance": 5000,
  "failureReason": "INSUFFICIENT_BALANCE",
  "idempotencyKey": "1001_debit"
}
```

**failureReason 값:**

| 값 | 설명 |
|----|------|
| `INSUFFICIENT_BALANCE` | 잔액 부족 |
| `WALLET_FROZEN` | 지갑 동결 상태 |
| `DAILY_LIMIT_EXCEEDED` | 일일 한도 초과 |

---

### WalletCreditCompletedEvent

Wallet 도메인에서 잔액 충전이 완료되었음을 알립니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `walletId` | `String` | false | 지갑 ID | `"wallet_001"` |
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `userId` | `String` | false | 사용자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 충전 금액 | `10000` |
| `balanceAfter` | `BigDecimal` | false | 충전 후 잔액 | `60000` |
| `transactionId` | `String` | false | 지갑 거래 ID | `"wtx_002"` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"1001_credit"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440010",
  "eventType": "WalletCreditCompletedEvent",
  "occurredAt": "2024-01-23T11:00:00Z",
  "correlationId": "corr_xyz789",
  "walletId": "wallet_001",
  "paymentId": 1001,
  "userId": "user_001",
  "amount": 10000,
  "balanceAfter": 60000,
  "transactionId": "wtx_002",
  "idempotencyKey": "1001_credit"
}
```

---

### WalletCreditFailedEvent

Wallet 도메인에서 잔액 충전이 실패했음을 알립니다.

| 필드 | 타입 | Nullable | 설명 | 예시 |
|------|------|----------|------|------|
| `walletId` | `String` | false | 지갑 ID | `"wallet_001"` |
| `paymentId` | `Long` | false | 결제 ID | `1001` |
| `userId` | `String` | false | 사용자 ID | `"user_001"` |
| `amount` | `BigDecimal` | false | 충전 요청 금액 | `10000` |
| `failureReason` | `String` | false | 실패 사유 | `"WALLET_NOT_FOUND"` |
| `idempotencyKey` | `String` | false | 멱등성 키 | `"1001_credit"` |

```json
{
  "eventId": "550e8400-e29b-41d4-a716-446655440011",
  "eventType": "WalletCreditFailedEvent",
  "occurredAt": "2024-01-23T11:00:00Z",
  "correlationId": "corr_xyz789",
  "walletId": "wallet_001",
  "paymentId": 1001,
  "userId": "user_001",
  "amount": 10000,
  "failureReason": "WALLET_NOT_FOUND",
  "idempotencyKey": "1001_credit"
}
```