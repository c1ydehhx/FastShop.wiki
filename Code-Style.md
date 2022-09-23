我們的程式碼必須有基本的可讀性，好的編排方式能突現出應注意的地方。

## Python

### Formatter

使用 [Black](https://black.readthedocs.io/en/stable/#the-uncompromising-code-formatter)。

它的好處是不接受客製化設定，你可以很快速地融入使用 Black 的專案中，因為他們的風格都是一致的。

```bash
$ black {source_file_or_directory}
```

### Type Check

使用 [Mypy](https://mypy.readthedocs.io/en/stable/)。

Python 是弱型別語言，很多時候我們不能輕易確定函式的回傳值型態，而不夠細膩的命名方式將使這個問題更加嚴重。在 [PEP 484 – Type Hints](https://peps.python.org/pep-0484/) 引入型態標註之後，我們開始有更好的方法來解決這個問題。

絕大多數的情況下使用 type hints 並不會影響我們寫出流暢的程式碼。

```bash
$ mypy {source_file_or_directory}
```

## JavaScript

### Formatter

使用 [Airbnb JavaScript Style](https://github.com/airbnb/javascript)，目前應該算是主流的 coding style。

### Checker

使用 [JSCS](https://jscs-dev.github.io/) 來確認所有的 `.jsx` 能夠遵循 [Airbnb JavaScript Style](https://github.com/airbnb/javascript)。