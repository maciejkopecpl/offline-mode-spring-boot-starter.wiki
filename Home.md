## Collection return type

```java
@Service
class DemoService {

  @OfflineMode(key = "'collection_list'", elementClass = TestRecord.class)
  public List<TestRecord> dtoCallWithListResponse() {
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
  public Map<String, TestRecord> dtoCallWithMapResponse() {
    return Map.of("key", new TestRecord());
  }
}
```

## Array return type
```java
@Service
class DemoService {

  @OfflineMode(key = "'collection_array'", elementClass = TestRecord.class)
  public TestRecord[] dtoCallWithArrayResponse() {
    return new TestRecord[] {new TestRecord()};
  }
}
```

