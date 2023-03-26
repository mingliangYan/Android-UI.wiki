Welcome to the Android-UI wiki!

# Android-UI是一款Android开发中常用的UI库，目前只包括手势键盘(GestureView)，后续会添加其他。

## 1、集成
## 2、GestureView
### 介绍
Gesture是一款手势识别视图，9个原型触碰区分别代表数字1~9，触碰动作结束时会以数字字符串的形式回调结果。
开发者可自定义识别成功和失败时图形颜色、间距、密码等。
**注意** 手势滑动区不可重复，即手势密码不可重复，如12369871，识别出来的结果将会去除重复数字1，即1236987
![GestureView演示](D:\WeChat\Data\WeChat Files\wxid_3n5iaq25rfrl22\FileStorage\Video\2023-03.gesture.mp4)
在资源文件添加GestureView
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

