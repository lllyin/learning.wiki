### 贴图
图在此，如果觉得不好看，缘尽于此，不必在往下看了。
![vscode](http://wx1.sinaimg.cn/large/a79b64e6gy1g0wyum0kjvj217h0u0tgt.jpg)


### 必要的拓展
拓展不要装太多，一多的话，启动后会加载各个拓展，很容易卡顿，尤其是需要快速打开一个大项目时，为了保持轻量级及好用，装以下一些拓展基本满足开发的所有便捷需求了。

```
- ESlint                          ES代码校验
- Stylelint                       强大的样式校验
- Auto Close Tag                  自动补全h5/组件标签
- Auto Rename Tag                 重命名自动补全h5/组件标签
- Bookmarks                       给你代码逐行打标签，对于长代码标记相当好用
- Flow Language Support           Flow语法实时校验
- GitLens — Git supercharged      强大的git管理
- Import Cost                     显示每个引用的node_module大小，代码体积膨胀一目了然
- Material Theme                  目前觉得最美的主题，不解释
- Path Intellisense               目录自动提示补全
- Prettier - Code formatter       代码一键美容
- VSCode Great Icons              好看到爆的图标
- ES7 React/Redux/GraphQL/React-Native snippets  顾名思义
```



### setting.json

```json
{
    "editor.fontSize": 14,
    "editor.minimap.enabled": false,
    "workbench.iconTheme": "vscode-great-icons",
    "javascript.format.enable": false,
    "eslint.enable": true,
    "eslint.options": {
        "extensions": [
            ".js",
            ".vue"
        ]
    },
    "eslint.validate": [
        "javascript",
        "javascriptreact",
        {
            "language": "vue",
            "autoFix": true
        },
        "html",
        "vue"
    ],
    "prettier.eslintIntegration": true,
    "prettier.stylelintIntegration": false,
    "prettier.singleQuote": true,
    "prettier.trailingComma": "all",
    "prettier.printWidth": 120,
    "prettier.jsxBracketSameLine": false,
    "prettier.endOfLine": "lf",
    "editor.tabSize": 2,
    "javascript.validate.enable": false,
    "flow.useNPMPackagedFlow": false,
    "files.autoSave": "onFocusChange",
    "debug.console.fontSize": 13,
    "terminal.integrated.fontSize": 13,
    "workbench.colorTheme": "Material Theme",
    "editor.lineHeight": 24,
    "editor.fontLigatures": true,
    "explorer.decorations.badges": false,
    "css.validate": false,
    "less.validate": false,
    "scss.validate": false,
    "stylelint.enable": true,
    "stylelint.config": {
        "rules":{
            "max-nesting-depth": 4,
            "length-zero-no-unit": true,
            "declaration-block-semicolon-newline-after": "always",
            "declaration-block-no-duplicate-properties": true,
            "number-leading-zero": "never",
            "no-unknown-animations": true
        }
    },
    "editor.formatOnSave": false,
    "breadcrumbs.enabled": true
 }
```