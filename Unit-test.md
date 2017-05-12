# Unit testing where appropiate
Only the Preferences (static) class was an appropiate candidate for unit testing.
All the other classes are need a major architectural overhaul to become unit-testable (and not ui-test), for various reasons.

[Mockito](http://site.mockito.org/) framework was selected to deliver an elegant solution