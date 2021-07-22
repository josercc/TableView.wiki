# AutomaticDimensionCell

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

自动计算高度协议

``` swift
public protocol AutomaticDimensionCell: UITableViewCell 
```

</dd>
</dl>

## Inheritance

`UITableViewCell`

## Default Implementations

### `ad`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
var ad:AutomaticDimension 
```

</dd>
</dl>

### `needReloadHeight()`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

需要进行刷新高度 只是计算高度 等待下次掉用`heightForRow`

``` swift
func needReloadHeight() 
```

</dd>
</dl>

### `reloadHeight(completionHandle:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

立即进行刷新 执行`performBatchUpdates`

``` swift
func reloadHeight(completionHandle:@escaping AutomaticDimension.ReloadCellHeightCompletion) 
```

</dd>
</dl>

### `setBottomViewConstraints(constraints:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置底部视图的约束

``` swift
func setBottomViewConstraints(constraints:AutomaticDimension.Constraints) 
```

#### Parameters

  - constraints: 约束条件

</dd>
</dl>
