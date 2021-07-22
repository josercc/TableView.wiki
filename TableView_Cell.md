# TableView.Cell

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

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

</dd>
</dl>

### `ConfigBlock`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public typealias ConfigBlock<C:UITableViewCell, D> = (_ tableView:UITableView,
                                                              _ tableViewCell:C,
                                                              _ data:D,
                                                              _ indexPath:IndexPath,
                                                              _ index:Int) -> Void
```

</dd>
</dl>

### `DidSelectBlock`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public typealias DidSelectBlock<C:UITableViewCell,D> = (_ tableView:UITableView,
                                                                _ tableViewCell:C,
                                                                _ data:D,
                                                                _ indexPath:IndexPath,
                                                                _ index:Int) -> Void
```

</dd>
</dl>

## Initializers

### `init(identifier:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public init(identifier:String) 
```

</dd>
</dl>

## Properties

### `data`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public var data:[Any] = []
```

</dd>
</dl>

### `identifier`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public let identifier:String
```

</dd>
</dl>

### `height`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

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

``` swift
public func config<T:UITableViewCell, D>(_ cellType:T.Type,
                                                 _ dataType:D.Type,
                                                 _ block:@escaping ConfigBlock<T,D>) 
```

</dd>
</dl>

### `configCell(tableView:cell:indexPath:index:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

进行配置

``` swift
public func configCell<C:UITableViewCell>(tableView:UITableView,
                                                     cell:C,
                                                     indexPath:IndexPath,
                                                     index:Int) 
```

</dd>
</dl>

### `didSelect(_:_:_:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public func didSelect<T:UITableViewCell, D>(_ cellType:T.Type,
                                                    _ dataType:D.Type,
                                                    _ block:@escaping DidSelectBlock<T,D>) 
```

</dd>
</dl>

### `height(_:_:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public func height<D>(_ dataType:D.Type,
                              _ block:@escaping CustomHeightHandle<D>) 
```

</dd>
</dl>
