If you're working at Nedap, this is useful information. Otherwise, you can safely ignore it.

## Dependency 
The aqlparser is not yet available from maven central.
It is available in the internal Nedap Healthcare repositories and can be included in your gradle project using
```gradle
dependencies {
    compile(group: 'com.nedap.healthcare', name: 'aqlparser', version: '0.1.1')
}
```
or using maven
```xml
<dependency>
    <groupId>com.nedap.healthcare</groupId>
    <artifactId>aqlparser</artifactId>
    <version>0.1.1</version>
</dependency>
```


## License

This project is published under the Apache 2 license. The ANTL grammar used in this project is an exception, and is LGPL.

## Publishing
In order to upload a new version of aqlparser to artifactory, update ```version``` in ```build.gradle``` and
```README.md``` and run
```shell script
./gradlew clean
./gradlew artifactoryPublish
```
