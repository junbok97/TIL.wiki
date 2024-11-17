모듈화시 각 모듈에서 사용하는 ThirdParty Library들의 효율적인 관리를 위해 ThirdPartyKit이라는 모듈로 분리하여 사용하였다.

![스크린샷 2024-11-17 오후 3.15.12.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/fb1e9a49-a588-4243-9ae5-bd4645674752/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.15.12.png)

![스크린샷 2024-11-17 오후 3.14.49.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/68b5d56a-63fb-48e3-909f-2e4aea5b04e6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.14.49.png)

![스크린샷 2024-11-17 오후 3.15.57.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/91dd158c-c5d6-4778-90b6-1de93fa40154/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.15.57.png)

App 테스트를 위해 Configurations를 각각 다르게 줘고 Scheme를 각각 설정하였다.

Dev, QA, Release Scheme이다

![스크린샷 2024-11-17 오후 3.16.59.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/7e43f158-59ec-49a0-ae12-680fa99747e8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.16.59.png)

![스크린샷 2024-11-17 오후 3.18.07.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/8205495d-6711-45a0-9ef5-cb3ddd0375d1/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.18.07.png)

![스크린샷 2024-11-17 오후 3.18.13.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/b779ebe6-93b9-489c-8f94-f7989505d297/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.18.13.png)

![스크린샷 2024-11-17 오후 3.18.10.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/e549d0b4-08ec-423d-aea6-8c54b415ffb1/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.18.10.png)

App-Release 스키마와 App-Dev 스키마는 정상적으로 실행되는데 App-QA 스키마는 아래와 같은 에러가 발생한다.

```swift
Framework 'ThirdPartyKit' not found
Linker command failed with exit code 1 (use -v to see invocation)
```

~/DerivedData/프로젝트이름/Build/Products의 폴더를 들어가 각각의 폴더를 확인해보면 

QA에만 ThirdPartyKit.framework만 포함되어 있지 않고 있다.

하지만 ThirdPartyKit에 추가한 라이브러리들(SnapKit)은 다 포함되어있다

![스크린샷 2024-11-17 오후 3.21.28.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/ad5f73be-206f-46f6-9d44-e41f96390194/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.21.28.png)

![스크린샷 2024-11-17 오후 3.20.33.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/4a0c167b-57a4-4f38-bbf8-3eca08f9df3d/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.20.33.png)

![스크린샷 2024-11-17 오후 3.20.27.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/6c9ab395-b835-4a5d-a861-23eb3baf53ce/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.20.27.png)

![스크린샷 2024-11-17 오후 3.20.30.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/a00aa11a-2e0c-4bc9-b8e0-50794d13e16c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.20.30.png)

ThirdPartyKit.framework가 포함되지 않는 이유는 ThirdPartyKit의 Configurations와 App의 Configurations가 일치하지 않기 때문이다.

![스크린샷 2024-11-17 오후 3.23.45.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/3dcfb034-1342-4b90-a597-fa32b0897a6b/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.23.45.png)

ThirdPartyKit의 Configurations에 QA를 추가해준뒤 실행하면 성공적으로 실행된다.

![스크린샷 2024-11-17 오후 3.25.22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/d9f05421-5ac8-4669-93a8-6c1fce5c47a8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.25.22.png)

![스크린샷 2024-11-17 오후 3.26.22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/b80afe36-dedf-403b-99bd-c5205b9a040d/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.26.22.png)

![스크린샷 2024-11-17 오후 3.25.41.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/8b78aec1-9f71-4c40-adfe-99fab5740b42/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.25.41.png)

당연하게도 Configurations의 Name은 일치해야 하고

![스크린샷 2024-11-17 오후 3.27.16.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/24d334be-710d-4ef8-9667-ec27e5daf106/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.27.16.png)

App에 Configurations을 추가할 경우 참조하고 있는 모든 framework의 Configurations를 App과 맞춰줘야 한다.

![스크린샷 2024-11-17 오후 3.28.33.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/2383d9aa-747b-4506-89d5-27d8f52814bc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.28.33.png)

![스크린샷 2024-11-17 오후 3.29.13.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/9aef4dfb-d5a2-4e9d-b97c-1d3241437763/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.29.13.png)

![스크린샷 2024-11-17 오후 3.30.21.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/74c4dfc6-3412-4c3a-98de-4625e183ef0f/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.30.21.png)