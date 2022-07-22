使用coc.nvim 

# 安装nodejs
```
$ sudo apt install nodejs
```

或者
```
$ curl -sL install-node.vercel.app/lts | bash
```

查看版本
```
$ nodejs -v
```
**Note:**  
要求nodejs >= 12.12:

# 安装clangd
```
$ wget https://github.com/clangd/clangd/releases/download/14.0.3/clangd-linux-14.0.3.zip
$ unzip clangd-linux-14.0.3.zip
$ sudo ln -sf ./clangd_14.0.3/bin/clangd /usr/bin/clangd
```

**Note**  
如果通过coc-clang扩展来安装clangd的话， 那么以上步骤可以忽略。

# 安装coc.nvim插件
```
$ cd ~/.vim/bundles/coc.nvim
$ sudo apt install npm
$ npm install
```

# 安装coc.nvim扩展
```
:CocInstall coc-clangd
```

# 配置coc
```
:CocConfig
```
```
{
  "languageserver": {
    "coc-clangd": {
      "command": "clangd",
      "rootPatterns": ["compile_flags.txt", "compile_commands.json"],
      "filetypes": ["c", "cc", "cpp", "c++", "objc", "objcpp"],
    }
  },

  "list.normalMappings": {
    "t": "action:tabe",
    "v": "action:vsplit",
    "s": "action:split",
    "d": "expr:GetDeleteAction"
  }
}
```


