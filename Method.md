# GestureLockView方法说明

> 相关属性修改的方法略过，具体请参看 [Github Wiki Attr](https://github.com/sinawangnan7/GestureLockView/wiki/Attr)

| 方法名 | 作用 | 补充说明 |
| :-----: |:---:|:-------:|
| getRadius() | 获取半径值 | GestureLockView执行完onSizeChanged(w, h, oldw, oldh)方法后mRadius才有值 |
| showErrorStatus() | 显示错误状态 | 设置后会一直显示错误状态 |
| showErrorStatus(long millisecond) | 显示错误状态 | 显示错误状态millisecond毫秒后还原至初始状态 |
| clearView() | 清理视图 | 清理视图至初始状态 |
| setGestureLockListener(OnGestureLockListener listener) | 设置手势监听器|  |
| setPainter(Painter painter)  | 设置绘制者 | 自定义绘制时使用该方法 |

```
// 从XML视图中获取GestureLockView 
mGestureLockView = (GestureLockView) findViewById(R.id.glv);

// 设置手势解锁监听器
mGestureLockView.setGestureLockListener(new OnGestureLockListener() {

    /**
     * 监听视图解锁开始（手指按下）
     */
    @Override
    public void onStarted() {

    }

    /**
     * 图案解锁内容改变
     *
     * @param progress 解锁进度（数字字符串）
     */
    @Override
    public void onProgress(String progress) {
        
    }

    /**
     * 图案解锁完成
     *
     * @param result 解锁结果（数字字符串）
     */
    @Override
    public void onComplete(String result) {

    }
});
```