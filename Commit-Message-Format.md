## Commit Message Format
Commit message 都包括三个部分：Header，Body 和 Footer。

```
<type>(<scope>): <subject>  ----> header
// 空一行
<body>
// 空一行
<footer>
```
- Header 是必需的，Body 和 Footer 可以省略
- Header部分只有一行，包括三个字段：type（必需）、scope（可选）和subject（必需）

### Type
- feat：新功能（feature）
- fix：修补bug
- docs：文档（documentation）
- style： 格式（不影响代码运行的变动）
- refactor：重构（即不是新增功能，也不是修改bug的代码变动）
- test：增加测试
- chore：构建过程或辅助工具的变动

### Subject
- 以动词开头，使用第一人称现在时，比如change，而不是changed或changes
- 第一个字母小写
- 结尾不加句号

### Example
我实现了一个 grid system 功能：
```
feat(grid): add bootstrap-like grid
```

我修复了一个 grid system 的 bug ：
```
fix(grid): fix xyz can't work
```