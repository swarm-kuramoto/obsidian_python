```text
Usage:
  pip <command> [options]

Commands:
  install                     Install packages.
  download                    Download packages.
  uninstall                   Uninstall packages.
  freeze                      Output installed packages in requirements format.
  inspect                     Inspect the python environment.
  list                        List installed packages.
  show                        Show information about installed packages.
  check                       Verify installed packages have compatible dependencies.
  config                      Manage local and global configuration.
  search                      Search PyPI for packages.
  cache                       Inspect and manage pip's wheel cache.
  index                       Inspect information available from package indexes.
  wheel                       Build wheels from your requirements.
  hash                        Compute hashes of package archives.
  completion                  A helper command used for command completion.
  debug                       Show information useful for debugging.
  help                        Show help for commands.

General Options:
  -h, --help                  Show help.
  --debug                     Let unhandled exceptions propagate outside the main subroutine,
                              instead of logging them to stderr.
  --isolated                  Run pip in an isolated mode, ignoring environment variables and
                              user configuration.
  --require-virtualenv        Allow pip to only run in a virtual environment; exit with an error
                              otherwise.
  -v, --verbose               Give more output. Option is additive, and can be used up to 3
                              times.
  -V, --version               Show version and exit.
  -q, --quiet                 Give less output. Option is additive, and can be used up to 3
                              times (corresponding to WARNING, ERROR, and CRITICAL logging
                              levels).
  --log <path>                Path to a verbose appending log.
  --no-input                  Disable prompting for input.
  --proxy <proxy>             Specify a proxy in the form
                              scheme://[user:passwd@]proxy.server:port.
  --retries <retries>         Maximum number of retries each connection should attempt (default
                              5 times).
  --timeout <sec>             Set the socket timeout (default 15 seconds).
  --exists-action <action>    Default action when a path already exists: (s)witch, (i)gnore,
                              (w)ipe, (b)ackup, (a)bort.
  --trusted-host <hostname>   Mark this host or host:port pair as trusted, even though it does
                              not have valid or any HTTPS.
  --cert <path>               Path to PEM-encoded CA certificate bundle. If provided, overrides
                              the default. See 'SSL Certificate Verification' in pip
                              documentation for more information.
  --client-cert <path>        Path to SSL client certificate, a single file containing the
                              private key and the certificate in PEM format.
  --cache-dir <dir>           Store the cache data in <dir>.
  --no-cache-dir              Disable the cache.
  --disable-pip-version-check
                              Don't periodically check PyPI to determine whether a new version
                              of pip is available for download. Implied with --no-index.
  --no-color                  Suppress colored output.
  --no-python-version-warning
                              Silence deprecation warnings for upcoming unsupported Pythons.
  --use-feature <feature>     Enable new functionality, that may be backward incompatible.
  --use-deprecated <feature>  Enable deprecated functionality, that will be removed in the
                              future.
```

### 升级
```text
pip install --upgrade pip

pip install -U pip
```

### 安装某个版本的包
```text
pip install package-name

### 指定版本
pip install matplotlib==3.4.1
```

### 卸载或者是更新包
```text
### 更新包
pip uninstall package_name

### 卸载包 
pip install --upgrade package_name  
 
pip install -U package_name
```

### 查看某个包的信息
```text
pip show -f requests
```

