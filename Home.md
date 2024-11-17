记录各种坑

# 有用

> 键盘编码
https://tool.ip138.com/keycode/



# 栈深度
```
def test_recursion_limit():
    def recursive_call(depth):
        print(f"递归深度: {depth}")
        try:
            recursive_call(depth + 1)
        except RecursionError:
            print(f"达到最大递归深度: {depth}")

# 开始递归调用
recursive_call(0)
```

大概只有 22 层



