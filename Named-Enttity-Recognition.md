![](https://img.shields.io/badge/ARElight-0.24.0-purple.svg)

The following frameworks supported for performing NER in text:

# DeepPavlov

List of the [supported models](https://docs.deeppavlov.ai/en/master/features/models/NER.html#6.-Models-list).

Example of the parameters for `infer` script:
```bash
--ner-framework "deeppavlov" \
--ner-model-name "ner_ontonotes_bert" \
--ner-types "ORG|PERSON|LOC|GPE" \
```

# :hugs: Transformers

List of the [supported models](https://huggingface.co/models?library=transformers&other=named-entity-recognition&sort=downloads).

Example of the parameters for `infer` script:
```bash
--ner-framework="transformers" \
--ner-model-name "Babelscape/wikineural-multilingual-ner" \
--ner-types "ORG|PER|LOC|GPE" \
```
