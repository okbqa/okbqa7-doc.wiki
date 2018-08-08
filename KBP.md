# Knowledge Base Population

## Goal
- Building a combined system by weaving models of each subtask
- Sharing datasets for Korean KBP tasks

### Member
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


<!--io format
현재 하고 있는 task definition-->

## Entity Linking & Discovery Module
### Introduction
The goal of Entity Linking & Discovery Module(ELD Module) is to find real world entities in text. In this section, we distinguish "entity" and "mention". Entity is a word sequence that represents real word object, and mention is a word sequence that can be entities.

ELD Module is composed of three minor modules: Entity Mention Detection, Entity Linking, and Entity Discovery Module.
 - Entity Mention Detection module aims to find all possible entities that points real world objects.
 - Entity Linking module links the mention that identified by Entity Mention Detection module to the specific entity in the target knowledge base.
 - Entity Discovery module determines mentions, which are not selected as entities from EL Module, as possible entity or just word sequence.

<!-- ### Training Dataset Format
We used silver standard, which was automatically generated from wikipedia dump file. It recognizes wikipedia page links as entity, and gets type from dbpedia ontology. With this entity text, we  -->

### Module I/O Format
ELD Module takes plain text as input and returns a json, which contains following properties. **All properties are case-sensitive.**
 - plain_text: Original text given as input
 - entity_tagged_text: Text with possible mentions marked as [mention]. A single space character follows after mention.
 - entities: List of entities. Entities are represented as dictionary.

#### Entity properties
 - name: Mention name
 - start_index: Start index of entity in plain text
 - end_index: End index of entity in plain text
 - type: PLOMT Type, which means Person, Location, Organization, Misc, and Time respectively.
 - score: Confidence score of mention, ranges between 0~1
 - index: Index of mention, sorted by start index. Start with 1.
 - e_type: One of ["entity", "discovered", "mention"]. 
 -- entity is tagged when EL module successfully linked this mention. 
 -- discovered is tagged when ED module predicted this mention as possible entity. 
 -- Otherwise, it is tagged "mention"
 - o_type: KB Ontology type list
#### Input example
```
Steve Jobs is founder of Apple Inc.
```
#### Output example
```
{
	"plain_text": "Steve Jobs is founder of Apple Inc.",
	"entity_tagged_text": "[Steve Jobs]  is founcer of [Apple Inc.] ",
	"entities": [
		{
			"name": "Steve Jobs",
			"start_index": 0,
			"end_index": 9,
			"type": "P",
			"score": 0.87,
			"index":1,
			"e_type": "ENTITY",
			"o_type": ["Person", "CEO"]
		},
		{
			"name": "Apple Inc.",
			"start_index": 25,
			"end_index": 34,
			"type": "O",
			"score": 0.79,
			"index":2,
			"e_type": "DISCOVERED",
			"o_type": ["Organization", "Company"]
		}
	]
}