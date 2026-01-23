## 1. 문제 정의

현재 결제에서 펀딩에 발행하는 `PaymentSucceededForFundingEvent`에 `fundingId` 필드가 존재합니다.

```java
public class PaymentSucceededForFundingEvent implements PaymentEvent {
    Long paymentId;
    String orderId;
    String fundingId;  // ← Payment가 이 값을 어떻게 아는가?
    String userId;
    BigDecimal amount;
    // ...
}
```

**핵심 질문**: Payment 도메인이 `fundingId`를 알 수 있는 경로가 불명확합니다.

### 1.2. 고려해야 할 원칙

| 원칙 | 설명 |
|------|------|
| **도메인 경계** | 각 도메인은 자신의 책임 범위 내 개념만 알아야 함 |
| **느슨한 결합** | 도메인 간 직접 의존을 최소화 |
| **단일 책임** | 각 서비스는 하나의 명확한 책임만 가짐 |
| **이벤트 자율성** | 이벤트 소비자가 필요한 정보를 스스로 조회할 수 있어야 함 |

---

## 2. 선택지 분석

### 2.1. 선택지 A: Metadata 패스스루

Order가 Payment 요청 시 `metadata`에 `fundingId`를 포함하고, Payment는 이를 그대로 이벤트에 포함하여 반환합니다.

#### 흐름

```mermaid
sequenceDiagram
    participant Order
    participant Payment
    participant Funding
    
    Order->>Payment: OrderPaymentRequestEvent{metadata: {fundingId: "fund_001"}}
    Payment->>Payment: 결제 처리
    Payment-->>Order: PaymentSucceededForOrderEvent{metadata: {fundingId: "fund_001"}}
    Payment-->>Funding: PaymentSucceededForFundingEvent{fundingId: "fund_001"}
```

#### 구현 예시

```java
// Order → Payment 요청
OrderPaymentRequestEvent.builder()
    .orderId("order_001")
    .amount(50000)
    .paymentType(PaymentType.FUNDING)
    .metadata(Map.of("fundingId", "fund_001"))
    .build();

// Payment 내부: metadata 저장
@Entity
public class Payment {
    // ...
    @Column(columnDefinition = "TEXT")
    private String metadata;  // JSON으로 저장
}

// Payment → Funding 이벤트 발행
PaymentSucceededForFundingEvent.builder()
    .paymentId(payment.getId())
    .fundingId(payment.getMetadataValue("fundingId"))  // 패스스루
    .build();
```

#### 평가

| 항목 | 평가 | 설명 |
|------|------|------|
| **도메인 경계** | ⚠️ 위반 | Payment가 `fundingId`라는 Funding 도메인 개념을 알게 됨 |
| **결합도** | ⚠️ 높음 | Payment ↔ Funding 직접 의존 발생 |
| **구현 복잡도** | ✅ 낮음 | 단순 패스스루, 추가 로직 불필요 |
| **확장성** | ⚠️ 제한적 | 새로운 결제 타입마다 metadata 필드 추가 필요 |
| **디버깅** | ✅ 용이 | 이벤트에 모든 정보가 포함됨 |

#### 장점
- 구현이 단순함
- Funding 입장에서 필요한 정보가 이벤트에 바로 있음
- 추가 조회 불필요

#### 단점
- Payment가 Funding 개념(`fundingId`)에 의존
- 결제 타입 추가 시 Payment 수정 필요 (예: 구독 결제 → `subscriptionId`)
- Payment 테이블에 비즈니스 무관한 데이터 저장

---

### 2.2. 선택지 B: Order 중개 (Payment → Order만 통신)

Payment는 Order하고만 통신하고, Order가 결제 타입에 따라 적절한 도메인(Funding 등)에 전달합니다.

#### 흐름

```mermaid
sequenceDiagram
    participant Order
    participant Payment
    participant Funding
    
    Order->>Payment: OrderPaymentRequestEvent
    Payment->>Payment: 결제 처리
    Payment-->>Order: PaymentSucceededForOrderEvent
    
    Note over Order: PaymentType 확인 후 분기
    Order-->>Funding: OrderFundingCompletedEvent{orderId, fundingId, ...}
```

#### 구현 예시

```java
// Payment는 Order에게만 알림 (fundingId 모름)
PaymentSucceededForOrderEvent.builder()
    .paymentId(payment.getId())
    .orderId(payment.getOrderId())
    .userId(payment.getUserId())
    .amount(payment.getAmount())
    .paymentMethod(payment.getPaymentMethod())
    .paidAt(Instant.now())
    .build();

// Order가 이벤트 수신 후 분기
@Component
public class PaymentEventHandler {
    
    @EventListener
    public void handlePaymentSucceeded(PaymentSucceededForOrderEvent event) {
        Order order = orderRepository.findById(event.getOrderId());
        
        if (order.getType() == OrderType.FUNDING) {
            // Order가 fundingId를 알고 있음
            applicationEventPublisher.publishEvent(
                OrderFundingCompletedEvent.builder()
                    .orderId(order.getId())
                    .fundingId(order.getFundingId())
                    .userId(event.getUserId())
                    .amount(event.getAmount())
                    .paidAt(event.getPaidAt())
                    .build()
            );
        }
    }
}
```

