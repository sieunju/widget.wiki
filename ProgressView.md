# ProgressView

### 요약 (Summary)

- SurfaceView 기반으로 만든 LineProgressBar 입니다.

### 지원하는 기능 (Supported Features)

- Linear Type (Horizontal, Vertical)
    - Attribute
        
        progressType (horizontal, vertical)
        
- Background Color
    - Attribute
        
        progressBgColor (format: color)
        
- Background Corner Raidus
    - Attribute
        
        progressRadius (format: dimension)
        
- Progress Color Gradient (Start, Center, End)
    - Attribute
        
        progressStartColor (format: color)
        
        progressCenterColor (format: color)
        
        progressEndColor (format: color)
        
- Progress Color Gradient Location XY
    - Attribute
        
        progressCenterXY (format: float)
        
- Progress Max Value
    - Attribute
        
        progressMax (format: integer)
        
- Progress Start Default Value
    - Attribute
        
        progressMin (format: integer)
        

### 사용법 (How To)

- xml 상에서 속성 값을 셋팅 합니다.

```kotlin
<hmju.widget.progress.ProgressView
    android:id="@+id/progressView"
    android:layout_width="match_parent"
    android:layout_height="30dp"
    app:progressBgColor="@color/white"
    android:layout_marginLeft="20dp"
    android:layout_marginRight="20dp"
    app:progressRadius="15dp"
    app:progressEndColor="#29359C"
    app:progressMax="100"
    app:progressStartColor="#29359C"
    app:progressType="horizontal" />
```

### Public 함수 설명

- currentProgress
    - 입력한 수치에 따라 진행률을 표시하는 함수
- incrementProgressBy
    - Function Parameter
        - diff
    - 현재 진행률 (currentProgress) += diff 한 값을 표시하는 함수

### 사용 캡처 화면

![이미지](https://user-images.githubusercontent.com/33802191/151901366-d7b7fba2-3d36-472c-8728-f76224bb37cb.gif)