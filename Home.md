Welcome to the Android-UI wiki!

# Android-UI是一款Android开发中常用的UI库，目前只包括手势键盘(GestureView)，后续会添加其他。

## 1、集成
## 2、使用
### 在资源文件添加GestureView
    <com.yml.ui.widget.gesture.GestureView
        android:id="@+id/gv"
        android:layout_width="match_parent"
        android:layout_height="500dp"
        android:padding="20dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:default_color="@android:color/black"
        app:selected_color="@android:color/holo_green_light"
        app:error_color="@android:color/holo_orange_light"
        app:password="12369"
        app:space="40dp"
        app:checkout_time="2000"
        tools:ignore="MissingConstraints" />
### 添加识别结果回调
        gestureView.setResultListener(new OnResultListener() {
            @Override
            public void onError(String result) {
                Toast.makeText(MainActivity.this, "input error: " + result, Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onSuccess(String result) {
                Toast.makeText(MainActivity.this, "input success: " + result, Toast.LENGTH_SHORT).show();
            }
        });

