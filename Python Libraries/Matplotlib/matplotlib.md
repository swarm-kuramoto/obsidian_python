# matplotlib 3D绘图警告；

MatplotlibDeprecationWarning: Axes3D(fig) adding itself to the figure is deprecate

##### 警告内容：

```shell
MatplotlibDeprecationWarning: Axes3D(fig) adding itself to the figure is deprecated since 3.4. Pass the keyword argument auto_add_to_figure=False and use fig.add_axes(ax) to suppress this warning. The default value of auto_add_to_figure will change to False in mpl3.5 and True values will no longer work in 3.6. This is consistent with other Axes classes. 
ax = Axes3D(fig)
```

##### 解决方法：

按照提示在Axes3D的参数中加上 auto_add_to_figure=False

```python
ax = Axes3D(fig,auto_add_to_figure=False)
```

后面再加上：

```python
fig.add_axes(ax)
```

再运行就不会有警告了。
————————————————
版权声明：本文为CSDN博主「CSDN专家-深度学习进阶」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/technologist_41/article/details/119882544



### plt.rcParams用法（设置图像细节）

```python
plt.rcParams['figure.figsize'] = (5.0, 4.0)     # 显示图像的最大范围
plt.rcParams['image.interpolation'] = 'nearest' # 差值方式，设置 interpolation style
plt.rcParams['image.cmap'] = 'gray'             # 灰度空间

#设置rc参数显示中文标题
#设置字体为SimHei显示中文
plt.rcParams['font.sans-serif'] = 'SimHei'

#设置正常显示字符
plt.rcParams['axes.unicode_minus'] = False

#设置线条样式
plt.rcParams['lines.linestyle'] = '-.'

#设置线条宽度
plt.rcParams['lines.linewidth'] = 3
```

### matplotlib-多子图绘制

```text
1. matplotlib.pyplot api 
2. matplotlib.pyplot add_subplot
3. matplotlib.gridspec.GridSpec
4. 面向对象
```


[`pyplot.subplots`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html#matplotlib.pyplot.subplots)

[`Figure.add_subplot`](https://matplotlib.org/stable/api/figure_api.html?highlight=subplots#matplotlib.figure.Figure.add_subplot)

[`pyplot.subplot`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplot.html#matplotlib.pyplot.subplot)
