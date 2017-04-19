# Static code analysis and corrections

Static code analysis was made using [SonarQube](https://sonarqube.com/about).

According to the result, the following corrections were performed:
* Log messsages were changed. Now the whole error is logged.
* Generic object specification was simplified, the generic parameter isn't marked twice.
* Function parameter "_" was renamed as in higher Java versions it's an invalid identifier.
* The same commands had to be executed in both existed cases of a switch structure. As a result, switch was unnecesary and was replaced by if-then structure.
* Private constructor added to utility class to prevent the creation of implicit public constructor.