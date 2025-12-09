### 修改conda的虚拟环境名字

可以通过克隆一个新的环境，删掉老的环境来解决这个问题。

```text
conda create --name python32（新名字） --clone python321（老名字）

conda remove --name old_name --all
```
