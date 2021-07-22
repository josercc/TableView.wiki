# TableView.DataSource

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

代理和数据源 如果想自定义或者实现`UITableViewDataSource|UITableViewDelegate`其他协议方法 请继承重写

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

返回`Section`的个数 默认返回`Group`的总数

``` swift
open func numberOfSections(in tableView: UITableView) -> Int 
```

</dd>
</dl>

### `tableView(_:numberOfRowsInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

返回对应`Section`的`Row`的个数 默认返回对应`Section`中`UITableViewCell`的总数

``` swift
open func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int 
```

</dd>
</dl>

### `tableView(_:cellForRowAt:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

返回对应`Group`中`Cell`的`UITableViewCell`
第一步会将获取重用或者新创建的`UITableViewCell`通过配置闭包进行数据配置
第二步 如果实现了`AutomaticDimensionCell` 检测设置的高度为`UITableView.automaticDimension `并且还没有初始化高度 则进行初始化高度

``` swift
open func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 
```

</dd>
</dl>

### `tableView(_:didSelectRowAt:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

点击`UITableViewCell`回掉

``` swift
open func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) 
```

</dd>
</dl>

### `tableView(_:heightForRowAt:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置`UITableViewCell`的高度
第一步检查是否设置自定义高度 如果设置则返回自定义高度
第二部 如果存在自动计算高度 并且`height == UITableView.automaticDimension`则返回自动计算高度
第三部 如果第一步和第二部都不符合 则返回对应`height`高度

``` swift
open func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat 
```

</dd>
</dl>

### `tableView(_:viewForHeaderInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

配置`Header`

``` swift
open func tableView(_ tableView: UITableView, viewForHeaderInSection section: Int) -> UIView? 
```

</dd>
</dl>

### `tableView(_:viewForFooterInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

配置`Footer`

``` swift
open func tableView(_ tableView: UITableView, viewForFooterInSection section: Int) -> UIView? 
```

</dd>
</dl>

### `tableView(_:heightForHeaderInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置`Header`高度

``` swift
open func tableView(_ tableView: UITableView, heightForHeaderInSection section: Int) -> CGFloat 
```

</dd>
</dl>

### `tableView(_:heightForFooterInSection:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

设置`Footer`高度

``` swift
open func tableView(_ tableView: UITableView, heightForFooterInSection section: Int) -> CGFloat 
```

</dd>
</dl>
