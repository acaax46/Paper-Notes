# ICLR 2027 接收论文数据（OpenReview）

本目录保存从 [OpenReview](https://openreview.net/) 抓取的 ICLR 2027 全部**接收**论文（`Accept` 与 `Conditional Accept`）的结构化数据，包括摘要、评分、审稿意见、作者回复（rebuttal）及最终决定。

## 数据概览

- 来源：OpenReview API（ICLR.cc/2027/Conference）
- 抓取日期：2026-12-18（UTC）
- 决定总数：32,959
- 接收论文：**10,895** 篇
  - `Accept`：10,876 篇
  - `Conditional Accept`：19 篇
- 分页：364 页，每页 30 篇（最后一页 5 篇）
- 评审/讨论总量：33,777 条审稿意见、103,101 条作者回复（rebuttals）、23,920 条公开评论、10,895 条 meta review
- 评分范围：1–4，全部审稿均分 2.86

## 目录结构

```
data/ICLR2027/
├── README.md
├── manifest.json                  # 数据统计、完整性校验结果、每页大小与 SHA-256
├── pages/
│   ├── page-0001.json             # 第 1 页（30 篇论文）
│   ├── ...
│   └── page-0364.json             # 第 364 页（5 篇论文）
└── checkpoints/
    ├── pages_progress.json        # 分页抓取进度（页码 → 文件、篇数）
    └── decisions_progress.json    # 32,959 条 decision 原始索引与 10,895 条接收索引
```

## 分页文件格式（`pages/page-XXXX.json`）

顶层字段：

| 字段 | 说明 |
| --- | --- |
| `schemaVersion` | 数据格式版本，当前为 `2` |
| `page` | 页码（从 1 开始） |
| `pageSize` | 每页论文数（30） |
| `totalPages` | 总页数（364） |
| `totalPapers` | 接收论文总数（10895） |
| `generatedAt` | 页面抓取时间（ISO 8601，UTC） |
| `normalizedAt` | 归一化时间（ISO 8601，UTC） |
| `papers` | 该页论文数组 |

每篇论文（`papers[]`）主要字段：

- 基本信息：`id`（投稿编号）、`number`、`forum`（OpenReview forum id，论文链接为 `https://openreview.net/forum?id=<forum>`）、`title`、`abstract`、`keywords`、`tldr`、`primaryArea`、`venue`、`venueId`、`openreviewUrl`、`pdfUrl`、`supplementaryUrl`、`bibtex`、`submission`（OpenReview 原始投稿 note）、`otherNotes`、`missingSubmission`、`page`
- 最终决定：`decision`（`Accept` / `Conditional Accept`）、`decisionDate`、`decisionDetails`（`decision`、`comment`、`title`、`noteId`、`cdate`、`date`、`signatures`）
- 评分汇总：`ratings`（各审稿人数值评分）、`averageRating`、`ratingStats`（`reviewCount`、`numericCount`、`average`、`min`、`max`）、`dimensionAverages`（`confidence`、`soundness`、`presentation`、`informativeness` 均分）
- 审稿意见：`reviews[]`，每条含 `id`、`index`、`reviewer`、`signatures`、`cdate`、`date`、`rating`/`ratingRaw`、`confidence`/`confidenceRaw`、`soundness`/`soundnessRaw`、`presentation`/`presentationRaw`、`informativeness`/`informativenessRaw`、`paperSummary`、`criticalStrengths`、`criticalWeaknesses`、`questionsForAuthors`、`flagForEthicsReview`
- 讨论与回复：`comments[]`（非作者公开评论）、`rebuttals[]`（作者评论/回复），每条含 `id`、`forum`、`replyto`、`replyToType`、`signatures`、`roles`、`isAuthor`、`cdate`、`date`、`title`、`comment`（其余内容在 `extraContent`）；`reviewCount`、`rebuttalCount`、`commentCount` 为对应计数
- Meta Review：`metaReview`（`id`、`forum`、`text`、`signatures`、`roles`、`cdate`、`date`）

## `manifest.json`

- `dataset`：数据集摘要与完整性标志（`complete: true`）
- `validation`：完整性校验结果（缺失、重复、未匹配等计数全部为 0）
- `totals`：审稿、回复、评论、meta review 及评分合计
- `files`：进度文件与分页目录的相对路径
- `pages[]`：每页的 `file`、`papers`、`bytes`、`sha256`，可用于校验文件完整性

## `checkpoints/`

- `pages_progress.json`：页码映射到 `{ file, papers }` 及 `done` 状态
- `decisions_progress.json`：`totalCount`、`tally` 及 `accepted`（以 forum 为键，值为 `{ forum, number, decision, decisionNoteId, decisionDate, comment }`）

## 说明

- 仅包含最终决定为 `Accept` / `Conditional Accept` 的论文，不包含拒稿论文。
- 评分与审稿内容保持 OpenReview 原始语义；时间戳为毫秒时间戳或 ISO 8601（UTC）。
- 数据按每页 30 篇分片保存，便于增量读取并避免单文件过大。
