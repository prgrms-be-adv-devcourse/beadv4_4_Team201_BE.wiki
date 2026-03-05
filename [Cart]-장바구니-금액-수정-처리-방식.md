## 설계 배경
장바구니 아이템의 금액 수정 시 다음과 같은 검증이 필요
- TargetType 검증 (이 부분은 장바구니 추가 시에만 해당됨)
- WishlistItem 상태 검증
- Product 상태 및 재고 검증
- 상품 가격 초과 검증
- 펀딩 잔여 금액 검증

해당 검증은 **장바구니 추가 시에도 동일하게 필요한 로직**이므로 별도의 수정 로직을 만들 경우 검증 로직이 중복될 가능성이 있습니다.

---
## 해결 방법
금액 수정 시, 기존 장바구니 추가 로직을 재사용하도록 설계
장바구니에서는 아이템 존재 여부에 따라 다음과 같이 처리
```java
public CartItemAddResult addItem(TargetType targetType, Long targetId, Money amount) {
        // 금액 검증은 CartItem이 함
        CartItemKey key = new CartItemKey(targetType, targetId);

        if (items.containsKey(key)) {
            items.get(key).updateAmount(amount);
            return CartItemAddResult.UPDATED;
        } else {
            items.put(key, CartItem.create(this.getId(), targetType, targetId, amount));
            return CartItemAddResult.ADDED;
        }
    }
```
- 아이템이 있으면 **금액 업데이트**
- 아이템이 없으면 **추가**

---
## 전체 흐름
```
PATCH /items (금액 수정)
   ↓
upsertCartItems()
   ↓
validateFundingTarget()
validateCartItemAddable()
   ↓
cart.addItem()
   ↓
있으면 updateAmount
없으면 add
```
---
## 장점
**1. 검증 로직 중복 제거**
장바구니 추가와 금액 수정에서 동일한 검증 로직을 재사용

**2. 비즈니스 규칙 일관성 유지**
상품 가격 초과 및 펀딩 잔여 금액 검증이 추가/수정 모두 동일하게 적용됨

**3. 도메인 책임 분리**
- Service: 외부 도메인 조회 및 비즈니스 검증
- Cart : 아이템 추가 / 수정 상태 변경
- CartItem : 금액 유효성 보장