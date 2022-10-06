# Configuration
## Path
For `offline-mode.path`, you can use either:
* an absolute path, `file:C:/offline`,
* a relative path, `file:offline`,
* a classpath pseudo-URL, which is useful if you want to run the application JAR. Just put a file under a resource folder, `classpath:offline`.

# Examples
## Collection return type

```java
@Service
class DemoService {

  @OfflineMode(key = "'collection_list'", elementClass = TestRecord.class)
  public List<TestRecord> call() {
    return List.of(new TestRecord());
  }
}
```

## Map return type
Note: for `key` only simple types are supported (String, Integer etc).

```java
@Service
class DemoService {

 @OfflineMode(key = "'collection_map'", elementClass = TestRecord.class, keyClass = String.class)
  public Map<String, TestRecord> call() {
    return Map.of("key", new TestRecord());
  }
}
```

## Array return type
```java
@Service
class DemoService {

  @OfflineMode(key = "'collection_array'", elementClass = TestRecord.class)
  public TestRecord[] call() {
    return new TestRecord[] {new TestRecord()};
  }
}
```

