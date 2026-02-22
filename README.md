# Open Korean Historical Corpus Character Frequency
# 韩国历史开源语料库字频表

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

🌐 Languages: [English](#english) | [中文](#中文) | [한국어](#한국어) | [日本語](#日本語)

---

## English

### Introduction
This repository contains character frequency tables (Hanja and Hangul) generated from the [Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) (available on Hugging Face). It is designed to provide quick and accessible statistical baselines for researchers and developers.

### About the Original Corpus
The source dataset is a large-scale, openly licensed corpus created to address the lack of accessible data for Korean NLP and historical linguistics. 
* **Scale**: 17.7 million documents (5.1 billion tokens) compiled from 19 distinct archives.
* **Timeline**: Spans 1,300 years from the 7th century to 2025.
* **Linguistic Diversity**: Covers Middle, Early Modern, Modern, and North Korean, as well as Classical Chinese and Japanese. It is the first large-scale resource for under-represented writing systems like Korean-style Sinitic (Idu) and Hanja-Hangul mixed scripts.

### Files & Data Format
* `hangul_freq.csv`: Hangul character frequency table.
* `hanja_freq.csv`: Hanja (Chinese characters used in Korean) frequency table.

**Columns:**
* `rank`: Frequency rank.
* `char`: The character itself.
* `codepoint`: Unicode codepoint.
* `count`: Total occurrences in the 5.1 billion token corpus.
* `pmw`: Parts Per Million (Frequency per million tokens).

### License & Attribution
Derived from `anonymous-1501/Open-Korean-Historical-Corpus`. 
Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You are free to share and adapt the material for non-commercial purposes, provided you give appropriate credit.

---

## 中文

### 简介
本项目包含基于 Hugging Face 开源数据集 [Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) 生成的汉字（Hanja）与韩文（Hangul）字频表，旨在为研究人员和开发者提供便捷的统计基准。

### 关于原始语料库
该原始数据集是一个大规模、遵循开源协议的语料库，旨在解决韩国 NLP 和历史语言学研究中数据匮乏的问题。
* **规模**：包含来自 19 个独立档案库的 1770 万份文档（51 亿词元）。
* **时间跨度**：长达 1300 年（从公元 7 世纪至 2025 年）。
* **语言多样性**：涵盖中古韩语、近世韩语、现代韩语、朝鲜语，以及文言文和日语。它是首个针对“吏读（Idu）”和“汉韩混用文”等罕见书写系统的大规模开源资源。

### 文件与数据格式
* `hangul_freq.csv`：韩文字频表。
* `hanja_freq.csv`：汉字（韩文汉字）字频表。

**数据列说明：**
* `rank`：频率排名。
* `char`：字符。
* `codepoint`：字符的 Unicode 编码。
* `count`：在 51 亿词元语料库中的总出现次数。
* `pmw`：每百万字频次（Parts Per Million）。

### 许可协议与致谢
本数据派生自 `anonymous-1501/Open-Korean-Historical-Corpus`。
采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)（署名-非商业性使用 4.0 国际）协议进行授权。在给出适当署名且不用于商业目的的前提下，您可以自由分享和演绎本内容。

---

## 한국어

### 소개
이 레포지토리는 허깅페이스(Hugging Face)의 [Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) 데이터셋을 바탕으로 생성된 한글 및 한자 글자 빈도수 표를 제공합니다. 연구자와 개발자가 통계적 기준 자료로 쉽게 활용할 수 있도록 제작되었습니다.

### 원본 코퍼스 소개
원본 데이터셋은 한국어 NLP 및 역사 언어학을 위한 접근 가능한 데이터 부족 문제를 해결하기 위해 구축된 대규모 오픈 라이선스 코퍼스입니다.
* **규모**: 19개 아카이브에서 수집된 1,770만 개의 문서(51억 토큰) 포함.
* **시대적 범위**: 7세기부터 2025년까지 1,300년에 걸친 기록.
* **언어적 다양성**: 중세, 근대, 현대 한국어 및 북한어, 한문, 일본어를 포괄합니다. 이두(Idu) 및 국한문 혼용체와 같이 데이터가 부족했던 표기 체계를 위한 최초의 대규모 오픈 리소스입니다.

### 파일 및 데이터 형식
* `hangul_freq.csv`: 한글 빈도수 데이터.
* `hanja_freq.csv`: 한자 빈도수 데이터.

**컬럼 설명:**
* `rank`: 빈도수 순위.
* `char`: 글자.
* `codepoint`: 글자의 유니코드 코드포인트.
* `count`: 51억 토큰 코퍼스 내 총 출현 횟수.
* `pmw`: 백만 어절/글자당 출현 빈도 (Parts Per Million).

### 라이선스 및 출처
이 데이터는 `anonymous-1501/Open-Korean-Historical-Corpus`를 기반으로 제작되었습니다.
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (저작자표시-비영리 4.0 국제) 라이선스가 적용됩니다. 적절한 출처를 표기하고 상업적 목적으로 사용하지 않는 조건 하에 자유롭게 공유 및 변경할 수 있습니다.

---

## 日本語

### 概要
このリポジトリには、Hugging Face のデータセット [Open-Korean-Historical-Corpus](https://huggingface.co/datasets/anonymous-1501/Open-Korean-Historical-Corpus) から生成されたハングルおよび漢字の文字頻度表が含まれています。研究者や開発者が統計的な基準として手軽に利用できるように作成されました。

### オリジナルコーパスについて
元となるデータセットは、韓国語のNLPおよび歴史言語学における利用可能なデータの不足を解消するために構築された、大規模かつオープンライセンスのコーパスです。
* **規模**: 19の異なるアーカイブから収集された1770万の文書（51億トークン）。
* **対象期間**: 7世紀から2025年までの1300年間。
* **言語の多様性**: 中世、近世、現代の韓国語および北朝鮮の言語、さらには漢文や日本語を網羅しています。吏読（イデゥ）や漢字ハングル混じり文など、これまでデータが不足していた表記体系のための初の大規模オープンリソースです。

### ファイル構成とデータ形式
* `hangul_freq.csv`: ハングル文字頻度表。
* `hanja_freq.csv`: 漢字文字頻度表。

**列の説明：**
* `rank`: 頻度順位。
* `char`: 文字。
* `codepoint`: 文字の Unicode コードポイント。
* `count`: 51億トークンのコーパス内での総出現回数。
* `pmw`: 100万文字/単語あたりの出現頻度（Parts Per Million）。

### ライセンスと帰属
本データセットは `anonymous-1501/Open-Korean-Historical-Corpus` に基づいています。
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)（表示 - 非営利 4.0 国際）ライセンスの下で提供されています。適切なクレジットを表示し、営利目的で使用しないことを条件に、共有および翻案が許可されます。