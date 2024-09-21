# DB ERD

<img src="https://github.com/Dolphin-PC/Commerce/blob/main/docs/DB.png?raw=true"/>

## 🤔 ERD 설계 시, 고민사항
### 1. 한개의 Product에 여러 Image저장
- 한 개의 상품에는 최대 5개까지 이미지 등록이 가능합니다.
- 이를 구현하기 위해서는, 2가지 방법이 존재합니다.
  - json형태로 `product_image`컬럼에 저장
  - product_image 테이블로 분리
- 저는 product_image 테이블로 저장하는 방법을 선택했습니다.
  - json형태로 저장하게 된다면, 1개의 이미지만 삭제하거나 등록할 때마다 컬럼의 전체데이터가 수정되어 다른 이미지URL까지 영향이 생깁니다.
  - json형태의 컬럼은 관계형 DB가 주는 **독립성의 장점**을 흐린다고 생각했습니다.


### 2. Order와 Order_detail의 분리
- 1번의 주문에는 여러 상품이 담길 수 있도록 구성하고 싶었습니다.
- 이를 관리하기 위해서는 부모가 되는 Order와 자식이 되는 Order_detail로, **1:다 관계**로 구성했습니다.

### 3. Pay_History와 Refund_Histort의 분리
- 결제 내역은 비즈니스적으로 중요한 데이터입니다. 
- 그렇기에 되도록 삭제/수정하는 것이 아닌 **원본 데이터를 유지하면서 새로 데이터를 추가하는 것**이 옳다고 생각했습니다.