#### 평가

| 항목 | 평가 | 설명 |
|------|------|------|
| **도메인 경계** | ✅ 준수 | Payment는 결제만 알고, Order가 비즈니스 컨텍스트 관리 |
| **결합도** | ✅ 낮음 | Payment ↔ Order만 의존, Funding과 직접 의존 없음 |
| **구현 복잡도** | ⚠️ 중간 | Order에 이벤트 핸들러 및 분기 로직 추가 필요 |
| **확장성** | ✅ 좋음 | 새로운 결제 타입은 Order에서만 분기 추가 |
| **디버깅** | ⚠️ 추적 필요 | 이벤트가 Order를 거쳐가므로 흐름 추적 필요 |

#### 장점
- Payment가 순수하게 "결제" 책임만 가짐
- 새로운 비즈니스 타입 추가 시 Payment 수정 불필요
- Order가 비즈니스 컨텍스트의 중심 역할 (자연스러움)

#### 단점
- Order가 중개 역할로 인한 책임 증가
- 이벤트 hop이 하나 추가됨 (latency 미미하지만 존재)
- Order 도메인 로직 복잡도 증가

---

### 2.3. 선택지 C: Funding이 orderId로 조회

Payment는 `orderId`만 전달하고, Funding이 `orderId`를 기반으로 관련 데이터를 직접 조회합니다.

#### 흐름

```mermaid
sequenceDiagram
    participant Order
    participant Payment
    participant Funding
    
    Order->>Payment: OrderPaymentRequestEvent
    Payment->>Payment: 결제 처리
    Payment-->>Funding: PaymentSucceededEvent{orderId, paymentId, ...}
    
    Note over Funding: orderId로 Funding 정보 조회
    Funding->>Funding: fundingRepository.findByOrderId(orderId)
```

#### 구현 예시

```java
// Payment 이벤트 (fundingId 없음)
PaymentSucceededEvent.builder()
    .paymentId(payment.getId())
    .orderId(payment.getOrderId())
    .userId(payment.getUserId())
    .amount(payment.getAmount())
    .build();

// Funding 도메인에서 이벤트 처리
@Component
public class PaymentEventHandler {
    
    private final FundingRepository fundingRepository;
    
    @EventListener
    public void handlePaymentSucceeded(PaymentSucceededEvent event) {
        // orderId로 Funding 조회
        Funding funding = fundingRepository.findByOrderId(event.getOrderId())
            .orElseThrow(() -> new FundingNotFoundException(event.getOrderId()));
        
        funding.addContribution(
            event.getUserId(),
            event.getAmount(),
            event.getPaymentId()
        );
    }
}
```

#### 평가

| 항목 | 평가 | 설명 |
|------|------|------|
| **도메인 경계** | ⚠️ 부분 위반 | Funding이 `orderId` 개념에 의존 |
| **결합도** | ⚠️ 중간 | Funding → Order 방향 의존 발생 |
| **구현 복잡도** | ⚠️ 중간 | Funding에 orderId 기반 조회 로직 필요 |
| **확장성** | ⚠️ 제한적 | 모든 결제 타입이 orderId로 조회 가능해야 함 |
| **디버깅** | ⚠️ 조회 실패 가능 | 이벤트만으로 정보 불충분, 조회 실패 시 처리 필요 |

#### 장점
- Payment 이벤트가 단순함 (범용적)
- Payment가 비즈니스 타입을 전혀 몰라도 됨

#### 단점
- Funding이 Order 개념(`orderId`)에 의존
- 조회 실패 시 에러 처리 복잡 (데이터 정합성 문제)
- Funding 테이블에 `orderId` 컬럼 및 인덱스 필요
- 이벤트 소비 시점에 추가 DB 조회 발생

---

## 3. 비교 매트릭스

| 평가 항목 | A. Metadata 패스스루 | B. Order 중개 | C. orderId 조회 |
|----------|---------------------|---------------|-----------------|
| **도메인 경계 준수** | ❌ | ✅ | ⚠️ |
| **결합도** | 높음 (Payment↔Funding) | 낮음 (Payment↔Order) | 중간 (Funding→Order) |
| **Payment 단순성** | ⚠️ metadata 관리 | ✅ 결제만 담당 | ✅ 결제만 담당 |
| **Order 복잡도** | ✅ 낮음 | ⚠️ 중개 로직 추가 | ✅ 낮음 |
| **Funding 복잡도** | ✅ 낮음 | ✅ 낮음 | ⚠️ 조회 로직 추가 |
| **확장성** | ❌ 타입별 metadata 추가 | ✅ Order에서만 분기 | ⚠️ 조회 패턴 통일 필요 |
| **이벤트 자족성** | ✅ 모든 정보 포함 | ✅ 모든 정보 포함 | ❌ 추가 조회 필요 |
| **구현 복잡도** | 낮음 | 중간 | 중간 |
| **테스트 용이성** | ✅ | ✅ | ⚠️ Repository mock 필요 |

