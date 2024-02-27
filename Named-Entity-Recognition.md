![](https://img.shields.io/badge/ARElight-0.24.0-purple.svg)

The following frameworks supported for performing NER in text:

# DeepPavlov

* Source: https://github.com/nicolay-r/fast-ner
* List of the [supported models](https://docs.deeppavlov.ai/en/master/features/models/NER.html#6.-Models-list).
* Limitation: `Batch Size = 1`

Example of the parameters for `infer` script:
```bash
--ner-framework "deeppavlov" \
--ner-model-name "ner_ontonotes_bert" \
--ner-types "ORG|PERSON|LOC|GPE" \
```

# :hugs: Transformers

* List of the [supported models](https://huggingface.co/models?library=transformers&other=named-entity-recognition&sort=downloads).
* Limitation: `Batch Size = 1` due to the specifics of the AREkit API (see https://github.com/nicolay-r/AREkit/issues/535) 

Example of the parameters for `infer` script:
```bash
--ner-framework="transformers" \
--ner-model-name "Babelscape/wikineural-multilingual-ner" \
--ner-types "ORG|PER|LOC|GPE" \
```
