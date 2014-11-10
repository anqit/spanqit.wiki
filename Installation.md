## Getting Spanqit
Obtain Spanqit by cloning this repo:
```git
git clone https://github.com/aprakas2/spanqit.git
```
For maven users, change into the newly created `spanqit` directory and run the maven install command:
```sh
cd spanqit/
mvn install
```
>**Note:** Spanqit requires JDK 8

You will then be able to add the following dependency to your project(s) pom files:
```xml
<dependency>
	<groupId>com.anqit.spanqit</groupId>
	<artifactId>spanqit</artifactId>
	<version>1.0</version>
</dependency>
```
>**Note:** This won't be necessary once Spanqit is actually in a maven repository.

[Creating Queries >](Queries)