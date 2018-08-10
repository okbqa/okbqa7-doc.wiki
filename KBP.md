# Knowledge Base Population

## Goal
- Building a combined system by weaving models of each subtask
- Sharing datasets for Korean KBP tasks

### Member
- Andre Freitas
- Eun-kyung Kim
- Sangha Nam
- Sooji Yoon
- Minho Lee
- Giyeon Shin
- Sukhyun Nam

### Benchmark dataset with description
- https://github.com/machinereading/okbqa-7-task4/

### Minutes (18.08.07-08)
[Google doc](https://docs.google.com/document/d/1aVZXa2KmplcXsMRgYABjW2i9Cw9HcXtYRXcoY3jjgg4/edit)

## Entity Linking & Discovery Module
### Introduction
The goal of Entity Linking & Discovery Module(ELD Module) is to find real world entities in text. In this section, we distinguish "entity" and "mention". Entity is a word sequence that represents real word object, and mention is a word sequence that can be entities.

ELD Module is composed of three minor modules: Entity Mention Detection, Entity Linking, and Entity Discovery Module.
 - Entity Mention Detection module aims to find all possible entities that points real world objects.
 - Entity Linking module links the mention that identified by Entity Mention Detection module to the specific entity in the target knowledge base.
 - Entity Discovery module determines mentions, which are not selected as entities from EL Module, as possible entity or just word sequence.

### Module I/O Format
ELD Module takes plain text as input and returns a json, which contains following properties. **All properties are case-sensitive.**
 - plain_text: Original text given as input
 - entity_tagged_text: Text with possible mentions marked as [mention]. A single space character follows after mention.
 - entities: List of entities and mentions. Entities are represented as dictionary.

#### Entity/Mention properties
Entity and mention shares same properties.
 - name: Entity text in surface form
 - entity: Entity text in KB entity form
 - start_index: Start index of entity in plain text
 - end_index: End index of entity in plain text
 - type: One of `["P", "L", "O", "M", "T"]`, which means Person, Location, Organization, Misc, and Time respectively.
 - score: Confidence score of entity, ranges between 0~1
 - id: Index of entity, sorted by start index. Start with 1.
 - e_type: One of `["entity", "discovered", "mention"]`. 
 -- "entity" is tagged when EL module successfully linked this mention. 
 -- "discovered" is tagged when ED module predicted this mention as possible entity.
 -- Otherwise, it is tagged "mention"
 - o_type: KB Ontology type list
#### Input example
```
Jobs is founder of Apple Inc. He is born in San Francisco.
```
#### Output example
```
{
	"plain_text": "Jobs is founder of Apple. He is born in San Francisco",
	"entity_tagged_text": "[Jobs]  is founder of [Apple] . He is born in [San Francisco] .",
	"entities": [
		{
			"name": "Jobs",
			"entity": "Steve_Jobs"
			"start_index": 0,
			"end_index": 10,
			"type": "P",
			"score": 0.87,
			"id": 1,
			"e_type": "entity",
			"o_type": ["Person", "CEO"]
		},
		{
			"name": "Apple",,
			"entity": "Apple_Inc.",
			"start_index": 25,
			"end_index": 30,
			"type": "O",
			"score": 0.79,
			"id": 2,
			"e_type": "discovered",
			"o_type": ["Organization", "Company"]
		},
		{
			"name": "San Francisco",
			"entity": "San_Francisco",
			"start_index": 46,
			"end_index": 59,
			"type": "L",
			"score": 0.95,
			"id": 3,
			"e_type": "entity",
			"o_type": ["City", "Location"]
		}
	]
}
```
 

## Coreference Resolution Module

### Introduction

Pronoun Detection and Coreference Resolution Module aims to find all pronouns and groups same entities and pronouns that points real world objects. In this module, we distinguish all pronouns in given text and this module verifies that entities and pronouns refer to the same.

### Pronoun Detection

#### Input
- plain_text: Original text given as input
- entity_tagged_text: Text with possible mentions marked as [mention]. A single space character follows after mention.
- entities: List of entities. Entities are represented as dictionary.

#### Output
- plain_text: Original text given as input
- entity_pronoun_tagged_text : Test with possible mentions and pronouns marked as [mention or pronoun].
- entities: List of entities.
- pronouns: List of pronouns.

##### entities properties

- name: Mention or Pronoun name
- start_index: Start index of entity in plain text
- end_index: End index of entity in plain text
- type: PLOMT Type, which means Person, Location, Organization, Misc, and Time respectively.
- score: Confidence score of mention, ranges between 0~1
- index: index of mention, sorted by start index. Start with 1.
- e_type: "entity", "mention", "discovered"
- o_type : Knowledge Ontology Type List

##### pronouns properties

- name: Pronoun name
- start_index: Start index of entity in plain text
- end_index: End index of entity in plain text
- index: index of mention, sorted by start index. Start with 1.


### Coreference Resolution Module

#### Input (same as pronoun detection module output)
- Pronouns
- Entities
- plain_text
- entity_pronoun_tagged_text

#### output
- plain_text
- entity_pronoun_tagged_text
- pronoun-entity_exchanged_text: text converted to entity referenced by pronoun
- pronouns : a list of pronouns
- entities : a list of entities 

##### entities properties:
- name: Mention name
- start_index: Start index of entity in plain text
- end_index: End index of entity in plain text
- type: PLOMT Type, which means Person, Location, Organization, Misc, and Time respectively.
- index: index of mention, sorted by start index. Start with 1.
- coref_group_number : Index grouped by coreference resolution
- score: Confidence score of mention, ranges between 0~1
- coref_score: Confidence score of coreference group, ranges between 0~1
- e_type: "entity", "mention", "discovered"
- o_type : Knowledge Ontology Type List

##### pronoun properties:
- name: Pronoun name
- start_index: Start index of entity in plain text
- end_index: End index of entity in plain text
- index: index of mention, sorted by start index. Start with 1.
- coref_group_number : Index grouped by coreference resolution
- score: Confidence score of pronouns ranges between 0~1


#### Input example

```

{
	"plain_text": "Steve Jobs is founder of Apple. He is born in San Francisco",
	"entity_pronoun_tagged_text": "[Steve Jobs]  is founder of [Apple]. [He] is born in [San Francisco].",
	"pronoun-entity_exchanged_text": "[Steve Jobs] is founder of [Apple]. [Steve Jobs] is born in [San Francisco]."
	"pronouns": [
		{
			"name": "He",
			"start_index": 36,
			"end_index": 38,
			"index": 1,
			"score": 1.00,
			"coref_group_number": 0,
			"coref_score": 0.96
		}
	]
	"entities": [
		{
			"name": "Steve Jobs",
			"start_index": 0,
			"end_index": 10,
			"type": "P",
			"score": 0.87,
			"index": 1,
			"e_type": "entity",
			"o_type": ["Person", "CEO"],
			"coref_group_number" : 0,
			"coref_score": -1
		},
		{
		    "name": "Apple",
			"start_index": 25,
			"end_index": 30,
			...
}


```

#### Output

```
{
	"plain_text": "Steve Jobs is founder of Apple Inc. He is ...",
	"entity_pronoun_tagged_text": "[Steve Jobs]  is founder of [Apple Inc.] [He] is ...",
	"pronoun-entity_exchanged_text": "[Steve Jobs] is founder of [Apple Inc.] [Steve Jobs] is ..."
	"entities": [
		{
			"name": "Steve Jobs",
			"start_index": 0,
			"end_index": 10,
			"type": "P",
			"score": 0.87,
			"index": 1,
			"e_type": "entity",
			"o_type": ["Person", "CEO"]
			"coref_group_number" : 0
		},
		{
			"name": "Apple Inc.",
			"start_index": 25,
			"end_index": 35,
			"type": "O",
			"score": 0.79,
			"index": 2,
			"e_type": "discovered",
			"o_type": ["Organization", "Company"],
			"coref_group_number" : 1
		}, ...
	],
	"pronouns": [
		{
			"name": "He",
			"start_index": 36
			"end_index": 38,
			"index": 1
			"coref_group_number": 0
			"score": 0.93
		}, ...
	]
			
		
}
```


## Relation Extraction
### Introduction
Relation Extraction aims to extract the semantic relationship between two entities.

### Training & Test Dataset Format
For training, it needs distantly supervised dataset. Each line contains a sentence, a relation and sentence IDs. The sentence tagged with a head entity, a tail entity, and the remaining entities.
- Training: DS labeled sentence file (.csv)
	- Tag of head entity: <e1>entity_name</e1>
	- Tag of tail entity: <e2>entity_name</e2>
	- The remaining entities in the sentence: [entity_name]
	- Sentence IDs: It needs sentence IDs. The sentence IDs contains a document id, a paragraph index and a sentence index.
- Test: The format of test dataset is same as training dataset
Training & Test example
```
[야마베_역] ()은 [일본]  <e2>홋카이도</e2>  [후라노_시] 에 있는 <e1>홋카이도_여객철도</e1>  [네무로_본선] 의 [철도역] 이다.,locationCity,779989,1,2779556
"<e1>김필_(배우)</e1> (본명은 [김성태_(1958년)] , [1972년]  [4월_24일]  ~ )은 <e2>대한민국</e2> 의 [배우] 이다",nationality,500966,1,2183222
다마에 역()은 [일본]  [야마구치_현]  [하기_시] 에 [위치_(잡지)] 한 <e2>서일본_여객철도</e2>  <e1>산인_본선</e1> 의 [철도역] 이다.,operatedBy,1070795,1,3280217
```

### Extracting Knowledge from Data
For extracting knowledge from data, Each line contains a sentence and sentence IDs. The sentence tagged with entities, and the sentence IDs are a document id, a paragraph index, and a sentence index.
- Input: Entity boundary tagged sentence file (.tsv)
	- Tag of each entity: [entity]
- Output: Two files(_one, _all) (.tsv). _all is extracting all triples from one sentence and _one is extracting top one triple from one sentence. In each file, each line contaions triple(head entity, relation, tail entity), a score from relation extraction.
##### Input
```
오스트레일리아청개구리(Australian green tree frog)는 [오스트레일리아] 와 뉴기니 [원산시] 의 청개구리과에 [속_(생물학)] 한 청개구리의 일종이다.	0	1	1
[미국] 과 [뉴질랜드] 에도 외래종으로 흘러들어 갔는데, [뉴질랜드] 에서는 멸종된 것으로 여겨진다.	0	1	2	
학명 명명자 [존_화이트_(스쿼시_선수)] 의 이름을 따 화이트청개구리(White's tree frog), 특유의 생김새에서 유래한 시무룩청개구리(dumpy tree frog) 등의 별명이 있으며, 학명은 리토리아 카에룰레아(Litoria caerulea)이다.	0	1	3
```
##### Output_one
```
정현_(테니스_선수)      birthPlace      미국    .       0.44343969225883484     세계랭킹 23위인 [정현_(테니스_선수)] 은 26일(한국 시각) [미국]   [조지아_주]  [애틀랜타] 에서 벌어진 남자프로테니스(ATP) 투어 [BB&T 애틀랜타오픈_남자단식_2회전] 에서 세계랭킹 65위에 위치한 [테일러_프리츠]  ([미국] )를 2-0(6-4, 7-6<7-5>)으로 꺾고 8강전에 진출했다.       0       0       2
정현_(테니스_선수)      birthPlace      조지아_주       .       0.45955774188041687     세계랭킹 23위인 [정현_(테니스_선수)] 은 26일(한국 시각 ) [미국]  [조지아_주]  [애틀랜타] 에서 벌어진 남자프로테니스(ATP) 투어 [BB&T 애틀랜타오픈_남자단식_2회전] 에서 세계랭킹 65위에 위치한 [테일러_ 프리츠] ([미국] )를 2-0(6-4, 7-6<7-5>)으로 꺾고 8강전에 진출했다.       0       0       2
미국    largestCity     조지아_주       .       0.48024287819862366     세계랭킹 23위인 [정현_(테니스_선수)] 은 26일(한국 시각) [미국]  [조지 아_주]  [애틀랜타] 에서 벌어진 남자프로테니스(ATP) 투어 [BB&T 애틀랜타오픈_남자단식_2회전] 에서 세계랭킹 65위에 위치한 [테일러_프리츠] ([미국]  )를 2-0(6-4, 7-6<7-5>)으로 꺾고 8강전에 진출했다.      0       0       2
```
##### Output_all
```
대한민국        activeYearsStartYear    테니스  .       1.1674317068610662E-9   마침내 돌아온 [대한민국]  [테니스]   '간판' [정현_(테니스_선수 )] (22·[한국체육대학교] )이 복귀전에서 승리를 수확했다. 0       0       1
대한민국        address 테니스  .       0.001563664642162621    마침내 돌아온 [대한민국]  [테니스]   '간판' [정현_(테니스_선수)] (22·[한국체육 대학교] )이 복귀전에서 승리를 수확했다. 0       0       1
대한민국        administrativeDistrict  테니스  .       3.5618718357000034E-6   마침내 돌아온 [대한민국]  [테니스]   '간판' [정현_(테니스_선수 )] (22·[한국체육대학교] )이 복귀전에서 승리를 수확했다. 0       0       1
```


## Open Information Extraction

### Goal
- Integrate an existing Open IE system (Graphene) into the KBP workflow.

### Contact
- Andre Freitas


## Open IE Service

### Introduction
The Open Information Extraction seeks to extract a lighttweight semantic representation out of complex sentences. This lightweight semantic representation corresponds to a graph (set of triples) with a set of associated contextual categories. 

### Module I/O Format

#### Parameters

Endpoint: /relationExtraction/text

Returns the JSON-serialized versions of the `ExContent` class or a textual representation depending on the value of the `Accept` header in the POST request:
* `Accept: application/json`: returns JSON-serialized versions of `ExContent`
* `Accept: text/plain`: returns a textual representation specified by the `format` parameter

* **text**: The input text (mandatory). 
* **doCoreference**: Specifies whether coreference should be executed before the simplification (true/false).
* **isolateSentences**: Specifies whether the sentences from the input text should be processed individually (This will not extract relationships that occur between neighboured sentences). Set **true**, if you run Graphene over a collection of independent sentences and **false** for a full coherent text (true/false).
* **format**: Specifies which textual representation should be returned:
    * `DEFAULT`: The default RDFNL format
    * `DEFAULT_RESOLVED`: The resolved default RDFNL format
    * `FLAT`: The flat RDFNL format
    * `FLAT_RESSOLVED`: The flat resolved RDFNL format
    * `RDF`: The RDF N-Triples format

#### Input example
```
In 2008, at a church in Hawaii, John married Michelle.

```

#### Supporting curl command
```
curl -X POST -H "Content-Type: application/json"  -d '{"text": "In 2008, at a church in Hawaii, John married Michelle.", "doCoreference": "false", "isolateSentences": "false", "format": "DEFAULT"}' -H "Accept: text/plain" "http://ws.okbqa.org:8080/relationExtraction/text"

```


#### Default RDFNL Output

```
1549b84b44d14bcb8a5f061af4685c0f	0	John	married	Michelle
	S:TEMPORAL	in 2008 .
	S:SPATIAL	at a church in Hawaii .

```
#### RDF Output

```
_:73775be8a1924e4babde4ba741d039f9 <http://lambda3.org/graphene/sentence#original-text> "In 2008 , at a Church in Hawaii , John married Michelle ."^^<http://www.w3.org/2001/XMLSchema#string> .

_:73775be8a1924e4babde4ba741d039f9 <http://lambda3.org/graphene/sentence#has-extraction> _:1124cf11c5d040318adefae50dcb75e6 .
_:1124cf11c5d040318adefae50dcb75e6 <http://lambda3.org/graphene/extraction#extraction-type> "VERB_BASED"^^<http://www.w3.org/2001/XMLSchema#string> .
_:1124cf11c5d040318adefae50dcb75e6 <http://lambda3.org/graphene/extraction#context-layer> "0"^^<http://www.w3.org/2001/XMLSchema#integer> .
_:1124cf11c5d040318adefae50dcb75e6 <http://lambda3.org/graphene/extraction#subject> <http://lambda3.org/graphene/text#John> .
_:1124cf11c5d040318adefae50dcb75e6 <http://lambda3.org/graphene/extraction#predicate> <http://lambda3.org/graphene/text#married> .
_:1124cf11c5d040318adefae50dcb75e6 <http://lambda3.org/graphene/extraction#object> <http://lambda3.org/graphene/text#Michelle> .

_:1124cf11c5d040318adefae50dcb75e6 <http://lambda3.org/graphene/extraction#S-TEMPORAL> <http://lambda3.org/graphene/text#in+2008+.> .
_:1124cf11c5d040318adefae50dcb75e6 <http://lambda3.org/graphene/extraction#S-SPATIAL> <http://lambda3.org/graphene/text#at+a+church+in+Hawaii+.> .

<http://lambda3.org/graphene/text#John> <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "John"^^<http://www.w3.org/2001/XMLSchema#string> .
<http://lambda3.org/graphene/text#married> <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "married"^^<http://www.w3.org/2001/XMLSchema#string> .
<http://lambda3.org/graphene/text#Michelle> <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "Michelle"^^<http://www.w3.org/2001/XMLSchema#string> .
<http://lambda3.org/graphene/text#in+2008+.> <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "in 2008 ."^^<http://www.w3.org/2001/XMLSchema#string> .
<http://lambda3.org/graphene/text#at+a+Church+in+Hawaii+.> <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "at a church in Hawaii ."^^<http://www.w3.org/2001/XMLSchema#string> .

```