```text
--- output ---
C:\Users\30205\Desktop>pip show -f requests
Name: requests
Version: 2.28.1
Summary: Python HTTP for Humans.
Home-page: https://requests.readthedocs.io
Author: Kenneth Reitz
Author-email: me@kennethreitz.org
License: Apache 2.0
Location: d:\tools\anaconda\lib\site-packages
Requires: certifi, charset-normalizer, idna, urllib3
Required-by: anaconda-client, anaconda-project, conda, conda-build, conda-repo-cli, cookiecutter, jupyterlab-server, panel, requests-file, Sphinx, tldextract
Files:
  requests-2.28.1.dist-info\INSTALLER
  requests-2.28.1.dist-info\LICENSE
  requests-2.28.1.dist-info\METADATA
  requests-2.28.1.dist-info\RECORD
  requests-2.28.1.dist-info\REQUESTED
  requests-2.28.1.dist-info\WHEEL
  requests-2.28.1.dist-info\direct_url.json
  requests-2.28.1.dist-info\top_level.txt
  requests\__init__.py
  requests\__pycache__\__init__.cpython-39.pyc
  requests\__pycache__\__version__.cpython-39.pyc
  requests\__pycache__\_internal_utils.cpython-39.pyc
  requests\__pycache__\adapters.cpython-39.pyc
  requests\__pycache__\api.cpython-39.pyc
  requests\__pycache__\auth.cpython-39.pyc
  requests\__pycache__\certs.cpython-39.pyc
  requests\__pycache__\compat.cpython-39.pyc
  requests\__pycache__\cookies.cpython-39.pyc
  requests\__pycache__\exceptions.cpython-39.pyc
  requests\__pycache__\help.cpython-39.pyc
  requests\__pycache__\hooks.cpython-39.pyc
  requests\__pycache__\models.cpython-39.pyc
  requests\__pycache__\packages.cpython-39.pyc
  requests\__pycache__\sessions.cpython-39.pyc
  requests\__pycache__\status_codes.cpython-39.pyc
  requests\__pycache__\structures.cpython-39.pyc
  requests\__pycache__\utils.cpython-39.pyc
  requests\__version__.py
  requests\_internal_utils.py
  requests\adapters.py
  requests\api.py
  requests\auth.py
  requests\certs.py
  requests\compat.py
  requests\cookies.py
  requests\exceptions.py
  requests\help.py
  requests\hooks.py
  requests\models.py
  requests\packages.py
  requests\sessions.py
  requests\status_codes.py
  requests\structures.py
  requests\utils.py
```

### 查看需要被升级的包
```text
pip list -o
```

