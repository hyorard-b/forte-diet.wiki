# API 함수 명세

firebase api를 용이하게 쓸 수 있도록 만든 함수를 명세하기 위한 페이지입니다. 함수 명세 표기 형식은 mdn을 참고하였습니다.

## 인증 관련 함수 

`src/api/auth.js`에서 import할 수 있습니다.

1. `handleSignInWithEmailAndPassword(email, password, closeDialog, signInAction)`

   로컬 로그인을 위한 redux-thunk 함수입니다. 로그인 다이얼로그가 submit 되었다면 이 함수를 dispatch합니다.

  - 매개변수
    - email: 로컬 로그인 다이얼로그에서 입력받은 이메일입니다.
    - password: 로컬 로그인 다이얼로그에서 입력받은 패스워드입니다.
    - closeDialog: 모달 창을 닫는 함수입니다. 모달 창을 보여주기 위한 상태값을 `false`로 만드는 로직이 있어야 합니다. 현재 세션에서 로그인을 완료한 후 로컬 로그인 모달 창을 닫기 위해 필요합니다.
    - signInAction: redux의 인증 상태를 변경하기 위한 액션 크리에이터 함수입니다. thunk 함수 내부에서 비동기 처리가 모두 끝난 후, 해당 액션을 dispatch 하기 위해 필요합니다.

  - 반환값
    
    null을 반환합니다.

  - 사용 예시)

    ```js
      dispatch(handleSignInWithEmailAndPassword(email, password, closeDialog, signInAction));
    ```