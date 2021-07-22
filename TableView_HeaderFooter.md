# TableView.HeaderFooter

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
public class HeaderFooter 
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
public var data:Any?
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
public func config<T:UITableViewHeaderFooterView, D>(_ headerType:T.Type, _ dataType:D.Type, _ block:@escaping ((UITableView,T,D,Int) -> Void)) 
```

</dd>
</dl>