```text
--- output ---
C:\Users\30205\Desktop>pip list -o
Package                 Version              Latest    Type
----------------------- -------------------- --------- -----
alabaster               0.7.12               0.7.13    wheel
anyio                   3.5.0                3.6.2     wheel
arrow                   1.2.2                1.2.3     wheel
astroid                 2.11.7               2.15.3    wheel
astropy                 5.1                  5.2.2     wheel
atomicwrites            1.4.0                1.4.1     sdist
attrs                   21.4.0               23.1.0    wheel
Automat                 20.2.0               22.10.0   wheel
autopep8                1.6.0                2.0.2     wheel
Babel                   2.9.1                2.12.1    wheel
bcrypt                  3.2.0                4.0.1     wheel
beautifulsoup4          4.11.1               4.12.2    wheel
bitarray                2.5.1                2.7.3     wheel
black                   22.6.0               23.3.0    wheel
bleach                  4.1.0                6.0.0     wheel
bokeh                   2.4.3                3.1.0     wheel
boto3                   1.24.28              1.26.118  wheel
botocore                1.27.28              1.29.118  wheel
Bottleneck              1.3.5                1.3.7     wheel
certifi                 2022.9.14            2022.12.7 wheel
chardet                 4.0.0                5.1.0     wheel
charset-normalizer      2.0.4                3.1.0     wheel
click                   8.0.4                8.1.3     wheel
cloudpickle             2.0.0                2.2.1     wheel
colorama                0.4.5                0.4.6     wheel
colorcet                3.0.0                3.0.1     wheel
comtypes                1.1.10               1.1.14    wheel
cookiecutter            1.7.3                2.1.1     wheel
cryptography            37.0.1               40.0.2    wheel
cssselect               1.1.0                1.2.0     wheel
Cython                  0.29.32              0.29.34   wheel
cytoolz                 0.11.0               0.12.1    wheel
daal4py                 2021.6.0             2023.1.1  wheel
dask                    2022.7.0             2023.4.0  wheel
datashader              0.14.1               0.14.4    wheel
debugpy                 1.5.1                1.6.7     wheel
dill                    0.3.4                0.3.6     wheel
distributed             2022.7.0             2023.4.0  wheel
docutils                0.18.1               0.19      wheel
fastjsonschema          2.16.2               2.16.3    wheel
filelock                3.6.0                3.12.0    wheel
flake8                  4.0.1                6.0.0     wheel
Flask                   1.1.2                2.2.3     wheel
fonttools               4.25.0               4.39.3    wheel
fsspec                  2022.7.1             2023.4.0  wheel
future                  0.18.2               0.18.3    sdist
gensim                  4.1.2                4.3.1     wheel
greenlet                1.1.1                2.0.2     wheel
h5py                    3.7.0                3.8.0     wheel
holoviews               1.15.0               1.15.4    wheel
hvplot                  0.8.0                0.8.3     wheel
idna                    3.3                  3.4       wheel
imagecodecs             2021.8.26            2023.3.16 wheel
imageio                 2.19.3               2.27.0    wheel
importlib-metadata      4.11.3               6.5.1     wheel
incremental             21.3.0               22.10.0   wheel
iniconfig               1.1.1                2.0.0     wheel
intake                  0.6.5                0.6.8     wheel
ipykernel               6.15.2               6.22.0    wheel
ipython                 7.31.1               8.12.0    wheel
ipywidgets              7.6.5                8.0.6     wheel
isort                   5.9.3                5.12.0    wheel
itemadapter             0.3.0                0.8.0     wheel
itemloaders             1.0.4                1.1.0     wheel
itsdangerous            2.0.1                2.1.2     wheel
jedi                    0.18.1               0.18.2    wheel
jellyfish               0.9.0                0.11.2    wheel
Jinja2                  2.11.3               3.1.2     wheel
jmespath                0.10.0               1.0.1     wheel
joblib                  1.1.0                1.2.0     wheel
json5                   0.9.6                0.9.11    wheel
jsonschema              4.16.0               4.17.3    wheel
jupyter_client          7.3.4                8.2.0     wheel
jupyter-console         6.4.3                6.6.3     wheel
jupyter_core            4.11.1               5.3.0     wheel
jupyter-server          1.18.1               2.5.0     wheel
jupyterlab              3.4.4                3.6.3     wheel
jupyterlab-pygments     0.1.2                0.2.2     wheel
jupyterlab-server       2.10.3               2.22.1    wheel
jupyterlab-widgets      1.0.0                3.0.7     wheel
keyring                 23.4.0               23.13.1   wheel
kiwisolver              1.4.2                1.4.4     wheel
lazy-object-proxy       1.6.0                1.9.0     wheel
libarchive-c            2.9                  4.0       wheel
llvmlite                0.38.0               0.39.1    wheel
lxml                    4.9.1                4.9.2     wheel
lz4                     3.1.3                4.3.2     wheel
Markdown                3.3.4                3.4.3     wheel
MarkupSafe              2.0.1                2.1.2     wheel
matplotlib              3.5.2                3.7.1     wheel
mccabe                  0.6.1                0.7.0     wheel
mistune                 0.8.4                2.0.5     wheel
mock                    4.0.3                5.0.2     wheel
mpmath                  1.2.1                1.3.0     wheel
msgpack                 1.0.3                1.0.5     wheel
mypy-extensions         0.4.3                1.0.0     wheel
nbclassic               0.3.5                0.5.5     wheel
nbclient                0.5.13               0.7.3     wheel
nbconvert               6.4.4                7.3.1     wheel
nbformat                5.5.0                5.8.0     wheel
nest-asyncio            1.5.5                1.5.6     wheel
networkx                2.8.4                3.1       wheel
nltk                    3.7                  3.8.1     wheel
notebook                6.4.12               6.5.4     wheel
numba                   0.55.1               0.56.4    wheel
numexpr                 2.8.3                2.8.4     wheel
numpy                   1.21.5               1.24.2    wheel
numpydoc                1.4.0                1.5.0     wheel
openpyxl                3.0.10               3.1.2     wheel
packaging               21.3                 23.1      wheel
pandas                  1.4.4                2.0.0     wheel
panel                   0.13.1               0.14.4    wheel
param                   1.12.0               1.13.0    wheel
paramiko                2.8.1                3.1.0     wheel
parsel                  1.6.0                1.8.1     wheel
partd                   1.2.0                1.4.0     wheel
pathspec                0.9.0                0.11.1    wheel
patsy                   0.5.2                0.5.3     wheel
Pillow                  9.2.0                9.5.0     wheel
pip                     22.2.2               23.1      wheel
pkginfo                 1.8.2                1.9.6     wheel
platformdirs            2.5.2                3.2.0     wheel
plotly                  5.9.0                5.14.1    wheel
prometheus-client       0.14.1               0.16.0    wheel
prompt-toolkit          3.0.20               3.0.38    wheel
Protego                 0.1.16               0.2.1     wheel
psutil                  5.9.0                5.9.5     wheel
pyasn1                  0.4.8                0.5.0     wheel
pyasn1-modules          0.2.8                0.3.0     wheel
pycodestyle             2.8.0                2.10.0    wheel
pyct                    0.4.8                0.5.0     wheel
pycurl                  7.45.1               7.45.2    sdist
PyDispatcher            2.0.5                2.0.7     wheel
pydocstyle              6.1.1                6.3.0     wheel
pyerfa                  2.0.0                2.0.0.3   wheel
pyflakes                2.4.0                3.0.1     wheel
Pygments                2.11.2               2.15.1    wheel
PyHamcrest              2.0.2                2.0.4     wheel
PyJWT                   2.4.0                2.6.0     wheel
pylint                  2.14.5               2.17.2    wheel
pyodbc                  4.0.34               4.0.39    wheel
pyOpenSSL               22.0.0               23.1.1    wheel
pyrsistent              0.18.0               0.19.3    wheel
pytest                  7.1.2                7.3.1     wheel
python-lsp-black        1.0.0                1.2.1     wheel
python-lsp-server       1.3.3                1.7.2     wheel
python-slugify          5.0.2                8.0.1     wheel
python-snappy           0.6.0                0.6.1     wheel
pytz                    2022.1               2023.3    wheel
pyviz-comms             2.0.2                2.2.1     wheel
PyWavelets              1.3.0                1.4.1     wheel
pywin32                 302                  306       wheel
pywinpty                2.0.2                2.0.10    wheel
pyzmq                   23.2.0               25.0.2    wheel
QDarkStyle              3.0.2                3.1       wheel
qstylizer               0.1.10               0.2.2     wheel
QtAwesome               1.0.3                1.2.3     wheel
qtconsole               5.2.2                5.4.2     wheel
QtPy                    2.2.0                2.3.1     wheel
queuelib                1.5.0                1.6.2     wheel
regex                   2022.7.9             2023.3.23 wheel
requests                2.28.1               2.28.2    wheel
rope                    0.22.0               1.7.0     wheel
Rtree                   0.9.7                1.0.1     wheel
ruamel.yaml.clib        0.2.6                0.2.7     wheel
scikit-image            0.19.2               0.20.0    wheel
scikit-learn            1.0.2                1.2.2     wheel
scikit-learn-intelex    2021.20221004.171935 2023.1.1  wheel
scipy                   1.9.1                1.10.1    wheel
Scrapy                  2.6.2                2.8.0     wheel
seaborn                 0.11.2               0.12.2    wheel
service-identity        18.1.0               21.1.0    wheel
setuptools              63.4.1               67.7.1    wheel
sip                     4.19.13              6.7.9     wheel
smart-open              5.2.1                6.3.0     wheel
sniffio                 1.2.0                1.3.0     wheel
soupsieve               2.3.1                2.4.1     wheel
Sphinx                  5.0.2                6.1.3     wheel
sphinxcontrib-applehelp 1.0.2                1.0.4     wheel
sphinxcontrib-htmlhelp  2.0.0                2.0.1     wheel
spyder                  5.2.2                5.4.3     wheel
spyder-kernels          2.2.1                2.4.3     wheel
SQLAlchemy              1.4.39               2.0.10    wheel
statsmodels             0.13.2               0.13.5    wheel
sympy                   1.10.1               1.11.1    wheel
tables                  3.6.1                3.8.0     wheel
tabulate                0.8.10               0.9.0     wheel
TBB                     0.2                  2021.9.0  wheel
tenacity                8.0.1                8.2.2     wheel
terminado               0.13.1               0.17.1    wheel
textdistance            4.2.1                4.5.0     wheel
threadpoolctl           2.2.0                3.1.0     wheel
tifffile                2021.7.2             2023.4.12 wheel
tldextract              3.2.0                3.4.0     wheel
tomlkit                 0.11.1               0.11.7    wheel
toolz                   0.11.2               0.12.0    wheel
tornado                 6.1                  6.3.1     wheel
tqdm                    4.64.1               4.65.0    wheel
traitlets               5.1.1                5.9.0     wheel
Twisted                 22.2.0               22.10.0   wheel
twisted-iocpsupport     1.0.2                1.0.3     wheel
typing_extensions       4.3.0                4.5.0     wheel
ujson                   5.4.0                5.7.0     wheel
Unidecode               1.2.0                1.3.6     wheel
urllib3                 1.26.11              1.26.15   wheel
w3lib                   1.21.0               2.1.1     wheel
watchdog                2.1.6                3.0.0     wheel
wcwidth                 0.2.5                0.2.6     wheel
websocket-client        0.58.0               1.5.1     wheel
Werkzeug                2.0.3                2.2.3     wheel
wheel                   0.37.1               0.40.0    wheel
widgetsnbextension      3.5.2                4.0.7     wheel
wrapt                   1.14.1               1.15.0    wheel
xarray                  0.20.1               2023.4.2  wheel
XlsxWriter              3.0.3                3.1.0     wheel
xlwings                 0.27.15              0.30.4    wheel
yapf                    0.31.0               0.33.0    wheel
zict                    2.1.0                3.0.0     wheel
zipp                    3.8.0                3.15.0    wheel
zope.interface          5.4.0                6.0       wheel
```

### 查看兼容问题
```text
### 一些标准库的安装可能需要依赖其他的标准库，会存在版本相冲突等问题
pip check package_name

### 不指定是哪个标准库的话，会检查现在已经安装的所有包中的是否存在版本冲突等问题
pip check
```

### 指定国内源来安装
```text
pip install -i https://pypi.douban.com/simple/ package_name
```

```text
清华：https://pypi.tuna.tsinghua.edu.cn/simple
阿里云：http://mirrors.aliyun.com/pypi/simple/
中国科技大学 https://pypi.mirrors.ustc.edu.cn/simple/
华中理工大学：http://pypi.hustunique.com/
山东理工大学：http://pypi.sdutlinux.org/ 
豆瓣：http://pypi.douban.com/simple/
```

### 下载包但是不安装
```text
### 下载某个包到指定的路径下
pip download package_name -d "某个路径"
### example -- 在当前的目录下下载requests模块以及其他所要依赖的模块
pip download package_name -d "."
```

### 批量安装软件包
step 1: 生成 **requirements.txt** 文件
```text
pip freeze > requirements.txt
```
step 2 : 批量安装第三方库
```text
pip install -r requirements.txt
```