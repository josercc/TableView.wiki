# AutomaticDimensionCell

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

自动计算高度协议
如果想让`UITableViewCell`支持自动计算高度，则需要实现`AutomaticDimensionCell`协议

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

实现自动计算高度关联内容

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

#### Parameters

  - completionHandle: 刷新完毕的回掉

</dd>
</dl>

### `setBottomViewConstraints(constraints:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置底部视图的约束 初始化和更新`self.ad.view`约束

``` swift
func setBottomViewConstraints(constraints:AutomaticDimension.Constraints) 
```

#### Parameters

  - constraints: 约束条件

</dd>
</dl>
