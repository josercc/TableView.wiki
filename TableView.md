# TableView

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

一个表格的数据源
可以快速搭建基于`UITableView`的列表或者复杂的UI界面，支持高度自动计算，自动缓存高度，便捷的高度刷新。

``` swift
public class TableView 
```

</dd>
</dl>

## Nested Type Aliases

### `AddGroupBlock`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

添加一个`Group`

``` swift
public typealias AddGroupBlock = (_ group:Group) -> Void
```

#### Parameters

  - group: 添加的分组

</dd>
</dl>

## Initializers

### `init(tableView:dataSource:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

初始化一个`UITableView`的数据源

``` swift
public init(tableView:UITableView,
                dataSource:TableView.DataSource? = nil) 
```

#### Parameters

  - tableView: 需要数据托管的`UITableView`
  - dataSource: 自定义数据源对象 默认为空，则为默认的代理实现

</dd>
</dl>

## Properties

### `groups`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

数据分组对应的数组

``` swift
public var groups:[Group] = []
```

</dd>
</dl>

### `tableView`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

弱引用`UITableView`对象

``` swift
public weak var tableView:UITableView?
```

</dd>
</dl>

## Methods

### `addGroup(_:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

添加一个数据源分组

``` swift
public func addGroup(_ block:AddGroupBlock) 
```

#### Parameters

  - block: 配置分组的`Group`

</dd>
</dl>

### `reloadData()`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置`UITableView`数据源代理并刷新

``` swift
public func reloadData() 
```

</dd>
</dl>

### `clearData()`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

清理之前添加的数据源 防止重复添加

``` swift
public func clearData() 
```

</dd>
</dl>
