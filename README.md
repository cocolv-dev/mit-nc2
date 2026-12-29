# MIT-NC² · No Claude, No Closed Models

[![License: MIT-NC²](https://img.shields.io/badge/License-MIT--NC%C2%B2-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Open weights welcome, except Anthropic models](https://img.shields.io/badge/Open_Weights-Welcome-16803c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Closed-weight foundation models prohibited](https://img.shields.io/badge/Closed_Models-Prohibited-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Anthropic models prohibited](https://img.shields.io/badge/Anthropic_Models-Prohibited-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md)

## Why MIT-NC²

We share code so others can run it, check our results and build on our work. We want the same freedom when we use a model. Downloadable weights let a community keep running a specific version even after the provider retires its API.

That principle also shapes how we use AI tools. Asking a closed-weight foundation model to review a single function still relies on a model the community cannot run independently. That is why the restriction covers inference even when training and logging are disabled.

We also choose to boycott Anthropic. That commitment applies to every Anthropic model, even if its weights become public.

## How the license works

Proposed version 1.0 · [English license template](MIT-NC2.txt)

This custom source-available license permits commercial reuse. It excludes
Anthropic and all Anthropic models, and restricts the use of covered work
with closed-weight foundation models from any provider.

| Example | Under this template |
| --- | --- |
| Run a publicly downloadable Gemma release locally | Allowed |
| Use the same release through a service that only routes to that model and respects the restrictions | Allowed |
| Send code to a closed-weight model with logging disabled | Prohibited |
| Run a future open-weight Claude release offline | Prohibited |
| Publish source on a public repository | Allowed |

Check the actual version and the model provider's terms. A promise to
publish weights later does not authorize training a currently closed model.

To adopt, copy the template into LICENSE, fill in the copyright line and
identify the materials you control. Preserve third-party notices. Anyone
may reproduce the template for review and adoption. This repository
publishes a template only and does not relicense any other project.

Inspired by [MITNC-1.0](https://github.com/the-shop/mitnc/tree/main/versions/MITNC-1.0).
This independent proposal is not standard MIT or OSI open source.

## License badge for your README

```markdown
[![License: MIT-NC²](https://img.shields.io/badge/License-MIT--NC%C2%B2-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
```
