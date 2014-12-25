## Main steps
- Write class for every category you need. You class should be inherited from one of 3 library category class: 
```C#
internal class TestEmptyCategory: EmptyCategoryWrapper
{
    public TestEmptyCategory() : base("Empty", "desc") { }
}
internal class TestSingleInstanceCategory: SingleInstanceCategoryWrapper
{
    public TestSingleInstanceCategory() : base("Single", "desc") {  }
}
internal class TestInstance: InstanceInMultiInstanceCategoryWrapper
{
}
internal class TestMultiInstanceCategory : MultiInstanceCategoryWrapper<TestInstance>
{
    public TestMultiInstanceCategory () : base("Multi", "desc") { }
}
```
- Define counters as properties inside your categories and mark them with 'Counter' attribute:
```C#
internal class TestSingleInstanceCategory: SingleInstanceCategoryWrapper
{
    public TestSingleInstanceCategory() : base("Single", "desc") {  }

    [Counter("TestElapsedTimeCounter")]
    public ElapsedTimeCounter Elapsed { get; private set; }

    [Counter("NumberOfItemsCounter")]
    public NumberOfItemsCounter Count { get; private set; }

    [Counter("TestOperationsPerSecondCounter")]
    public OperationsPerSecondCounter OperationPerSec { get; private set; }

    [Counter("TestAverageCountCounter")]
    public AverageCountCounter Avg { get; private set; }

    [Counter("TestAverageTimeCounter")]
    public AverageTimeCounter AvgTime { get; private set; }

    [Counter("TestMomentTimeCounter")]
    public MomentTimeCounter MomentTime { get; private set; }
}

internal class TestInstance: InstanceInMultiInstanceCategoryWrapper
{
    [Counter("Count")]
    public NumberOfItemsCounter Count { get; private set; }
}
```
- If you need, you can write the singleton counters container:
```C#
internal class PerfCounters: Qoollo.PerformanceCounters.PerfCountersContainer
{
    private static TestSingleInstance _singleInstance = CreateNullCategoryWrapper<TestSingleInstance>();
    private static TestMultiInstance _multiInstance = CreateNullCategoryWrapper<TestMultiInstance>();

    public static TestSingleInstance TestSingle { get { return _singleInstance; } }
    public static TestMultiInstance TestMulti { get { return _multiInstance; } }

    [PerfCountersInitializationMethod]
    public static void Init(CategoryWrapper parent)
    {
        var intermediate = parent.CreateEmptySubCategory("PerfCounterTest", "description");
        _singleInstance = intermediate.CreateSubCategory<TestSingleInstance>();
        _multiInstance = intermediate.CreateSubCategory<TestMultiInstance>();
    }
}
```
- Create on application start-up the CounterFactory or load it from App.config:
```C#
var counterFactory = PerfCountersInstantiationFactory.CreateCounterFactoryFromAppConfig("PerfCountersConfigurationSection");
```
- Initialize you categories:
```C#
PerfCounters.Init(counterFactory.CreateRootWrapper());
```
- Call InitAll on your factory:
```C#
counterFactory.InitAll();
```
- Use counters:
```C#
PerfCounters.TestSingle.Count.Increment();
PerfCounters.TestSingle.OperationPerSec.OperationFinished();
PerfCounters.TestSingle.Avg.RegisterValue(random.Next(0, 100));

var timer = PerfCounters.TestSingle.AvgTime.StartNew();
timer.Complete();

PerfCounters.TestMulti[random.Next(0, 10).ToString()].Count.Increment();
```
- Dispose counters factory when application is about to close:
```C#
counterFactory.Dispose();
```

Full example you can find here: [TestProject.Program.cs](https://github.com/qoollo/performance-counters/blob/master/src/TestProject/Program.cs)


## Factories
Creating counters always started from creating counter factory. Performance counters library support following factories out of the box:
- NullCounterFactory - factory for degenerated counters (you can use it when you currently don't need counters);
- InternalCounterFactory - factory for counters, which values are available only inside application;
- WinCounterFactory - wrapper for Windows Performance Counters;
- NetCounterFactory - factory for counters, which values are distributed to remote WCF service;
- GraphiteCounterFactory - factory for counters, which values are distributed to remote Graphite/Carbon server.


## Categories



## Counters




## Transparent initialization