# Introduction
Things will be added soon!

# Importing
Replace `VERSION` with the latest version!

### Maven
Repository:
```xml
<!-- Jitpack -->
<repository>
  <id>jitpack</id>
  <url>https://jitpack.io</url>
</repository>
```
Dependency:
```xml
<dependency>
  <groupId>com.github.server-utilities</groupId>
  <artifactId>TheBase</artifactId> 
  <version>VERSION</version>
<!-- Should it be shaded or not? 
  <scope>provided</scope>
  <scope>compile</scope>-->
</dependency>
```

### Gradle
Repository:
```kotlin
maven { url = 'https://jitpack.io' }
```
Dependency:
```kotlin
implementation 'com.github.server-utilities:TheBase:VERSION'
```