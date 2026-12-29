# MIT-NC² · 中文说明

[![License: MIT-NC²](https://img.shields.io/badge/License-MIT--NC%C2%B2-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Open weights welcome, except Anthropic models](https://img.shields.io/badge/Open_Weights-Welcome-16803c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Closed-weight foundation models prohibited](https://img.shields.io/badge/Closed_Models-Prohibited-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Anthropic models prohibited](https://img.shields.io/badge/Anthropic_Models-Prohibited-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md)

## 设计理念

我们公开代码，是为了让别人能自己运行、验证结果，并在此基础上继续开发。我们希望使用模型时也有同样的自由。只要能下载完整权重，即使厂商下线了某个版本的 API，社区仍然可以运行那个版本。

这个原则也适用于日常编程。哪怕只让闭源基础模型审查一个函数，我们仍然在依赖一个社区无法独立运行的模型。因此，即使关闭训练和日志记录，推理也在限制范围内。

我们还选择抵制 Anthropic。这项决定适用于 Anthropic 的所有模型，即使将来公开权重也不例外。

## 许可要点

拟议版本 1.0，条款见[英文模板](MIT-NC2.txt)。这是一份允许商业使用的自定义源码可见许可。

- Anthropic 及其受控实体、继承者和代表其行事的主体不获授权。即使未来 Claude 开放权重，也不得用它处理受保护材料。
- 其他厂商按基础模型的具体版本判断。公众可下载完整推理权重并独立运行的版本可以使用，例如符合条件的 Gemma。厂商另有闭源产品不影响判断。
- 本地和在线部署适用相同规则。不得通过代理、编程助手或检索系统把材料交给受禁模型。关闭留存也不例外。
- 按使用当时判断。计划日后开放权重，不能提前获得使用受保护材料训练闭源基础模型的许可。
- 可以公开托管和商业再分发。副本及修改版中受保护的部分须保留声明和限制。

采用时将模板复制为 LICENSE，填写年份和权利人，标明适用范围并保留第三方许可。发布模板本身不会改变其他项目的许可。

## 在你的 README 中使用许可徽章

```markdown
[![License: MIT-NC²](https://img.shields.io/badge/License-MIT--NC%C2%B2-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
```
