# uniquegen
Java based unique ID Generator

## How to install with Gradle

### Using jitpack

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

```
dependencies {
    implementation 'com.github.mrppa:uniquegen:<Version>'
}
```

Maven and more
[![](https://jitpack.io/v/mrppa/uniquegen.svg)](https://jitpack.io/#mrppa/uniquegen)

```Version``` - Refer to releases for the latest version. https://github.com/mrppa/uniquegen/releases

## Usage

Syntex
```
final IDGeneratorContext idGeneratorContext = new ContextBuilder()
                ...
                .build();
                
 final IDGenerator idGenerator = IDGenProvider.getGenerator(<IDProviderType>, idGeneratorContext);
 String generatedId = idGenerator.generateId();
```

example
```
final IDGeneratorContext idGeneratorContext = new ContextBuilder()
                .add(DateSequenceIDGenerator.CONTEXT_INSTANCE_ID, "inst1")
                .build();

 final IDGenerator idGenerator = IDGenProvider.getGenerator(GenerateType.DATE_SEQUENCE_BASED, idGeneratorContext);
 String generatedId = idGenerator.generateId(); 
```

```IDProviderType``` - Type of the id provider

```idGeneratorContext ``` - Context with required variables for each type

Refer to each ID Provider types for required context variables