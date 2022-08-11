# CustomTextView

### 요약 (Summary)

- 간단한 속성값으로 Corner, Border, Selected, Enable 처리 할 수 있는 ViewClass 입니다.   
(CustomTextView that can process Corner, Border, Selected, and Enable as attribute values.)

### 지원하는 기능 (Supported Features)

|Attribute|Type|Description|
|---|---|---|
|textViewDefState|Boolean|Sets the default status value for the view.|
|textViewTxtColor|Color|Text color value when view is active|
|textViewDisableTxtColor|Color|Text color value when view is inactive|
|textViewBgColor|Color|Background Color when view is active|
|textViewBorder|Dimension|Background Border when view is active|
|textViewBorderColor|Color|Background Border Color when view is active|
|textViewCorner|Dimension|Background Corner Radius when view is active|
|textViewDisableBgColor|Color|Background Color when view is inactive|
|textViewDisableBorder|Dimension|Background Border when view is inactive|
|textViewDisableBorderColor|Color|Background Border Color when view is inactive|
|textViewDisableCorner|Dimension|Background Corner Radius when view is inactive|
|textViewTextStyle|Reference|TextStyle when view is active|
|textViewDisableTextStyle|Reference|TextStyle when view is inactive

### 유의 사항 (Notice)
- textViewTxtColor 와 textViewTextStyle 같이 사용할수 없습니다.
사용하더라도 textStyle 을 우선순위로 처리합니다.
(TextViewTxtColor and textViewTextStyle cannot be used together.
Use to treat textStyle as a priority.)

### 사용법 (How To)

- xml

```kotlin
        <hmju.widget.view.CustomTextView
            android:id="@+id/tvSample"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            android:gravity="center_vertical"
            android:paddingLeft="15dp"
            android:paddingRight="15dp"
            android:text="this is Sample TextView"
            app:textViewBgColor="#601F1F"
            app:textViewBorder="3dp"
            app:textViewBorderColor="#FFFFFF"
            app:textViewCorner="12dp"
            app:textViewDefState="true"
            app:textViewDisableBgColor="#FFC107"
            app:textViewDisableBorder="2dp"
            app:textViewDisableBorderColor="#00BCD4"
            app:textViewDisableCorner="25dp"
            app:textViewDisableTextStyle="@style/SampleText.Medium"
            app:textViewTextStyle="@style/SampleText.Bold" />

```

### Example screen
![Example screen](https://user-images.githubusercontent.com/33802191/184171065-ad19c4ac-957a-4fbd-90b9-622c6591fe50.png)