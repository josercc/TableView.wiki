# TableView.HeaderFooter

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

`Group`中对应的`Header`或者`Footer`的配置

``` swift
public class HeaderFooter 
```

</dd>
</dl>

## Nested Type Aliases

### `ConfigHandle`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

配置`Header`或者`Footer`的闭包

``` swift
public typealias ConfigHandle<TF:UITableViewHeaderFooterView, D> = (_ tableView:UITableView,
                                                                            _ headerFooter:TF,
                                                                            _ data:D,
                                                                            _ section:Int) -> Void
```

#### Parameters

  - tableView: 对应的`UITableView`
  - headerFooter: 配置的`UITableViewHeaderFooterView`对象
  - data: 配置的数据
  - section: 对应`UITableView`所在的`section`

</dd>
</dl>

## Properties

### `data`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

配置的数据源 可以为任意类型 不管怎么设置不会影响对应`Header`或者`Footer`的个数，因为最多只能是一个

``` swift
public var data:Any?
```

</dd>
</dl>

### `identifier`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

标识符

``` swift
public let identifier:String
```

</dd>
</dl>

### `height`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置`Header`或者`Footer`的高度，默认为`UITableView.automaticDimension`暂不支持自动计算高度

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

配置`Header`或者`Footer`

``` swift
public func config<TF:UITableViewHeaderFooterView, D>(_ headerType:TF.Type,
                                                              _ dataType:D.Type,
                                                              _ block:@escaping ConfigHandle<TF,D>) 
```

#### Parameters

  - headerType: `UITableViewHeaderFooterView`类型
  - dataType: 配置数据类型
  - block: 配置的闭包

</dd>
</dl>
