
## E：macos的sed命令报错 `command c expects \ followed by text`

macos的sed命令太坑人了，同样的命令，在linux执行完全没问题，macos中就直接报错：command c expects \ followed by text

### 方案一
macos中要使用`gsed`来替代`sed`
```
brew install gnu-sed
```
安装完毕后，使用gsed替换sed，当然，你也可以作个别名：alias sed=gsed

但当与find相结合时，别名并不起作用，依然需要使用gsed, 否则会报 invalid command code 
```
find ./ -exec sed -i '/text/d' {} \;
```
### 方案二

`brew install gnu-sed --with-default-names`  执行会覆盖原来的sed命令
```
gsed '10a xxx' passwd  或  sed '10a xxx' passwd
```