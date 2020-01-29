Which parts of a sentence should become Concept? Relation? PathRelevant? NonRelevant? Which 'lexical representations' (lexreps) serve as attribute markers and what is their scope? The answers to these questions vary per language, but there are some basic guidelines.

## Entities


## Attributes
Currently implemented attributes are Negation, Sentiment, Time/Frequency/Duration and Measurement. Certainty will be added in the near future. Not all attributes are supported in all languages.

Overview:
| NEGATION | SENTIMENT         | TIME                | MEASUREMENT |
|----------|-------------------|---------------------|-------------| 

|	|NEGATION	SENTIMENT	TIME	MEASUREMENT |
|-----------------------------------------------------------|
|English	|X	|X	|3 attributes: Time, Frequency, Duration	X|
|Czech	|X	|X	|X 	|-|
|Dutch	|X	|X	|Only vague time expressions	|-|
|French	|X	|X	|-	|-|
|German	|X	|X	|-	|-|
|Japanese	|Only markers	|-	|X 	|-|
|Portuguese	|X	|X	|X 	|-|
|Russian	|X	|X	|Only vague time expressions	|-|
|Spanish	|X	|X	|-	|-|
|Swedish	|X	|X	|Only vague time expressions	|-|
|Ukrainian	|X	|X	|X	|-|
|------------------------------------------------------------|
### Markers
The language models contain built-in markers for Negation, Time/Frequency/Duration and Measurement. Sentiment detection requires a user dictionary for the markers.
* Negation: no, not, never,...
* Time/Frequency/Duration: ago, tomorrow, next week, every year, 5-hour,...
* Measurement: kg, $, £, mmHg,...

### Scope
A general guideline for attributes is that iKnow - unlike certain other NLP tools - always includes the attribute marker in the 'scope' or 'span'. Whether the span includes other words that precede or follow the marker depends on the marker.
* If the marker is or modifies a verb, its span will ideally include the subject and object immediately preceding and/or following the marker.
* If the marker is or modifies a noun, its span will mostly include the adjectives and prepositional phrases that belong to the noun.
* If the marker is an independent pronoun, it doesn't get a span. However, we are planning to change this in the future in such a way that the marker expands to the related verb and object.

Note that these are just general guidelines. Exceptions occur in all languages, depending on the attribute type and the actual marker.
