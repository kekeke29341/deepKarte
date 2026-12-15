# 模擬カルテの生成と要約

2016 年の研究コードです。カルテ文面は乱数と辞書から作った模擬データで、実患者のデータはありません。保守していません。Python 2 と、当時の Chainer / Flask を前提にしている箇所があります。

## 構成

| ディレクトリ | 役割 |
|---|---|
| `make_dataset/` | 類似患者の評価用に模擬カルテを生成する |
| `elastic_search/` | 検索インデックス向け |
| `flask/` | テキストボックス UI |
| `text_summarization/` | 要約モデル用の前処理と学習 |
| `patient_similarity/` | 患者類似度 |
| `Speech/` `Speech_UI/` | 音声カルテの実験 |
| `src/` `CI/` `DTM/` `RB/` `UI/` `view/` `wide_and_deep/` `data/` `shellscript/` | 実験ごとのスクリプトと生成物 |

## 当時の手順

模擬カルテ:

```bash
python make_dataset/es_sample_generate_validation_data.py NumberPatient INDEX_Name
```

Flask:

```bash
python flask/generate_textbox_html.py Speech/karte/karte_ep7.json
python flask/add_escape.py
python flask/app.py
```

要約データの変換:

```bash
python src/strip_n.py text_summarization/Raw_data/Formatted_Training_Data.tsv
python text_summarization/generate_data.py --input_dir=text_summarization/train --data_path=text_summarization/binary_train/NE109
python text_summarization/check_data.py --data_path=text_summarization/binary_train/NE109 --crc=4
```
