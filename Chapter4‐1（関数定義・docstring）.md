- Pythonでは関数を定義する場合、リストや辞書型をといった参照渡しのものはデフォルト引数に使うべきではない
    - 定義した関数の２回目以降の呼び出し時、リストのデフォルト引数が使用されると１回目に呼び出した際のリストを使用してしまいバグの原因になる
    - デフォルト引数に空のリストを使いたい場合は以下のように、関数の中でリストを空にする処理を行う
    
    ```python
    def sample_func(x, l = None):
    	if l is None:
    		l = []
    	l.append(x)
    	return l
    		
    ```
    
- 関数の引数の個数を増やしたい場合、関数の定義を編集せずともタプルを使い、引数の個数を指定しない方法もある
    
    ```python
    # 引数を*argsのように*付きにすると、複数の引数をタプルでまとめてくれる
    def say_something3(*word):
        print(word)
        for arg in word:
            print(arg)
    
    say_something3('Hi!', 'Mike', 'Nancy')
    
    # タプルと位置引数を混ぜて使うこともできる
    # 最初の引数が必須で残りの引数がの数が不明の場合に役立つ
    def say_something4(word, *args):
        print('word', word)
        for arg in args:
            print(arg)
    
    say_something4('Hi!', 'Mike', 'Nancy')
    ```
    

- タプルと異なるがキーワード引き数の数を変更する場合は、キーワード引き数の辞書化を使う

```python
# キーワード引数を辞書化してまとめる
# 関数に渡すキーワード引数の数を変更する場合は、キーワード引数の辞書化という方法がある
def menu(entree='beef', drink='wine'):
    print(entree, drink)

menu(entree='beef', drink='coffee')

# 関数の引数に**kwargsのように**を付けることで、キーワード引数を辞書型で受け取ることができる。
def menu2(**kwargs):
    print(kwargs)
    for k,v in kwargs.items():
        print(k, v)

menu2(entree='beef', drink='coffee')

# キーワード引数を辞書にして渡す
# 関数に渡す変数の前に**を付ける
def menu3(**kwargs):
    print(kwargs)
    for k,v in kwargs.items():
        print(k, v)

d = {
    'entree': 'beef',
    'drink': 'ice coffee',
    'dessert': 'ice',
}
menu3(**d)
```

- 位置引数とタプル化と辞書化の組み合わせ
- 注意点：タプル化と辞書化が存在する場合、必ず先にタプル化を引数に記載する

```python
# 位置引数とタプル化と辞書化の組み合わせ
def menu4(food, *args, **kwargs):　#def menu4(food, **kwargs, *args,):ではエラーとなる。
    print(food)
    print(args)
    print(kwargs)

menu4("banana", "apple", "orange", entree="beef", drink="coffee")
```

### [docstring](#docstring)
```python
# docstring
# Pythonの関数の説明を記述するための文章
# 関数の説明や、引数及び返り値の説明や型について記述する
def example_func(param1, param2):
    """Docstring example for describing overall explanation of function
    
    Args:
        param1(int): The firts parameter.
        param2(str): The second parameter.
    
    Returns:
        bool: The return value. True for success, False otherwise.
    
    """
    print(param1)
    print(param2)
    return True

# docstringの内容が確認できる
print(example_func.__doc__)
# help関数でもdocstringの内容が確認できる
help(example_func)
```