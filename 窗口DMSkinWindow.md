## 1.默认标题栏的窗口
自带默认标题栏的窗，内容区域不会跟标题栏重叠。此样式多用于统一的系统标题样式。标题栏可以通过TitleContent和SystemContent设置元素。
![](https://raw.githubusercontent.com/944095635/DMSkin/master/Docs/Image/Title1.png)
```xml
//设置窗口样式
Style="{StaticResource DMSkinWindowStyle}"
//设置标题栏高度
CaptionHeight="50"
//设置标题栏背景色
CaptionBackground="{StaticResource ThemeColor}"
//标题栏左侧的内容为TitleContent
//标题栏右侧的内容为SystemContent（将放置在系统按钮区域）
```

## 2.无标题栏的窗口(用于自定义窗口)
内容区域会延申至标题栏区域，内容区域会跟标题栏重叠。一般用于特殊的标题栏效果。
![](https://raw.githubusercontent.com/944095635/DMSkin/master/Docs/Image/Title2.png)
```xml
//设置窗口样式
Style="{StaticResource DMSkinWindowNoTitleStyle}"
//设置标题栏高度
CaptionHeight="50"
//不要设置标题栏背景色
//内容区域应该和顶部设置距离
Margin="0,50,0,0"

//位于标题栏的元素,必须要添加以下属性才能被点击
WindowChrome.IsHitTestVisibleInChrome="True"
```