### 요약 (Summary)

- CoordinatorLayout.Behavior 기반의 스크롤에 따라서 x, y, scale, alpha 값을 처리 할수 있는 클래스 입니다.

### 지원하는 기능 (Supported Features)

- Scale 단, 초기값은 고정으로 되어 있어야 합니다.
    - Attribute
        
        behaviorEndWidth (format: dimension)
        
        behaviorEndHeight (format: dimension)
        
- TranslationX, TransloactionY
    - Attribute
        
        behaviorEndX (format: string)
        
        - {s or e}, {value} Start or End 기준으로 Child View를 마지막에 위치 하고 싶은  X 좌표
        
        behaviorEndY (format: string)
        
        - {s or e}, {value} Start or End 기준으로 Child View를 마지막에 위치 하고 싶은 Y 좌표
- Alpha
    - Attribute
        
        behaviorEndAlpha (format: float)
        
        - End Alpha

### 사용법 (How To)

- xml 상에서 속성 값을 셋팅 합니다.
- 유의사항
    - Attribute
        
        behaviorDependId (format: LayoutId)
        
        - 스크롤을 감지할 타겟 레이아웃 아이디 값

```kotlin
<androidx.cardview.widget.CardView
    android:layout_width="80dp"
    android:layout_height="80dp"
    app:layout_behavior="hmju.widget.behavior.TranslationBehavior"
    app:behaviorDependId="@id/abl_header"
    app:behaviorDependPin="50dp"
    app:behaviorEndX="e,10"
    app:behaviorEndY="14"
    app:behaviorEndWidth="30dp"
    android:layout_marginTop="30dp"
    android:layout_marginRight="10dp"
    app:behaviorEndHeight="30dp"
    android:layout_gravity="right|top"
    app:cardCornerRadius="40dp"
    app:cardElevation="5dp">

<ImageView
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:adjustViewBounds="true"
    android:scaleType="centerInside"
    android:src="@drawable/ic_launcher_foreground" />
</androidx.cardview.widget.CardView>
```

### 사용 캡처 화면
![TranslactionBehavior 캡처영상](https://user-images.githubusercontent.com/33802191/151972434-c07d0f76-cf4a-49d0-8333-6205ea4a227c.gif)