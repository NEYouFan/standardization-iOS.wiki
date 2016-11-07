## HTTableView 学习目标

1. 熟悉UITableViewCell设置数据的规范。 

    了解UITableViewCell对于单一Model/多种类型Model的不同处理方式。



2. 熟悉UITableViewCell高度计算接口规范。 

     熟练使用FDTemplateLayoutCell来计算UITableViewCell高度。

     了解AutoLayout/非AutoLayout的情况下，如何计算UITableViewCell的高度。


3. 理解HTTableViewDataSourceDelegate的设计思想。
     
     HTCompositeDataSourceDelegate的作用是什么？设计目的是什么？
     
     如何把UITableViewDelegate再从HTTableViewDataSourceDelegate 转回到ViewController ? 具体是通过O-C的什么机制实现的？

     除了上述方法，还可以通过什么方式让HTTableViewDataSourceDelegate把数据传回到ViewController？