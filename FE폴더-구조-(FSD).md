- FSD를 기반으로 `app > widgets > pages > features > shared` 순으로 참초할 수 있는 계층을 나누었습니다.
  (왼쪽에서 오른쪽은 참조가능하나, 오른쪽에서 왼쪽은 참조가 불가합니다.)

  - **app** : 어디에도 재사용되지 않습니다. 주로 앱 설정과 관련된 파일입니다. (ex. Router)
  - **widgets** : 특정 feature기능들의 조합으로 만들어진 components가 위치합니다. (ex. Header)
  - **pages** : 화면단위로 나눈 컴포넌트입니다.
  - **features** : 도메인 단위로 나눈 컴포넌트입니다. (@가 붙은 Segment폴더는 DB와 관련되지 않습니다.)
  - **shared** : 어디에도 종속되지 않는 컴포넌트로, 재사용성이 가장 높습니다.


  ```
  📦src
  ┣ 📂app
  ┃ ┣ 📂Common
  ┃ ┣ 📂providers
  ┃ ┣ 📂routers
  ┃ ┣ 📜App.tsx
  ┃ ┣ 📜index.css
  ┃ ┗ 📜main.tsx
  ┣ 📂features
  ┃ ┣ 📂@auth
  ┃ ┣ 📂@portOne
  ┃ ┣ 📂@storage
  ┃ ┣ 📂cart
  ┃ ┣ 📂category
  ┃ ┣ 📂order
  ┃ ┣ 📂order_detail
  ┃ ┣ 📂pay_history
  ┃ ┣ 📂product
  ┃ ┣ 📂product_image
  ┃ ┣ 📂refund_history
  ┃ ┗ 📂user
  ┣ 📂pages
  ┃ ┣ 📂CartPage
  ┃ ┣ 📂DashBoardPage
  ┃ ┣ 📂DashboardOrderDetailPage
  ┃ ┣ 📂DashboardOrderPage
  ┃ ┣ 📂DashboardProductDetailPage
  ┃ ┣ 📂DashboardProductEditPage
  ┃ ┣ 📂DashboardProductNewPage
  ┃ ┣ 📂DashboardProductPage
  ┃ ┣ 📂HomePage
  ┃ ┣ 📂MyOrderDetailPage
  ┃ ┣ 📂MyOrderPage
  ┃ ┣ 📂MyPage
  ┃ ┣ 📂OrderPage
  ┃ ┣ 📂OrderRedirectPage
  ┃ ┣ 📂ProductDetailPage
  ┃ ┣ 📂ProductPage
  ┃ ┣ 📂SignInPage
  ┃ ┣ 📂SignupOAuthPage
  ┃ ┣ 📂SignupPage
  ┃ ┗ 📜Helmets.tsx
  ┣ 📂shared
  ┃ ┣ 📂assets
  ┃ ┣ 📂components
  ┃ ┣ 📂config
  ┃ ┣ 📂consts
  ┃ ┣ 📂hooks
  ┃ ┣ 📂lib
  ┃ ┗ 📂types
  ┣ 📂widgets
  ```