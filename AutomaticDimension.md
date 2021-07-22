# AutomaticDimension

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

自动计算高度对象

``` swift
public class AutomaticDimension 
```

</dd>
</dl>

## Nested Type Aliases

### `NeedReloadCellHeightHandle`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

需要刷新高度

``` swift
public typealias NeedReloadCellHeightHandle = () -> Void
```

</dd>
</dl>

### `ReloadCellHeightCompletion`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

刷新`Cell`高度完毕

``` swift
public typealias ReloadCellHeightCompletion = (_ isCompletion:Bool) -> Void
```

#### Parameters

  - isCompletion: 是否刷新完毕

</dd>
</dl>

### `ReloadCellHeightHandle`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

立即执行刷新高度操作

``` swift
public typealias ReloadCellHeightHandle = (_ completionHandle:@escaping ReloadCellHeightCompletion) -> Void
```

</dd>
</dl>

## Properties

### `view`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

布局对应的底部视图

``` swift
public lazy var view:UIView 
```

</dd>
</dl>
