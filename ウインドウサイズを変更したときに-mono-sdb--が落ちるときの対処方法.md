see alse: https://github.com/mono/sdb/issues/45

### 症状
`terminal`のサイズを変更すると`mono/sdb`がおちる

### 原因
`libedit`の不具合と思われる

### 回避方法 work around
`libedit`のかわりに`libreadline.dylib`をつかう

`sdb.exe.config`を下記のように変更する
```
/// change libedit ---> libreadline
<configuration>
    <dllmap dll="libedit" target="libedit.so.2" os="!windows" />
    <dllmap dll="libedit" target="/usr/local/Cellar/readline/7.0.3_1/lib/libreadline.7.0.dylib" os="osx" />
</configuration>
```