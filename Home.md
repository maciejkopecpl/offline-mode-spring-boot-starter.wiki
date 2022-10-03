Collection return type

```java
@Service
class DemoService {

    @OfflineMode(elementClass=CustomClass.class)
    public List<CustomClass> demo() {
        return List.of(new CustomClass());
    }
}
```

