# Goal
* To report performance evaluation of OKBQA workflows

# ToDo
* To make other modules ready for use.
* To evaluate workflows using NLQ50.
* To find reasonable evaluation data set.

# Members
* Jin-Dong Kim (Coordinator, Templator)
* Sang-Min An (Evaluator)
* Jiseong Kim (Controller)
* Andre Freitas (Disambigurator)

# 1st day progress
### More OKBQA modules
* [TGM] LODQA Templator - done
* [DM] Stargraph disambiguator
### Evaluation
* Evaluator web service URL

```
http://ws.okbqa.org:31999/evaluation
```

  * test-configuration.json

```json
{
  "language": "en",
  "data_url": "http://ws.okbqa.org/down/dbpedia_train_answers.json",
  "config": {
    "address": {
      "TGM": [
        "http://ws.okbqa.org:1515/templategeneration/rocknrole"
      ],
      "DM": [
        "http://ws.okbqa.org:2357/agdistis/run"
      ],
      "QGM": [
        "http://ws.okbqa.org:38401/queries"
      ],
      "AGM": [
        "http://ws.okbqa.org:7745/agm"
      ],
      "KB": [
        [
          "http://kbox.kaist.ac.kr:5889/sparql",
          "http://en.dbpedia2014.kaist.ac.kr"
        ]
      ]
    },
    "sequence": [
      "TGM",
      "DM",
      "QGM",
      "AGM"
    ],
    "timelimit": 100,
    "n" : 5
  }
}
```

  * curl command

```
curl -i -H "Content-Type:application/json" -d @test-configuration.json http://ws.okbqa.org:31999/evaluation
```
 