# **CustomLayout**

### 요약 (Summary)

- 간단한 속성값으로 Corner, Border, Selected, Enable 처리 할 수 있는 ViewClass 입니다.   
(Custom View that can process Corner, Border, Selected, and Enable as attribute values.)

### 지원하는 기능 (Supported Features)

- Default State (기본 속성값)
    - Attribute
        
        layoutDefState (format: boolean)
        
- Round Corner
    - Attribute
        
        layoutCorner (format: dimension)
        
- Border (비 / 활성화 or 비 / 선택된 상태에 따른 Border 처리)
    - Attribute
        
        layoutBorder (format: dimension)
        
        layoutBorderColor (format: color)
        
        layoutDisableBorder (format: dimension)
        
        layoutDisableBorderColor (format: color)
        
- Background Color ( 비 / 활성화 or 비 / 선택된 상태에 따른 Background Color 처리
    - Attribute
        
        layoutBgColor (format: color)
        
        layoutDisableBgColor (format: color)
        

### 사용법 (How To)

- xml 상에서 속성 값을 셋팅 합니다.

```kotlin
<hmju.widget.view.CustomLayout
    android:layout_width="match_parent"
    android:layout_height="200dp"
    android:layout_margin="15dp"
    app:layoutBgColor="@color/purple_700"
    app:layoutCorner="20dp">

    <androidx.appcompat.widget.AppCompatImageView
        android:id="@+id/imgThumb"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scaleType="centerCrop" />

</hmju.widget.view.CustomLayout>
```

### 사용 캡처 화면
![캡처이미지](https://user-images.githubusercontent.com/33802191/128981833-26fdf4a3-fb58-4f2c-b028-f9b0f392af54.jpg)