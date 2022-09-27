### Synopsis
```Bash
filter(array, predicate);
filter(plan, predicate);
```

_filter_ Example:
 ```C++
 msdb::Filter(
    msdb::Load(msdb::Array(ctx, msdb::dummy::star1024x1024::arrName)),
    msdb::Attribute("ATTR_1") >= 7
);
 ```
