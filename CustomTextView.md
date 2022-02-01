# CustomTextView

### 요약 (Summary)

- 간단한 속성값으로 Corner, Border, Selected, Enable 처리 할 수 있는 ViewClass 입니다.

### 지원하는 기능 (Supported Features)

- Default State (기본 속성값)
    - Attribute
        
        textViewDefState (format: boolean)
        
- Text Color ( 비 / 활성화 or 비 / 선택된 상태에 따른 Text Color 처리 )
    - Attribute
        
        textViewTxtColor (format: color)
        
        textViewDisableTxtColor (format: color)
        
- Round Corner
    - Attribute
        
        textViewCorner (format: dimension)
        
- Border (비 / 활성화 or 비 / 선택된 상태에 따른 Border 처리)
    - Attribute
        
        textViewBorder (format: dimension)
        
        textViewBorderColor (format: color)
        
        textViewDisableBorder (format: dimension)
        
        textViewDisableBorderColor (format: color)
        
- Background Color ( 비 / 활성화 or 비 / 선택된 상태에 따른 Background Color 처리
    - Attribute
        
        textViewBgColor (format: color)
        
        textViewDisableBgColor (format: color)
        

### 사용법 (How To)

- xml 상에서 속성 값을 셋팅 합니다.

```kotlin
<hmju.widget.view.CustomTextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:padding="15dp"
    android:text="텍스트!"
    app:textViewBgColor="#673AB7"
    app:textViewCorner="5dp"
    app:textViewTxtColor="#FFFFFF" />
```

### 사용 캡처 화면
![캡처 이미지](https://user-images.githubusercontent.com/33802191/128981833-26fdf4a3-fb58-4f2c-b028-f9b0f392af54.jpg)