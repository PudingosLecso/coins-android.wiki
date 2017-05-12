# Unit testing where appropiate
Only the Preferences (static) class was an appropiate candidate for unit testing.<br/>
All the other classes are in need of a major architectural overhaul to become unit-testable (and not ui-test), for various reasons.

[Mockito](http://site.mockito.org/) framework was selected to deliver an elegant solution.<br/>
The SharedPreferences was mocked and all the utility functions are tested at least once. 

[The test class](https://github.com/PudingosLecso/coins-android/blob/Zoli/app/src/main/java/com/nothingmagical/coins/PreferencesTest.java) have 100% code coverage of the utility class.