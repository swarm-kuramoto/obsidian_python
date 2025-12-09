### 坐标变换
```python
fig, ax = plt.subplots(facecolor='lightgray')  
ax.axis([0, 10, 0, 10])  
# transform=ax.transData是默认值
ax.text(1, 5, ". Data: (1, 5)", transform=ax.transData)  
ax.text(0.5, 0.1, ". Axes: (0.5, 0.1)", transform=ax.transAxes)  
ax.text(0.2, 0.2, ". Figure: (0.2, 0.2)", transform=fig.transFigure);
```

`transData` 坐标用 x 轴与 y 轴的标签作为数据坐标。

`transAxes` 坐标以坐标轴（图中白色矩形）左下角的位置为原点，按坐标轴尺寸的比例呈现坐标。

`transFigure` 坐标与之类似,不过是以图形（图中灰色矩形）左下角的位置为原点，按图形尺寸的比例呈现坐标。

---------------------------------------------------------------------------------------
