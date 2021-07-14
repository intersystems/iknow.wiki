Which parts of a sentence should become Concept? Relation? PathRelevant? NonRelevant? Which 'lexical representations' (lexreps) serve as attribute markers and what is their scope? The answers to these questions vary per language, but there are some basic guidelines.

## Entities
Not all categories of words occur in all languages and the use of a certain part-of-speech can differ by language. Typical examples are:
* Concept: noun, adjective, numeral - e.g. tree, nice, three
* Relation: preposition, conjunction, interrogative pronoun, relative pronoun, verb - 
e.g. in, because, where, which, is
* PathRelevant: personal pronoun, possessive pronoun, indefinite pronoun, time adverb (vague time expression) - 
e.g. we, our, something, soon
* NonRelevant: article, adverbs that refer to the author's viewpoint or to the structure of the text - 
e.g. the, hence, however

For some categories, their role depends on their use: an adverb that modifies a Concepts will be part of that Concept, whereas an adverb that modifies a Relation will become a Relation too. Adverbs expressing time or location will be PathRelevant entities and words like 'also' are NonRelevant. Demonstrative pronouns are NonRelevant when they act as an article ('this book') and PathRelevant when they are used in a non-attributive context ('this is a new book').


## Attributes
Currently implemented attributes are Negation, Sentiment, Time (covering Time, Frequency and Duration), Measurement, Certainty and 3 Generic attributes. Not all attributes are supported in all languages.

Overview:

| Language | NEGATION | SENTIMENT         | TIME                | MEASUREMENT | CERTAINTY | GENERIC |
|----------|----------|-------------------|---------------------|-------------|-----------|---------| 
|English | built-in + UD | built-in + UD | 3 attributes: Time, Frequency, Duration + UD | built-in + UD | built-in + UD | built-in + UD |
|Czech | built-in + UD | UD | built-in + UD | - | - | - |
|Dutch | built-in + UD | UD | only vague time expressions | - | - | - |
|French | built-in + UD | UD | - | - | - | - |
|German | built-in + UD | UD | - | - | - | - |
|Japanese | only markers | - | 2 attributes: Time (includes Duration) and Frequency | - | - | - |
|Portuguese | built-in + UD | UD | built-in + UD | - | - | - |
|Russian | built-in + UD | UD | built-in + UD | - | - | - |
|Spanish | built-in + UD| UD | - | - | - | - |
|Swedish | built-in + UD | UD | only vague time expressions | - | - | - |
|Ukrainian | built-in + UD | UD | built-in + UD | - | - | - |


### Markers
The language models contain built-in markers for Negation and Time. The English language model contains more built-in markers than other languages: Frequency, Duration, Measurements and Certainty. Sentiment detection requires a user dictionary for the markers, only English has a limited set of built-in Sentiment markers. English also supports 3 Generic attributes, which can be defined through the user dictionary.
* Negation: no, not, never,...
* Time/Frequency/Duration: ago, tomorrow, next week, every year, 5-hour,...
* Measurement: kg, $, £, mmHg,...
* Positive Sentiment: awesome, enjoy, lovely,...
* Negative Sentiment: awful, disgust, worried,...
* Low certainty: chance of, doubtfully, may be,...
* High certainty: certainly, beyond doubt,...


### Scope
A general guideline for attributes is that iKnow - unlike certain other NLP tools - always includes the attribute marker in the 'scope' or 'span'. Whether the span includes other words that precede or follow the marker depends on the marker.
* If the marker is or modifies a verb, its span will ideally include the subject and object immediately preceding and/or following the marker, e.g. \[NEGATION: _I_ <u>don't remember</u> _his_ **name**\].
* If the marker is or modifies a noun, its span will mostly include the adjectives and prepositional phrases that belong to the noun, e.g. _They_ <u>provided</u> \[PositiveSentiment: **excellent detailed instructions** <u>on</u> the **routes**\].
* If the marker is an independent pronoun, the guideline has changed over time. Before, it didn't get a span. According to the current guideline,  
 the marker expands to the related verb and object. This changed approach still has to be implemented in most language models. In the English language model the pronoun gets a span, e.g. \[NEGATION: _Nothing_ <u>has changed</u> _recently_\]. 

Note that these are just general guidelines. Exceptions occur in all languages, depending on the attribute type and the actual marker.
