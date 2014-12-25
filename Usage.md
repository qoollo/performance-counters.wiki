## Main steps
1. Write class for every category you need. You class should be inherited from one of 3 library category class:
```C#
public class TestEmptyCategory: EmptyCategoryWrapper
{
    public TestEmptyCategory() : base("Empty", "desc") { }
}
public class TestSingleInstanceCategory: SingleInstanceCategoryWrapper
{
    public TestSingleInstanceCategory() : base("Single", "desc") {  }
}
public class TestInstance: InstanceInMultiInstanceCategoryWrapper
{
}
public class TestMultiInstanceCategory : MultiInstanceCategoryWrapper<TestInstance>
{
    public TestMultiInstanceCategory () : base("Multi", "desc") { }
}
```
2. Define counters as properties inside your categories and mark them with 'Counter' attribute:

3. If you need, you can write the singleton counters container:

4. Create on application start-up the CounterFactory or load it from App.config:

5. Initialize you categories:

6. Call InitAll on your factory:

7. Use counters:

8. Dispose counters factory when application is about to close:



## Factories


## Counters



## Categories



## Transparent initialization