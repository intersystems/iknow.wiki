The user dictionary is supported as of version 1.0.

Via the user dictionary you will be able to
* influence the sentence boundary detection by defining abbreviations and sentence-ending strings
`user_dictionary = iknowpy.UserDictionary()
ret = user_dictionary.add_label("some text", "UDUnit")
user_dictionary.add_sent_end_condition("Fr.", False)`
* enforce words or sequences of words to get a specified role (Concept - Relation - PathRelevant - NonRelevant)
* define additional Negation markers
* define Sentiment markers
* define Time markers
* define units for Measurements







[Sentiment markers in IRIS](https://community.intersystems.com/post/iknow-feature-overview-sentiment-analysis)

