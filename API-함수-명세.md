# API 함수 명세

firebase api를 용이하게 쓸 수 있도록 만든 함수를 명세하기 위한 페이지입니다. 함수 명세 표기 형식은 mdn을 참고하였습니다.

## 인증 관련 함수 

firebase의 authentication api 관련 함수들입니다. `src/api/auth.js`에서 import할 수 있습니다.

1. `handleSignInWithEmailAndPassword(email, password, signInAction)`

   로컬 로그인을 위한 redux-thunk 함수입니다. 로그인 다이얼로그가 submit 되었다면 이 함수를 dispatch합니다.

  - 매개변수
    - email: 로컬 로그인 다이얼로그에서 입력받은 이메일입니다.
    - password: 로컬 로그인 다이얼로그에서 입력받은 패스워드입니다.
    - signInAction: redux의 인증 상태를 변경하기 위한 액션 크리에이터 함수입니다. thunk 함수 내부에서 비동기 처리가 모두 끝난 후, 해당 액션을 dispatch 하기 위해 필요합니다.

  - 반환값
    
    로그인에 성공할 시 `true`를, 실패할 시 에러 객체를 리턴합니다.

  - 사용 예시

    ```js
      dispatch(handleSignInWithEmailAndPassword(email, password, signInAction));
    ```

---

2. `signUpWithEmailAndPassword(email, password, [,additionalData])`

   로컬 회원가입을 위한 비동기 함수입니다. 회원가입 다이얼로그가 submit 되었다면 이 함수를 호출합니다. firestore에 해당 정보로 새로운 user 문서를 생성합니다.

  - 매개변수
    - email: 로컬 회원가입 다이얼로그에서 입력받은 이메일입니다.
    - password: 로컬 회원가입 다이얼로그에서 입력받은 패스워드입니다.
    - additionalData(optional): 추가 정보를 가지고 있는 객체입니다. 로컬 회원가입 다이얼로그에서 입력받은 키, 몸무게, 성별 등을 가지고 있습니다.

  - 반환값
    
    회원가입에 성공할 시 `true`를, 실패할 시 에러 객체를 리턴합니다.

  - 사용 예시

    ```js
      handleSignInWithEmailAndPassword(email, password, {weight, height, gender, ...});
    ```

---

3. `handleSignOut(signOutAction())`

   로그아웃을 위한 redux-thunk 함수입니다. 매개변수로 로그아웃 액션 크리에이터 함수를 호출합니다. 현재 인증 인스턴스에 로그인된 유저를 로그아웃시키고, redux auth 상태로 가지고 있던 현재 유저 정보를 초기화합니다.

  - 매개변수
    - signOutAction() : 액션 크리에이터 함수가 호출되어 반환된 로그아웃 액션입니다. 액션 크리에이터 함수를 호출할 필요 없이, 로그아웃 액션을 주어도 상관 없습니다.

  - 반환값
    
    로그아웃에 성공할 시 `true`를, 실패할 시 에러 객체를 리턴합니다.

  - 사용 예시

    ```js
      dispatch(handleSignOut(signOutAction());
    ```

## firestore 관련 함수

firebase의 firestore api 관련 함수들입니다. `src/api/firestore.js`에서 import할 수 있습니다.

1. `PostMeal(currentUser, mealData)`

  끼니 포스팅을 위한 비동기 함수입니다. 포스팅 페이지에서 submit 시, 이 함수를 호출합니다. firestore에 해당 날짜 dietMenu의 meal 배열에 해당 데이터를 추가합니다.

  - 매개변수
    - currentUser: 현재 로그인된 유저의 정보를 담은 객체입니다. 유저의 `uid`를 추출하여 users 테이블에서 해당 유저의 document를 가져오기 위해 사용됩니다.
    - mealData: 끼니 포스팅 페이지에서 입력된 끼니 정보를 담은 객체입니다. 객체 안의 `date` 필드는 dietMenu를 식별하거나, 없을 시 새로운 dietMenu를 만드는 데 사용되므로 필수로 들어가야 합니다.

  - 반환값
    
    포스팅에 성공할 시 `true`를, 실패할 시 에러 객체를 리턴합니다.

  - 사용 예시

  ```js
    handlePostMeal(currentUser, { date: '210413', isPublic: true, calorie: 400, type:'lunch', ... });
  ```

