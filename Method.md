# GestureLockView方法说明

> 相关属性修改的方法略过，具体请参看 [Github Wiki Attr](https://github.com/sinawangnan7/GestureLockView/wiki/Attr)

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