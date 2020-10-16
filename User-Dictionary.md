The user dictionary is supported as of version 1.0.

Via the user dictionary you will be able to
* influence the sentence boundary detection by defining abbreviations and sentence-ending strings

 ```Python
    engine = iknowpy.iKnowEngine()
    user_dictionary = iknowpy.UserDictionary()
    user_dictionary.add_sent_end_condition("Fr.", False)   # suppress 'Fr.' as a sentence terminator.
    ret = engine.load_user_dictionary(user_dictionary)
    engine.index("some text Fr. and following.", "en")

    # Normally 'Fr.' would split the sentence, but due to the 'False' parameter of method 'add_sent_end_condition()', this remains one sentence.
   ```


* enforce words or sequences of words to get a specified role (Concept - Relation - PathRelevant - NonRelevant)
 ```Python
    user_dictionary.add_concept("one concept")   # mark as a concept
    user_dictionary.add_relation("one relation") # mark as a relation
    user_dictionary.add_non_relevant("crap")     # mark as non relevant 
 ```

* define additional Negation markers
 ```Python
    user_dictionary.add_negation("w/o")  # mark w/o as a negation
 ```

* define Sentiment markers
 ```Python
    user_dictionary.add_positive_sentiment("great")  # mark as a positive sentiment
    user_dictionary.add_negative_sentiment("awfull")  # mark w/o as a negative sentiment
 ```

* define Time markers
 ```Python
    user_dictionary.add_time("future")  # mark as a time attribute
 ```

* define units and numbers for Measurements
 ```Python
    user_dictionary.add_unit("Hg")               # mark as a unit
    user_dictionary.add_number("magic number")   # mark as a number
 ```








[Sentiment markers in IRIS](https://community.intersystems.com/post/iknow-feature-overview-sentiment-analysis)

