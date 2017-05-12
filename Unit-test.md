# Unit testing where appropiate
Only the Preferences (static) class was an appropiate candidate for unit testing.<br/>
All the other classes are in need of a major architectural overhaul to become unit-testable (and not ui-test), for various reasons.

[Mockito](http://site.mockito.org/) framework was selected to deliver an elegant solution.<br/>
The SharedPreferences was mocked and all the utility functions are tested at least once. 

[The test class](https://github.com/PudingosLecso/coins-android/blob/Zoli/app/src/main/java/com/nothingmagical/coins/PreferencesTest.java) have 100% code coverage of the utility class.

Personal conclusions:
* It can be hard or close to impossible to implement unit-tests if you are not following MV* pattern or even the OOP concept (model is subject for unit-tests but not view).
* Therefore unit testing shines if it is an integrated part of the development process (even to the level of TDD) instead of an afterthought.
* Violating Single-responsibility Principle can very much backfire when it comes to testing.
* UI tests are far from trivial to implement in Travis CI because of the necessity of an Android emulator.