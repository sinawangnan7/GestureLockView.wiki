# 1.0.1版本更新说明

添加**手势解锁缩略图View**,效果如下：

![thumbnail.gif](https://github.com/sinawangnan7/GestureLockView/blob/master/gif/thumbnail.gif)

**使用事例：**

```
    <com.wangnan.library.GestureLockThumbnailView
        android:id="@+id/gltv"
        android:layout_width="60dp"
        android:layout_height="60dp"
        app:thumbnail_ratio="0.6"
        app:thumbnail_color="#cccccc"/>
```

**自定义属性说明：**

| attr属性 | 含义 | XML配置 | Java代码 |
| :-----: |:---:|:-------:| :-----: |
| thumbnail_ratio | 缩略图圆点半径比例 | app:thumbnail_ratio | `setRadiusRatio(float radiusRatio)` |
| thumbnail_color | 缩略图默认颜色（起始颜色） | app:thumbnail_color | `setNormalColor(@ColorInt int normalColor)` |

> 注1：thumbnail_ratio的取值范围[0,1]，不设置默认0.6F,该属性会影响圆点的大小。
>
> 注2：thumbnail_color为缩略图起始颜色,不设置默认使用Color.GRAY（灰色）。

**使用方法说明：**

| 方法名 | 作用 |
| :-----: |:---:|
| setThumbnailView(String number, @ColorInt int color) | 设置缩略图样式 |

> 注1：number为数字序列（0~9位数字字符串，不满足条件该方法无效）
>
> 注2：color为圆点的颜色值。
>
> 注3：完整使用案例请参看 [AliPayGestureLockActivity](https://github.com/sinawangnan7/GestureLockView/blob/master/app/src/main/java/com/wangnan/gesturelockview/activity/AliPayGestureLockActivity.java)