### 1. css命名规范
#### 1.1 zIndex规范
```
在body级别的绝对定位元素，zIndex需要符合以下规范：
Modal的Mask：1000
KLModal： 1001
KLImagePreview：1500
Notify：2000
ToolTip: 2000
PopConfirm: 2000

非最外层的绝对定位尽量使用100以下的值；如kl-select、dropdown等
继承 Dropdown 的组件(KlSelect, KlMultiSelect, KlDatePicker, KlPager) zIndex 为 10
```

#### 1.2 命名规范
以NEC为准
1. 确定会不会造成样式污染问题；
2. 如果收到外部继承过来的css样式的影响，是否会错乱；如line-height等



### 2. 组件依赖
是否修改了被依赖的组件，如kl-check被kl-multi-select依赖, 需要检查是否影响kl-multi-select

