# TableView.DataSource

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

代理和数据源

``` swift
open class DataSource:NSObject, UITableViewDataSource, UITableViewDelegate 
```

</dd>
</dl>

## Inheritance

`NSObject`, `UITableViewDataSource`, `UITableViewDelegate`

## Properties

### `tableView`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

弱引用的`TableView`

``` swift
public weak var tableView:TableView?
```

</dd>
</dl>

## Methods

### `numberOfSections(in:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func numberOfSections(in tableView: UITableView) -> Int 
```

</dd>
</dl>

### `tableView(_:numberOfRowsInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int 
```

</dd>
</dl>

### `tableView(_:cellForRowAt:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 
```

</dd>
</dl>

### `tableView(_:didSelectRowAt:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) 
```

</dd>
</dl>

### `tableView(_:heightForRowAt:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat 
```

</dd>
</dl>

### `tableView(_:viewForHeaderInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, viewForHeaderInSection section: Int) -> UIView? 
```

</dd>
</dl>

### `tableView(_:viewForFooterInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, viewForFooterInSection section: Int) -> UIView? 
```

</dd>
</dl>

### `tableView(_:heightForHeaderInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, heightForHeaderInSection section: Int) -> CGFloat 
```

</dd>
</dl>

### `tableView(_:heightForFooterInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
open func tableView(_ tableView: UITableView, heightForFooterInSection section: Int) -> CGFloat 
```

</dd>
</dl>
