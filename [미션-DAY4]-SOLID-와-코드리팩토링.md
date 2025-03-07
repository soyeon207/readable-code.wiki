## 미션 1
### 📄 미션내용
아래 코드와 설명을 보고, [섹션 3. 논리, 사고의 흐름]에서 이야기하는 내용을 중심으로 읽기 좋은 코드로 리팩토링해 봅시다.

```JAVA
public boolean validateOrder(Order order) {
    if (order.getItems().size() == 0) {
        log.info("주문 항목이 없습니다.");
        return false;
    } else {
        if (order.getTotalPrice() > 0) {
            if (!order.hasCustomerInfo()) {
                log.info("사용자 정보가 없습니다.");
                return false;
            } else {
                return true;
            }
        } else if (!(order.getTotalPrice() > 0)) {
            log.info("올바르지 않은 총 가격입니다.");
            return false;
        }
    }
    return true;
}
```

- 사용자가 생성한 '주문'이 유효한지를 검증하는 메서드. 
- Order는 주문 객체이고, 필요하다면 Order에 추가적인 메서드를 만들어도 된다. (Order 내부의 구현을 구체적으로 할 필요는 없다.)
- 필요하다면 메서드를 추출할 수 있다.

### 👩🏻‍💻 미션 수행

```java
public boolean validateOrder(Order order) {
    if (order.isEmptyOrder()) {
        showInfoLog("주문 항목이 없습니다.");
        return false;
    } 
    
    if (order.isNotHaveCustomerInfo()) {
        showInfoLog("사용자 정보가 없습니다.");
        return false;
    }
    
    if (order.isNotValidPrice()) {
        showInfoLog("올바르지 않은 총 가격입니다.");
        return false;
    }
    return true;
}

private void showInfoLog(String msg) {
    log.info(msg);
}
```

- Order 객체 내부에 isEmptyOrder, isNotHaveCustomerInfo, isNotValidPrice 메서드를 만들어서 Order 에 대한 행동을 Order 자체에서 제어할 수 있도록 구현
  - isEmptyOrder : 주문이 비었는지 아닌지 확인
  - isNotHaveCustomerInfo : 사용자 정보가 비었는지 확인
  - isNotValidPrice : 올바르지 않은 총 가격인지 확인

## 미션 2

### 📄 미션내용
SOLID에 대하여 자기만의 언어로 정리해 봅시다.

### 👩🏻‍💻 미션 수행
- **S (단일책임원칙)**
  - 각 객체가 하나의 명확한 관심사(책임)만을 가져야 한다
  - 책임을 발견해내는 것은 경험의 영역이기 때문에 객체를 설계할 때마다 현재 객체가 하나의 책임만 가지고 있는지 질문해야 한다
  - ex) MinesweeperGame -> Minesweeper 랑 GameApplication 으로 분리

- **O (개방-폐쇄원칙)**
  - 확장에는 개방되어 있고, 수정에는 폐쇄되어야 한다
  - 새로운 요구사항이 발생되었을 때에도 기존 코드를 직접 수정하지 않고, 확장할 수 있는 방식으로 설계해야 한다
  - ex) 결제 수단을 여러 개 추가해야 하는 경우

- **L (리스코프 치환 원칙)**
  - 상속구조에서 부모클래스를 자식클래스로 치환할 수 있어야 한다
  - 부모클래스에서 사용하는 기능을 자식클래스가 사용하지 않는다면 추가적인 코드 처리가 필요하게 되는데, 이런 경우 사이드 이펙트가 발생할 수 있다
  - ex) Animal 클래스에 fly 메서드가 있는데 Animal 을 상속받는 동물이 사자인 경우

- **I (인터페이스 분리 원칙)**
  - 인터페이스의 단위를 잘게 쪼개 클라이언트가 사용하지 않는 기능을 사용하지 않도록 해야 한다
  - 인터페이스에 클라이언트가 사용하지 않는 기능이 포함되어 있으면 사용하지 않는데 추가적인 코드 작업을 해야하고, 클라이언트 입장에서는 해당 메소드의 의미를 모르게 된다
  - ex) Animal 인터페이스에 fly() 랑 walk() 메서드가 있으면 Fly 인터페이스, Walk 인터페이스 로 분리

- **D (의존성 역전 원칙)**
  - 상위 수준 모듈은 하위 수준 모듈의 추상화에 의존해야 한다
  - 상위 수준 모듈이 하위 수준 모듈의 구체적인 코드를 알 필요가 없다. 추상화를 통해 어떤 기능을 제공하는지만 알려주고 내부적인 코드는 하위 수준 모듈들에서 작성할 수 있도록 해야 한다
  - 상위 수준 모듈인 음식점의 경우 하위 수준 모듈로 라면끓이는 법을 아는게 아니라 음식만드는 법이라는 추상화에 의존하면 여러 메뉴를 만들 수 있음

## 👾 출처
- 워밍업 클럽 3기
- 강의 : [Readable Code: 읽기 좋은 코드를 작성하는 사고법](https://www.inflearn.com/course/readable-code-%EC%9D%BD%EA%B8%B0%EC%A2%8B%EC%9D%80%EC%BD%94%EB%93%9C-%EC%9E%91%EC%84%B1%EC%82%AC%EA%B3%A0%EB%B2%95/dashboard)