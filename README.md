# Open Korean Historical Corpus — Character Frequency Tables

**한글 · 漢字 字频表 ｜ 한글·한자 글자 빈도표 ｜ ハングル・漢字 文字頻度表**

> [中文](#中文) | [English](#english) | [한국어](#한국어) | [日本語](#日本語)

---

## 中文

### 简介

本仓库提供基于 [Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) 生成的**韩文（한글）字频表**与**汉字（漢字）字频表**。

### 关于原始语料库

**Open Korean Historical Corpus** 是目前规模最大的开放许可韩语历史语料库：

| 项目 | 数值 |
|---|---|
| 文档总数 | 约 1,770 万篇 |
| 词符总量 | 约 51 亿 (5.1 billion tokens) |
| 来源档案馆 | 19 个 |
| 时间跨度 | 公元 7 世纪 — 2025 年（约 1,300 年） |

语料在语言和文字类型上具有高度多样性，涵盖：

- **韩语**：中世韩语、近代韩语、现代韩语、朝鲜语（北）
- **汉文**：古典汉文（Classical Chinese）
- **日语**
- **特殊书写体系**：吏读（Idu）、汉韩混用文（Hanja-Hangul mixed script）等

该语料库可用于：
- 韩语的历时定量分析
- 大语言模型（LLM）在历史韩语及多种韩文书写体系上的预训练或微调
- 历史 NLP、数字人文及韩语语言学研究

### 数据来源

- **原始数据集**：[anonymous-1501/Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus)（Hugging Face）
- **原始许可证**：CC BY-NC 4.0

### 文件说明

| 文件名 | 说明 |
|---|---|
| `hangul_freq.csv` | 韩文（한글）字符频率表 |
| `hanja_freq.csv` | 汉字（漢字）字符频率表 |

### 字段说明

| 字段 | 类型 | 说明 |
|---|---|---|
| `rank` | int | 频率排名 |
| `char` | str | 字符 |
| `codepoint` | str | Unicode 码位（如 `U+AC00`） |
| `count` | int | 出现次数（绝对频次） |
| `pmw` | float | 每百万词频次（per million words） |

### 数据示例

**hangul_freq.csv**（前 5 行）：

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 이 | U+C774 | 29257113 | 40714.35 |
| 2 | 하 | U+D558 | 27237502 | 37903.85 |
| 3 | 에 | U+C5D0 | 26435665 | 36788.01 |
| 4 | 는 | U+B294 | 23839986 | 33175.85 |
| 5 | 의 | U+C758 | 21120427 | 29391.30 |

**hanja_freq.csv**（前 5 行）：

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 之 | U+4E4B | 17717300 | 17166.70 |
| 2 | 一 | U+4E00 | 12234582 | 11854.37 |
| 3 | 十 | U+5341 | 9501469 | 9206.19 |
| 4 | 不 | U+4E0D | 9368134 | 9077.00 |
| 5 | 日 | U+65E5 | 8895352 | 8618.91 |

### 许可证

本仓库遵循 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 许可证，与原始数据集保持一致。

---

## English

### Overview

This repository provides **Hangul (한글)** and **Hanja (漢字)** character frequency tables generated from the [Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus).

### About the Source Corpus

The **Open Korean Historical Corpus** is a large-scale, openly licensed dataset created to address the lack of accessible data for Korean NLP and historical linguistics.

| Item | Value |
|---|---|
| Documents | ~17.7 million |
| Tokens | ~5.1 billion |
| Archives | 19 distinct sources |
| Time span | 7th century – 2025 (~1,300 years) |

The corpus is linguistically diverse, covering:

- **Korean**: Middle, Early Modern, Modern, and North Korean
- **Classical Chinese**
- **Japanese**
- **Under-represented scripts**: Korean-style Sinitic (Idu), Hanja-Hangul mixed script, etc.

Intended uses of the source corpus include:
- Quantitative diachronic analysis of the Korean language
- Pre-training or fine-tuning Large Language Models (LLMs) on historical and diverse Korean scripts
- Research in historical NLP, digital humanities, and Korean linguistics

### Data Source

- **Original dataset**: [anonymous-1501/Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) (Hugging Face)
- **Original license**: CC BY-NC 4.0

### Files

| File | Description |
|---|---|
| `hangul_freq.csv` | Hangul (한글) character frequency table |
| `hanja_freq.csv` | Hanja (漢字) character frequency table |

### Column Descriptions

| Column | Type | Description |
|---|---|---|
| `rank` | int | Frequency rank |
| `char` | str | Character |
| `codepoint` | str | Unicode code point (e.g. `U+AC00`) |
| `count` | int | Absolute occurrence count |
| `pmw` | float | Frequency per million words |

### Data Sample

**hangul_freq.csv** (first 5 rows):

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 이 | U+C774 | 29257113 | 40714.35 |
| 2 | 하 | U+D558 | 27237502 | 37903.85 |
| 3 | 에 | U+C5D0 | 26435665 | 36788.01 |
| 4 | 는 | U+B294 | 23839986 | 33175.85 |
| 5 | 의 | U+C758 | 21120427 | 29391.30 |

**hanja_freq.csv** (first 5 rows):

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 之 | U+4E4B | 17717300 | 17166.70 |
| 2 | 一 | U+4E00 | 12234582 | 11854.37 |
| 3 | 十 | U+5341 | 9501469 | 9206.19 |
| 4 | 不 | U+4E0D | 9368134 | 9077.00 |
| 5 | 日 | U+65E5 | 8895352 | 8618.91 |

### License

This repository is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), consistent with the original dataset.

