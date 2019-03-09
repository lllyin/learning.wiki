### 贴图
图在此，如果觉得不好看，缘尽于此，不必在往下看了。
![vscode](http://wx1.sinaimg.cn/large/a79b64e6gy1g0wyum0kjvj217h0u0tgt.jpg)


### 必要的拓展
- ESlint 
- Auto Close Tag
- Auto Rename Tag
- Bookmarks
- Flow Language Support
- GitLens — Git supercharged
- Import Cost
- Material Theme
- Path Intellisense
- Prettier - Code formatter
- VSCode Great Icons
- ES7 React/Redux/GraphQL/React-Native snippets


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
    "prettier.singleQuote": true,
    "prettier.trailingComma": "all",
    "prettier.printWidth": 120,
    "editor.tabSize": 2,
    "javascript.validate.enable": false,
    "flow.useNPMPackagedFlow": false,
    "files.autoSave": "onFocusChange",
    "debug.console.fontSize": 13,
    "terminal.integrated.fontSize": 13,
    "workbench.colorTheme": "Material Theme Palenight",
     // Controls the font family.
    //  "editor.fontFamily": "Operator Mono",
     // Controls the line height. Use 0 to compute the lineHeight from the fontSize.
     "editor.lineHeight": 24,
     // Enables font ligatures
     "editor.fontLigatures": true,
     // Controls if file decorations should use badges.
     "explorer.decorations.badges": false
 }

```