# Continuous integration [![Build Status](https://travis-ci.org/PudingosLecso/coins-android.svg?branch=master)](https://travis-ci.org/PudingosLecso/coins-android)

Continuous integration was made using [Travis CI](https://travis-ci.org/).

According to the result, the following corrections were performed:
* Created .travis.yml
  - Added Slack integration
  - Execute permission granted to ./gradlew before install (Travis CI couldn't run it)
* Since Travis CI can't locate Android repo (only maven2), I needed to fallback Gradle 2.3.0
* On build errors, stacktrace is printed out
* Lint errors turned off
* Added some extra Android repos (eg. DSL) (still can't locate Gradle 2.3.0<)