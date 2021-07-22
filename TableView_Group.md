# TableView.Group

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public class Group 
```

</dd>
</dl>

## Nested Type Aliases

### `AddCellBlock`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public typealias AddCellBlock = (_ cell:Cell) -> Void
```

</dd>
</dl>

### `AddHeaderFooterBlock`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public typealias AddHeaderFooterBlock = (_ headerFooter:HeaderFooter) -> Void
```

</dd>
</dl>

## Properties

### `tableView`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

弱引用数据源托管的`UITableView`

``` swift
public weak var tableView:UITableView?
```

</dd>
</dl>

### `cellls`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

分组对应添加的`Cell`

``` swift
public var cellls:[Cell] = []
```

</dd>
</dl>

### `header`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

`UITableView`对应`Header`的配置

``` swift
public var header:HeaderFooter?
```

</dd>
</dl>

### `footer`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

`UITableView`对应的`Footer`的配置

``` swift
public var footer:HeaderFooter?
```

</dd>
</dl>

## Methods

### `addCell(_:_:identifier:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

添加一个或者一组的`Cell`

``` swift
public func addCell<C:UITableViewCell>(_ type:C.Type,
                                               _ block:AddCellBlock,
                                               identifier:String = "\(C.self)") 
```

#### Parameters

  - type: 对应`UITableViewCell`或者子类的类型
  - block: 配置`Cell`

</dd>
</dl>

### `addHeader(_:_:identifier:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

添加一个`Header`

``` swift
public func addHeader<HF:UITableViewHeaderFooterView>(_ type:HF.Type,
                                                             _ block:AddHeaderFooterBlock,
                                                             identifier:String = "\(HF.self)") 
```

#### Parameters

  - type: 对应`UITableViewHeaderFooterView`或者子类的类型
  - block: 配置`HeaderFooter`

</dd>
</dl>

### `addFooter(_:_:identifier:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

添加一个`Footer`

``` swift
public func addFooter<HF:UITableViewHeaderFooterView>(_ type:HF.Type,
                                                             _ block:AddHeaderFooterBlock,
                                                             identifier:String = "\(HF.self)") 
```

#### Parameters

  - type: `UITableViewHeaderFooterView`或者子类类型
  - block: 配置`HeaderFooter`

</dd>
</dl>

### `cellCount()`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

获取对应分组下面`UITableViewCell`个数

``` swift
public func cellCount() -> Int 
```

#### Returns

`UITableViewCell`个数

</dd>
</dl>

### `cellIndex(indexPath:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

获取`IndexPath`对应`Cell`和在`Cell`的索引

``` swift
public func cellIndex(indexPath:IndexPath) -> (Cell,Int)? 
```

#### Parameters

  - indexPath: 当前的`IndexPath`

#### Returns

对应`Cell`数据源和`Cell`对应的索引的元组

</dd>
</dl>
