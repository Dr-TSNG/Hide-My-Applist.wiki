# 繁體中文 (Traditional Chinese)
HMA 使用上常見的問題，盡可能彙整，隨時會更新。

## 白名單黑名單有什麼區別
* 白名單建立完成後僅會顯示名單內勾選的應用
* 黑名單建立完成後僅會隱藏名單內勾選的應用


## 為什麼應用還是檢測到 ROOT
如果應用列表檢測器並未檢測到可疑項目，那就是應用檢測 ROOT 而不是檢測包名稱。

_HMA 僅隱藏包名，不是反檢測 ROOT_

## 為什麼 XPrivacyLua 或 Thanox 顯示可疑
* XPrivacyLua 移除後須手動移除資料夾`/data/system/xlua`
* Thanox 則是安裝最新版，如果是移除請手動刪除資料夾`/data/system/Thanox`

## 為什麼 Xposed hook 顯示可疑
請在 LSPosed 中選擇 `系統框架` 即可，其他應用不要選擇。


## syscall file detection 為什麼顯示紅色
目前 syscall file detection 攔截還未正式上線，僅在 CI 測試中進行，且 maps 掃描攔截暫時失效。

如不想安裝 CI 版的 HMA 則可以嘗試將檢測的應用進行`包名修改`或`隱藏`。

_如應用未提供此功能請不要到我們這裡回報_


## 為什麼某應用開啟隱藏後會閃退
1. 請將所有隱藏方式關閉後手動選擇隱藏方式進行測試。
2. 建立黑名單白名單進行測試。

# 简体中文 (Simplified Chinese)
HMA 使用上常见的问题，尽可能汇整，随时会更新。

## 白名单黑名单有什么区别
* 白名单建立完成后仅会显示名单内勾选的应用
* 黑名单建立完成后仅会隐藏名单内勾选的应用


## 为什么应用还是检测到 ROOT
如果应用列表检测器并未检测到可疑项目，那就是应用检测 ROOT 而不是检测包名称。

_HMA 仅隐藏包名，不是反检测 ROOT_

## 为什么 XPrivacyLua 或 Thanox 显示可疑
* XPrivacyLua 移除后须手动移除资料夹`/data/system/xlua`
* Thanox 则是安装最新版，如果是移除请手动删除资料夹`/data/system/Thanox`

## 为什么 Xposed hook 显示可疑
请在 LSPosed 中选择 `系统框架` 即可，其他应用不要选择。


## syscall file detection 为什么显示红色
目前 syscall file detection 拦截还未正式上线，仅在 CI 测试中进行，且 maps 扫描拦截暂时失效。

如不想安装 CI 版的 HMA 则可以尝试将检测的应用进行`包名修改`或`隐藏`。

_如应用未提供此功能请不要到我们这里回报_


## 为什么某应用开启隐藏后会闪退
1. 请将所有隐藏方式关闭后手动选择隐藏方式进行测试。
2. 建立黑名单白名单进行测试。