---

## 한국어

### 개요

이 저장소는 [Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus)를 바탕으로 생성한 **한글 글자 빈도표**와 **한자(漢字) 글자 빈도표**를 제공합니다.

### 원본 말뭉치 소개

**Open Korean Historical Corpus**는 한국어 자연어 처리(NLP) 및 역사 언어학 연구를 위해 구축된 대규모 개방 라이선스 데이터셋입니다.

| 항목 | 수치 |
|---|---|
| 문서 수 | 약 1,770만 건 |
| 토큰 수 | 약 51억 (5.1 billion tokens) |
| 아카이브 출처 | 19곳 |
| 시간 범위 | 7세기 – 2025년 (약 1,300년) |

이 말뭉치는 언어 및 문자 유형에서 높은 다양성을 갖추고 있습니다:

- **한국어**: 중세 한국어, 근대 한국어, 현대 한국어, 북한어
- **한문**(Classical Chinese)
- **일본어**
- **소수 문자 체계**: 이두(吏讀), 한자-한글 혼용문 등

원본 말뭉치의 주요 활용 목적:
- 한국어의 통시적(diachronic) 정량 분석
- 역사 한국어 및 다양한 문자 체계에 대한 대규모 언어 모델(LLM) 사전학습·미세조정
- 역사 NLP, 디지털 인문학, 한국어학 연구

### 데이터 출처

- **원본 데이터셋**: [anonymous-1501/Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) (Hugging Face)
- **원본 라이선스**: CC BY-NC 4.0

### 파일 설명

| 파일명 | 설명 |
|---|---|
| `hangul_freq.csv` | 한글 글자 빈도표 |
| `hanja_freq.csv` | 한자(漢字) 글자 빈도표 |

### 필드 설명

| 필드 | 유형 | 설명 |
|---|---|---|
| `rank` | int | 빈도 순위 |
| `char` | str | 글자 |
| `codepoint` | str | 유니코드 코드 포인트 (예: `U+AC00`) |
| `count` | int | 출현 횟수 (절대 빈도) |
| `pmw` | float | 백만 어절당 빈도 (per million words) |

### 데이터 샘플

