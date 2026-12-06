# speech-styles

> **這個 repo 已搬家並封存，不再更新。**
>
> `wayne-style` 現在收錄在 [d9nielcoding/d9niel-tools](https://github.com/d9nielcoding/d9niel-tools)。新的安裝方式（Claude Code）：
>
> ```
> /plugin marketplace add d9nielcoding/d9niel-tools
> /plugin install d9niel-tools@d9niel-tools
> ```
>
> 裝好後的呼叫名稱是 `/d9niel-tools:wayne-style`（原本是 `/speech-styles:wayne-style`）。以下是搬家前的舊說明，僅供參考。

文體模仿 skill 集：把一段話改寫成特定的公開發言風格。所有 skill 都是**顯式呼叫**，不會自己跳出來。

## 安裝

Claude Code：

```
/plugin marketplace add d9nielcoding/speech-styles
/plugin install speech-styles@speech-styles
```

Cursor（沒有 plugin 機制，直接把 skill 目錄 symlink 或複製到 `~/.cursor/skills/`）：

```bash
git clone https://github.com/d9nielcoding/speech-styles ~/Repos/speech-styles
ln -s ~/Repos/speech-styles/plugins/speech-styles/skills/wayne-style ~/.cursor/skills/wayne-style
```

## 收錄的 skill

| Skill | 呼叫 | 說明 |
|---|---|---|
| [`wayne-style`](plugins/speech-styles/skills/wayne-style/SKILL.md) | `/speech-styles:wayne-style <情境或記者提問>`（Cursor：`/wayne-style`） | 「Wayne 體」（萬安體）：情緒定調 → 團隊處置 → 原則宣示 → 溫和收尾，四段跑完一件事都沒承諾。 |

### wayne-style 範例

> **輸入**：明天放不放颱風假？
>
> 其實，針對明天的天氣，那我們一直都是非常關注、非常重視。那當然，喔，市民朋友的安全，其實就是我們最優先的考量……
>
> （四段完整輸出見 SKILL.md）

旋鈕：情境不限市政（公司內部信、延期說明都行）、長度可壓成一段、濃度可「再廢一點」或「稍微實一點」。

## 邊界

這是文體模仿，產出是練習或諷刺作品。skill 本身不會替產出加上真實人物署名、官方版面或出處；要拿去哪用是使用者的事。

## 結構

```
.claude-plugin/marketplace.json       # Claude Code marketplace
plugins/speech-styles/
  .claude-plugin/plugin.json          # Claude Code plugin manifest
  plugin.json                         # Agent Plugins 1.0 manifest（同一份 skills/ 共用）
  skills/<name>/SKILL.md
```

兩份 manifest 的 `version` 要一起改。
