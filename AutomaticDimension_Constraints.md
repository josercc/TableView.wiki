# AutomaticDimension.Constraints

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置自动计算高度底部视图的约束条件

``` swift
struct Constraints 
```

</dd>
</dl>

## Initializers

### `init(topView:top:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

初始化约束条件

``` swift
public init(topView: UIView, top: CGFloat) 
```

#### Parameters

  - topView: `self.ad.view`约束的`top view`视图
  - top: `self.ad.view`距离`top view`的距离

</dd>
</dl>

## Properties

### `topView`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

约束的顶部视图

``` swift
public let topView:UIView
```

</dd>
</dl>

### `top`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

约束和`topView`的间距

``` swift
public let top:CGFloat
```

</dd>
</dl>
