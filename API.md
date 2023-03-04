# Getting started with the API
To get started with the api make sure to include this in you're project  
Maven pom.xml
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
	<url>https://jitpack.io</url>
    </repository>
</repositories>

<!-- Make sure the dependency included too -->
<dependency>
    <groupId>com.github.maxjackson2</groupId>
    <artifactId>Minecraftranks</artifactId>
    <version>1.0.1</version>
</dependency>
```

For Gradle:

```gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}

dependencies {
	implementation 'com.github.maxjackson2:Minecraftranks:1.0.1'
}
```

And now you can access MinecraftRanksAPI class file.