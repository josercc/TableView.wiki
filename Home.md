# Types

  - [AutomaticDimension](./AutomaticDimension):
    自动计算高度对象 主要集中处理关联对象内容
  - [TableView.DataSource](./TableView_DataSource):
    代理和数据源 如果想自定义或者实现`UITableViewDataSource|UITableViewDelegate`其他协议方法 请继承重写
  - [TableView](./TableView):
    一个表格的数据源
    可以快速搭建基于`UITableView`的列表或者复杂的UI界面，支持高度自动计算，自动缓存高度，便捷的高度刷新。
  - [TableView.Group](./TableView_Group):
    表格的`Group`对象
  - [TableView.Cell](./TableView_Cell):
    `Group`添加`Cell`配置
  - [TableView.HeaderFooter](./TableView_HeaderFooter):
    `Group`中对应的`Header`或者`Footer`的配置
  - [AutomaticDimension.Constraints](./AutomaticDimension_Constraints):
    设置自动计算高度底部视图的约束条件

# Protocols

  - [AutomaticDimensionCell](./AutomaticDimensionCell):
    自动计算高度协议
    如果想让`UITableViewCell`支持自动计算高度，则需要实现`AutomaticDimensionCell`协议
