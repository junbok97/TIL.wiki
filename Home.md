Dynamic App Icon

특정기간이나 특정 조건에서 앱 아이콘을 바꾸고 싶을 때 앱 배포를 하지 않고 앱 아이콘을 바꾸는 방법


Assets 에 원하는 AppIcon(BIcon, CIcon, DIcon) 들을 추가
<img width="2032" alt="스크린샷 2025-04-19 오후 11 47 01" src="https://github.com/user-attachments/assets/cd46bdd6-2142-42ff-88c7-8616f4375838" />

Targets → Build Setting(All) →  Alternate App Icon Sets 에서 Assets에 추가한 AppIcon(BIcon, CIcon, DIcon) 들을 입력
<img width="2032" alt="스크린샷 2025-04-19 오후 11 47 22" src="https://github.com/user-attachments/assets/2fdf3797-7be2-4150-a761-44812742e465" />

`UIApplication.shared.setAlternateIconName 호출`

