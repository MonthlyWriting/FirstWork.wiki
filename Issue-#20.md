### Fragment Refresh

Main Fragment 내에 Viewpager를 생성하면서 viewpager의 3개의 fragment를 추가하였다. 3개의 fragments는 모두 같은 fragment를 재활용하여 사용한 것으로, viewpager를 swipe 할 때는 각각의 viewpager 내 fragment들이 pause와 resume을 거치는 것을 확인하였다.

그런데 그 상태에서 main fragment에서 navigate 할 경우 viewpager 내 fragment 어느 하나도 pause되지 않지만 main fragment 자체는 pause 된다. navigation에 등록된, viewpager의 parentfragment만 생명주기를 타는 것 같다.

새로운 정보 저장 후 addfragment에서 mainfragment로 navigateup 될 때 viewpager 내 fragment 한테 변경된 정보를 전달해야하는데, 이걸 add fragment에서 직접 viewpager 내 fragment의 viewmodel의 값을 변경하는 것도 까다롭고, viewpager fragment의 생명 주기 변화가 있는 것도 아니므로, 결국 mainfragment에서 viewpager를 refresh하는 방법으로 해결했다. -> 추후 좋은 방법을 계속 찾을 것

### 