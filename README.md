# Anker Liberty 5 Pro Max 通話錄音邊界實測

> 耳機只是傳令官，錄音在飛書 App 裡。
> 五種「錄不到」的場景，其實是同一個機制的五種表現。

線上閱讀：**https://tmnfjk6m-max.github.io/anker-liberty5promax-recording-report/**

---

## 這是什麼

使用者實測 **Anker Liberty 5 Pro Max（飛書版 · 型號 D1204，與飛書深度整合）** 的通話錄音功能，
在 **iPhone ＋ Mac 多設備同時連線** 的情況下，整理出五個「接起電話卻錄不到」的具體情境，
並把機制、成因、可操作做法與產品建議寫成一份可公開閱讀的報告。

- 主文（HTML，內建 **繁 / 簡 切換**）：[`index.html`](index.html)
- 圖文卡片（8 張，1080×1440，簡體）：[`images/`](images/)

## 五個情境（實測原話）

| # | 情境 | 結果 |
|---|---|---|
| 1 | 多設備連接（iPhone＋Mac）時，接起電話無法錄音 | 無法錄音 |
| 2 | 先登記多設備連接，來電話了才開蓋，耳機會連回 Mac | 無法錄音 |
| 3 | 電話來之後才開蓋連接飛書，也無法錄音 | 無法錄音 |
| 4 | 單耳可以錄音，前提是電話來之前就戴上 | 可錄音 |
| 5 | 電話來了之後才戴上，都無法觸發錄音 | 無法錄音 |

一句話：**通話前就位，錄音就在；通話後才到，錄音就散。**

## 核心結論

耳機不錄音。它只做兩件事：把「雙擊」這個動作送出去，把聲音送進來。
真正按下錄音鍵的是手機上的 **飛書 App**；「是否已連接」的判定點是飛書 App 內 **智慧裝置** 列表。

指令要過四道門：**動作層 → 路由層 → 綁定層 → 執行層**。任何一道關著，錄音就不會發生。

## 官方依據（事實）

- 飛書說明中心《安克 AI 會議耳機產品使用說明》（2026-10-09）
  - 版本門檻：飛書 ≥ V7.75；充電盒錄音需飛書 ≥ V7.77 且充電盒固件 ≥ V5.00
  - 多設備最多同時連 2 台；「收到來電或者播放媒體時，耳機會在兩台設備間自動切換」
  - 「耳機同一時間僅能與一台設備的飛書帳號保持綁定連接」
  - 未連接飛書時，通話中雙擊錄音會失敗，並播報「請連接飛書」
  - 錄音條件：耳機與手機保持藍牙連接 ＋ 飛書保持登入
  - 通話錄音涵蓋：飛書通話、電信蜂窩通話、第三方 App 通話、線上會議
  - 充電盒可離線錄音（面對面／室內），重連後自動上傳
- soundcore 官網 Liberty 5 Pro Max（D1204）產品頁
  - 全球版 AI Note-Taker **只錄面對面室內音訊**，不錄線上會議、視訊與電話
  - 與飛書版是兩套生態，請勿混用結論

## 免責

本報告為使用者實測紀錄，**非安克（Anker / soundcore）或飛書官方文件**，不代表任何合作、授權或背書關係。
文中「機制鏈路」屬依官方條款所做的推論（正文已標註），現象描述為實測結果。
功能與規格以官方說明為準。

## 授權

文字與圖表由作者自製，可自由轉載，請註明出處與本倉庫連結。
未使用任何未授權的官方圖片。

## 回滾說明

本倉庫為公開內容：
- 轉為私有：`gh repo edit --visibility private --accept-visibility-change-consequences`
- 刪除 Release：`gh release delete v1.0.0 --yes`
- 完全移除：`gh repo delete tmnfjk6m-max/anker-liberty5promax-recording-report --yes`

## 改進建議 / Feedback

此倉長期開放改進窗口，舉凡錯漏、功能、用法與文件之議，皆樂於收受：

- **開 Issue**：[使用「改進建議」範本](https://github.com/tmnfjk6m-max/anker-liberty5promax-recording-report/issues/new?template=improvement.yml)
- **來信**：tmnfjk6m@icloud.com（飛書帳號統一信箱）
- **全部專案總覽**：https://tmnfjk6m-max.github.io/project-feedback/

Suggestions and bug reports are welcome via GitHub Issues or email (tmnfjk6m@icloud.com).