---

## 4. 아키텍처 관점 분석

### 4.1. 의존성 그래프

#### 선택지 A
```
Payment ──────▶ Order
    │
    └──────────▶ Funding (직접 의존)
```

#### 선택지 B
```
Payment ──────▶ Order ──────▶ Funding
                  │
                  └──────▶ (다른 비즈니스 타입)
```

#### 선택지 C
```
Payment ──────▶ Order
                  ▲
Funding ──────────┘ (역방향 의존)
```

### 4.2. 변경 영향도 분석

**시나리오: "구독 결제" 기능 추가**

| 선택지 | 변경 범위 |
|--------|----------|
| A | Payment에 `subscriptionId` metadata 처리 추가, 새 이벤트 타입 추가 |
| B | Order에 `SUBSCRIPTION` 타입 분기 추가 (Payment 변경 없음) |
| C | Subscription 도메인에 `orderId` 조회 로직 추가 |

**시나리오: "Funding 도메인 리팩토링 (fundingId → campaignId 변경)"**

| 선택지 | 변경 범위 |
|--------|----------|
| A | Payment의 metadata 키, 이벤트 필드명 변경 필요 |
| B | Order의 Funding 연동 부분만 변경 (Payment 변경 없음) |
| C | Funding 내부만 변경 (조회 로직은 동일) |

---

### 5.1. 선택지 A가 적합한 경우

- 팀 규모가 작고 빠른 구현이 우선인 경우
- Order 도메인의 복잡도를 높이고 싶지 않은 경우
- 결제 타입이 고정되어 있고 확장 가능성이 낮은 경우

### 5.2. 선택지 B 가 적합한 경우

"Payment는 Order만 알아야 한다"는 원칙이 다음 이유로 타당합니다:

1. **Payment의 책임 명확화**
   - Payment는 "돈을 받고 기록한다"가 본질
   - 왜 돈을 받는지(펀딩/구독/일반구매)는 Payment의 관심사가 아님

2. **Order의 자연스러운 역할**
   - Order는 "거래의 컨텍스트"를 관리하는 도메인
   - 어떤 상품/서비스에 대한 결제인지 아는 것은 Order의 책임

3. **확장성**
   - 새로운 비즈니스 타입 추가 시 Payment 수정 불필요
   - Order에서만 분기 로직 추가

4. **마이크로서비스 전환 대비**
   - Payment가 독립 서비스로 분리되어도 인터페이스 변경 없음
   - Order가 BFF(Backend for Frontend) 역할 수행

### 5.3. 선택지 C가 적합한 경우

- 이벤트를 최대한 범용적으로 유지하고 싶은 경우
- Funding 도메인이 Order에 대한 참조를 이미 가지고 있는 경우

---

## 6. 결론

| 항목 | 결정 |
|------|------|
| **추천 선택지** | **B. Order 중개** |
| **핵심 근거** | 도메인 경계 준수, 확장성, Payment 단순성 |
| **트레이드오프** | Order 복잡도 증가 (수용 가능) |

### 6.1. 선택지 B 채택 시 변경 사항

1. `PaymentSucceededForFundingEvent` → 삭제
2. `PaymentCancelledForFundingEvent` → 삭제
3. Order 도메인에 `PaymentSucceededForOrderEvent` 핸들러 추가
4. Order 도메인에 `OrderFundingCompletedEvent` 정의 및 발행

### 6.2. 최종 이벤트 구조

```
Payment 발행 이벤트:
├── PaymentSucceededForOrderEvent  (Order 전용)
├── PaymentFailedForOrderEvent     (Order 전용)
├── PaymentCancelledForOrderEvent  (Order 전용)
├── PaymentWalletDebitRequestEvent (Wallet 전용)
└── PaymentWalletCreditRequestEvent (Wallet 전용)

Order 발행 이벤트 (Payment 결과 수신 후):
├── OrderFundingCompletedEvent     (Funding 전용)
├── OrderFundingCancelledEvent     (Funding 전용)
└── (향후) OrderSubscriptionCompletedEvent 등
```

---

## 7. 논의 포인트

팀 논의 시 다음 질문을 검토해주세요:

1. **Order 복잡도 증가가 수용 가능한가?**
   - Order에 이벤트 핸들러 및 분기 로직 추가 필요

2. **이벤트 hop 증가가 문제인가?**
   - Payment → Order → Funding (2 hop)
   - 동기 처리 시 latency 증가 (미미)

3. **현재 Funding이 Order를 어떻게 참조하는가?**
   - 이미 `orderId`를 가지고 있다면 선택지 C도 고려 가능

4. **향후 결제 타입 확장 계획이 있는가?**
   - 구독, 멤버십 등 → 선택지 B 유리
   - 펀딩만 있음 → 선택지 A도 무방