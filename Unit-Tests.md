[C++ Unit Tests](https://github.com/intersystems/iknow/blob/master/modules/enginetest/iKnowUnitTests.cpp)

In a good development tradition, we add [unit tests](https://github.com/intersystems/iknow/blob/master/modules/enginetest/iKnowUnitTests.h) for every Issue that has been fixed, and as a basis for new developments. Running the basic iKnowEngineTest program will call all available tests, in case of a failure, the program will halt and show the reason for failure.
If rebuilding is needed, it is good practice to always run the iKnowEngineText program, as it also covers all languages.

Recently added are a test on the Normalizer method ([test6](https://github.com/intersystems/iknow/blob/master/modules/enginetest/iKnowUnitTests.cpp#L47)) and the User Dictionary methods ([test5](https://github.com/intersystems/iknow/blob/master/modules/enginetest/iKnowUnitTests.cpp#L55))
