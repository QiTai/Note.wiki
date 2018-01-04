## 12 Numpy高级应用
### 广播
+ 广播原则：如果两个数组的后缘维度(trailing dimension，即从末尾开始算起的维度）的轴长度相符或其中一方的长度为1，则认为它们是广播兼容的。广播会在缺失和长度为1的维度上进行。

### ufunc高级应用
+ `reduce(x), accumulate(x), reduceat(x, bins), outer(x, y)`
```python
arr = np.arange(10)
np.add.reduce(arr) # 45
np.add.reduceat(arr, [0, 5, 8]) # array([10, 18, 17])

arr = np.arange(15).reshape((3, 5))
np.add.accumulate(arr, axis=1)
````

### 排序话题
+ ndarry的`sort`是就地排序,`numpy.sort`才会创建副本
+ 间接排序: `argsort`和`lexsort`

### numpy的matrix类
+ `numpy.dot`才等同语matrix的“*”
+ 不建议用`numpy.matrix`替代正规的ndarray,因为其应用面较窄.对于个别带有大量线性代数运算的函数，可以将函数参数转换为matrix类型,然后在返回之前用`np.asarray`（不会复制任何数据）将其转换回正规的ndarray

### 性能建议
+ 将Python循环和条件逻辑转换为数组运算和布尔数组运算
+ 尽量使用广播
+ 避免复制数据，尽量使用数组视图（即切片）
+ 利用ufunc及其各种方法