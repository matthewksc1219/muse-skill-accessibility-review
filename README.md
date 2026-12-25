# 無障礙審核 Accessibility Review

按 WCAG 2.2 AA 審核網頁、Web App 同設計稿嘅無障礙，適用於學習 App、公共資訊網站、長者模式同所有程式交付前驗收。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 按 WCAG 2.2 AA 審核網頁、Web App 同設計稿嘅無障礙，適用於學習 App、公共資訊網站、長者模式同所有程式交付前驗收。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/accessibility_review/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我按 WCAG 2.2 AA 審核呢個頁面，列出問題、嚴重程度同修正方法。」
- 「Check this checkout flow for keyboard, contrast and screen-reader issues.」

## 限制同安全邊界
- 審核結論只涵蓋實際檢查過嘅頁面同裝置；未真機驗證嘅項目會明示，唔會聲稱「已完美」。
- 唔收集私人資料，唔要求額外 API Key；第三方連線只喺用戶明確選用時先用。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

WCAG 2.2 AA accessibility review skill for web pages, web apps and design mockups, with evidence-based findings and fix priorities.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Check this checkout flow for keyboard, contrast and screen-reader issues.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