**hangul_freq.csv** (상위 5행):

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 이 | U+C774 | 29257113 | 40714.35 |
| 2 | 하 | U+D558 | 27237502 | 37903.85 |
| 3 | 에 | U+C5D0 | 26435665 | 36788.01 |
| 4 | 는 | U+B294 | 23839986 | 33175.85 |
| 5 | 의 | U+C758 | 21120427 | 29391.30 |

**hanja_freq.csv** (상위 5행):

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 之 | U+4E4B | 17717300 | 17166.70 |
| 2 | 一 | U+4E00 | 12234582 | 11854.37 |
| 3 | 十 | U+5341 | 9501469 | 9206.19 |
| 4 | 不 | U+4E0D | 9368134 | 9077.00 |
| 5 | 日 | U+65E5 | 8895352 | 8618.91 |

### 라이선스

이 저장소는 원본 데이터셋과 동일하게 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 라이선스를 따릅니다.

---

## 日本語

### 概要

本リポジトリは、[Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) に基づいて作成した**ハングル（한글）文字頻度表**と**漢字（漢字）文字頻度表**を提供します。

### 元コーパスについて

**Open Korean Historical Corpus** は、韓国語 NLP および歴史言語学の研究に向けて構築された大規模オープンライセンスデータセットです。

| 項目 | 数値 |
|---|---|
| 文書数 | 約 1,770 万件 |
| トークン数 | 約 51 億（5.1 billion tokens） |
| アーカイブ出典 | 19 箇所 |
| 時間範囲 | 7 世紀 〜 2025 年（約 1,300 年間） |

コーパスは言語・文字類型において高い多様性を持ちます：

- **韓国語**：中世韓国語、近世韓国語、現代韓国語、北朝鮮語
- **漢文**（Classical Chinese）
- **日本語**
- **希少な表記体系**：吏読（Idu）、漢字ハングル混用文など

元コーパスの主な用途：
- 韓国語の通時的（diachronic）定量分析
- 歴史的韓国語および多様な文字体系に対する大規模言語モデル（LLM）の事前学習・ファインチューニング
- 歴史 NLP、デジタル・ヒューマニティーズ、韓国語学研究

### データソース

- **元データセット**：[anonymous-1501/Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus)（Hugging Face）
- **元ライセンス**：CC BY-NC 4.0

### ファイル説明

| ファイル名 | 説明 |
|---|---|
| `hangul_freq.csv` | ハングル（한글）文字頻度表 |
| `hanja_freq.csv` | 漢字（漢字）文字頻度表 |

### フィールド説明

| フィールド | 型 | 説明 |
|---|---|---|
| `rank` | int | 頻度順位 |
| `char` | str | 文字 |
| `codepoint` | str | Unicode コードポイント（例：`U+AC00`） |
| `count` | int | 出現回数（絶対頻度） |
| `pmw` | float | 100 万語あたりの頻度（per million words） |

### データサンプル

**hangul_freq.csv**（上位 5 行）：

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 이 | U+C774 | 29257113 | 40714.35 |
| 2 | 하 | U+D558 | 27237502 | 37903.85 |
| 3 | 에 | U+C5D0 | 26435665 | 36788.01 |
| 4 | 는 | U+B294 | 23839986 | 33175.85 |
| 5 | 의 | U+C758 | 21120427 | 29391.30 |

**hanja_freq.csv**（上位 5 行）：

| rank | char | codepoint | count | pmw |
|---|---|---|---|---|
| 1 | 之 | U+4E4B | 17717300 | 17166.70 |
| 2 | 一 | U+4E00 | 12234582 | 11854.37 |
| 3 | 十 | U+5341 | 9501469 | 9206.19 |
| 4 | 不 | U+4E0D | 9368134 | 9077.00 |
| 5 | 日 | U+65E5 | 8895352 | 8618.91 |

### ライセンス

本リポジトリは、元データセットと同様に [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) ライセンスに従います。