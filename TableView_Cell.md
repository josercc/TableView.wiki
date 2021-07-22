# TableView.Cell

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

`Group`添加`Cell`配置

``` swift
public class Cell 
```

</dd>
</dl>

## Nested Type Aliases

### `CustomHeightHandle`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

自定义高度的回掉

``` swift
public typealias CustomHeightHandle<D> = (_ tableView:UITableView,
                                                  _ cell:TableView.Cell,
                                                  _ data:D,
                                                  _ indexPath:IndexPath,
                                                  _ index:Int) -> CGFloat
```

#### Parameters

  - tableView: 对应所在的`UITableView`
  - cell: 对应`TableView.Cell`对象
  - data: 对应的设置数据
  - indexPath: `UITableViewCell`对应在`UITableView`的索引
  - index: 对应在`TableView.Cell`对象的索引

</dd>
</dl>

### `ConfigBlock`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

配置`UITableViewCell`回掉

``` swift
public typealias ConfigBlock<C:UITableViewCell, D> = (_ tableView:UITableView,
                                                              _ tableViewCell:C,
                                                              _ data:D,
                                                              _ indexPath:IndexPath,
                                                              _ index:Int) -> Void
```

#### Parameters

  - tableView: 所在的`UITableView`
  - tableViewCell: 需要配置的`UITableViewCell`对象
  - data: 需要设置的数据
  - indexPath: `UITableViewCell`所在`UITableView`的索引
  - index: `UITableViewCell`所在`Cell`的索引

</dd>
</dl>

### `DidSelectBlock`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

点击`UITableViewCell`回掉

``` swift
public typealias DidSelectBlock<C:UITableViewCell,D> = (_ tableView:UITableView,
                                                                _ tableViewCell:C,
                                                                _ data:D,
                                                                _ indexPath:IndexPath,
                                                                _ index:Int) -> Void
```

#### Parameters

  - tableView: 所在的`UITableView`
  - tableViewCell: 点击的`UITableViewCell`对象
  - data: 对应的数据
  - indexPath: `UITableViewCell`所在`UITableView`的索引
  - index: `UITableViewCell`所在`Cell`的索引

</dd>
</dl>

## Properties

### `data`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置数据源 必须是数组类型 如果数据统一放在数组里面 可以放类型`String`或者`Int`的占位符，因为获取对应`UITableViewCell`的个数是通过这个属性的`.count`进行设置的

``` swift
public var data:[Any] = []
```

</dd>
</dl>

### `identifier`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

标识符 如果想设置对应标识符 需要在初始化`Cell`进行添加

``` swift
public let identifier:String
```

</dd>
</dl>

### `height`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置`Cell`中对应`UITableViewCell`的高度，默认为`UITableView.automaticDimension`。如果实现了自动计算高度的协议，则自动计算高度。一旦设置了`height`的值不等于`UITableView.automaticDimension`，则返回设置的高度，内部不会自动计算高度

``` swift
public var height:CGFloat = UITableView.automaticDimension
```

</dd>
</dl>

## Methods

### `config(_:_:_:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

进行配置`UITableViewCell`

``` swift
public func config<T:UITableViewCell, D>(_ cellType:T.Type,
                                                 _ dataType:D.Type,
                                                 _ block:@escaping ConfigBlock<T,D>) 
```

#### Parameters

  - cellType: `UITableViewCell`的类型
  - dataType: 数据的类型
  - block: 配置的闭包

</dd>
</dl>

### `didSelect(_:_:_:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

点击`UITableViewCell`

``` swift
public func didSelect<T:UITableViewCell, D>(_ cellType:T.Type,
                                                    _ dataType:D.Type,
                                                    _ block:@escaping DidSelectBlock<T,D>) 
```

#### Parameters

  - cellType: `UITableViewCell`类型
  - dataType: 数据类型
  - block: 点击回掉

</dd>
</dl>

### `height(_:_:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

自定义高度

``` swift
public func height<D>(_ dataType:D.Type,
                              _ block:@escaping CustomHeightHandle<D>) 
```

#### Parameters

  - dataType: 数据类型
  - block: 自定义高度闭包

</dd>
</dl>
