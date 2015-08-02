## Frameworks

* JUnit
* Mockito
* PowerMockito

*** Should only be using mock objects and mocked behavior for unit testing.

## JUnit

The most typical JUnit commands will be:
* Assert.assertEquals(Object expected, Object actual);
* Assert.assertTrue(boolean expression);
* Assert.assertFalse(boolean expression);
* Assert.assertNull(Object object);
* Assert.assertNotNull(Object object);

See [JUnit API](http://junit.sourceforge.net/javadoc/) for more.

## Mockito

To create a mock object
```java
@RunWith(MockitoJUnitRunner.class)
public class Test {
    @Mock
    private Object object;
}
```

## Unit

## Integration

Integration testing is temporarily put on hold.