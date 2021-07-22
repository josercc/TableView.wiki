# AutomaticDimension

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

自动计算高度对象 主要集中处理关联对象内容

``` swift
public class AutomaticDimension 
```

</dd>
</dl>

## Nested Type Aliases

### `ReloadCellHeightCompletion`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

立即刷新`Cell`高度完毕闭包

``` swift
public typealias ReloadCellHeightCompletion = (_ isCompletion:Bool) -> Void
```

#### Parameters

  - isCompletion: 是否刷新完毕

</dd>
</dl>

## Properties

### `view`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

布局对应的底部视图
如果想做到自动计算高度 则需要`UITableView`所有的`UIView`基于`view`进行布局。不能和`UITableView`的`ContentView.bottom`设置约束
一是如果和`UITableViewCell.contentView.bottom`产生约束，那么就会有约束冲突的出现，对于计算真正的高度不准确，产生`BUG`出现

``` swift
public lazy var view:UIView 
```

</dd>
</dl>
