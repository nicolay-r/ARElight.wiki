## Russian Language :ru:

![](https://img.shields.io/badge/ARElight-0.24.0-purple.svg)

Infer sentiment attitudes from text file with further `D3JS`-based demo launch:
```bash
python3 -m arelight.run.infer  \
    --sampling-framework "arekit" \
    --ner-model-name "ner_ontonotes_bert_mult" \
    --ner-types "ORG|PERSON|LOC|GPE" \
    --terms-per-context 50 \
    --sentence-parser "ru" \
    --text-b-type "nli_m" \
    --tokens-per-context 128 \
    --bert-framework "opennre" \
    --batch-size 10 \
    --stemmer "mystem" \
    --pretrained-bert "DeepPavlov/rubert-base-cased" \
    --bert-torch-checkpoint "ra4-rsr1_DeepPavlov-rubert-base-cased_cls.pth.tar" \
    --backend "d3js_graphs" \
    --host 8000 \
    -o "output" \
    --from-files "<PATH-TO-TEXT-FILE>"
```

**Sentiment Analysis Pipeline:**
ARElight core is powered by [AREkit](https://github.com/nicolay-r/AREkit) framework,
responsible for raw text sampling.
To annotate objects in text, we use `BERT`-based models trained on
`OntoNotes5` (powered by [DeepPavlov](https://github.com/deeppavlovteam/DeepPavlov))
For relations annotation, we support 
[OpenNRE](https://github.com/thunlp/OpenNRE)
`BERT` models.
The default inference is pretrained BERT with transfer learning based on 
[RuSentRel](https://github.com/nicolay-r/RuSentRel)
and 
[RuAttitudes](https://github.com/nicolay-r/RuAttitudes)
collections, that were sampled and translated into English via 
[arekit-ss](https://github.com/nicolay-r/arekit-ss).


## Any Other Languages
It is possible to utilize `google-trans` API wrapper to launch inference from **any language** by transfering the knowledge towards the specific model in a following way and additional translation flags:
```bash
python3 -m arelight.run.infer  \
    ... # LIST OF PARAMETERS FROM YOUR PAST SCRIPT
    --translate-framework "googletrans" \
    --translate-entity "en:ru" \
    --translate-text "en:ru"
```
> **NOTE:** We separate translation of words in text and entities (the reason is to support different language for entities).