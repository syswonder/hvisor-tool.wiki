本仓库代码需符合.clang-format文件中规定的风格。可通过clang-format工具自动格式化代码：
```
sudo apt-get install clang-format
find ./tools/ ./include/ ./driver/ -name "*.c" ! -name "*.mod.c" -o -name "*.h" | xargs clang-format -i
```