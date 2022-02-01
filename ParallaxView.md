# ParallaxView

### 요약 (Summary)

- RecyclerView에서 스크롤시 점점 펼쳐지는 RecyclerView.ViewHolder 를 구현을 간단히 할 수 있습니다.

### 지원하는 기능 (Supported Features)

- 펼쳐지는 범위값 조정 (고정값 or 디바이스 비율)
    - Attribute
        
        parallaxStartDp (format: dimension) 디바이스 하단 기준 시작점
        
        parallaxEndDp (format: dimension) 디바이스 상단 기준 종료점
        
        parallaxStartPer (format: integer) 디바이스  하단 기준 % 지점
        
        parallaxEndPer (format: integer) 디바이스 하단 기준 % 지점
        
- 펼처지는 최소 높이 or 최대 높이
    - Attribute
        
         parallaxMinHeight(format: dimension)
        
        parallaxMaxHeight (format: dimension)
        

### Public 함수 설명

- setListener
    - Function Parameter
        - percent (0.0F ~ 1.0F)
    - 디바이스 하단 기준으로 % 값을 콜백해주는 setListener 처리 함수 입니다.

### 사용법 (How To)

- xml 상에서 속성 값을 셋팅 합니다.

```kotlin
<hmju.widget.view.ParallaxView 
		xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:parallaxEndPer="50"
    app:parallaxMaxHeight="200dp"
    app:parallaxMinHeight="50dp"
    app:parallaxStartPer="20">
    ...

</hmju.widget.view.ParallaxView>
```

### 사용 캡처 화면
![ParallaxView](https://user-images.githubusercontent.com/33802191/151982959-9f6c379a-08f4-44c9-aa9e-2aafeef0a497.gif)