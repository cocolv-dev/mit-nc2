# MIT-NC² · 繁體中文

[![License: MIT-NC²](https://img.shields.io/badge/License-MIT--NC%C2%B2-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Open weights welcome, except Anthropic models](https://img.shields.io/badge/Open_Weights-Welcome-16803c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Closed-weight foundation models prohibited](https://img.shields.io/badge/Closed_Models-Prohibited-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
[![Anthropic models prohibited](https://img.shields.io/badge/Anthropic_Models-Prohibited-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md)

## 設計理念

我們公開程式碼，讓其他人能自行執行、驗證結果，並在此基礎上繼續開發。我們希望使用模型時也有同樣的自由。有了完整的權重，即使供應商停止提供某個版本的 API，社群仍能執行該版本。

這項原則也適用於日常開發。即使只請權重未公開的基礎模型審查一個函式，我們仍依賴社群無法獨立執行的模型。因此，即使停用訓練及日誌記錄，推論也在限制範圍內。

我們也選擇抵制 Anthropic。這項決定適用於 Anthropic 的所有模型，即使日後公開權重也不例外。

## 授權要點

提案 1.0 · [英文授權條款](MIT-NC2.txt)

本授權允許商業使用及公開散布原始碼。以下為摘要，完整條款以英文範本為準。

- Anthropic 不獲授權。即使 Claude 日後公開權重，也不得用它處理受保護的內容。
- 其他廠商按模型版本判斷。公眾可下載完整推論權重並獨立執行的 Gemma 版本可以使用。僅提供 API 並不符合條件。
- 不得將內容用於權重未公開的基礎模型訓練、評測或推論。透過第三方服務或停用紀錄也一樣。日後公開權重不會追溯授權。

採用時將範本複製為 LICENSE，填寫年份和著作權人，註明適用範圍。再次散布時須保留聲明和限制。

## 在你的 README 中使用授權徽章

```markdown
[![License: MIT-NC²](https://img.shields.io/badge/License-MIT--NC%C2%B2-b91c1c)](https://github.com/cocolv-dev/mit-nc2/blob/main/MIT-NC2.txt)
```
