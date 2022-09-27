### Synopsis
```Bash
between(array, domain);
between(plan, domain);
```

_between_ Example:
```C++
msdb::Between(
    msdb::Load(msdb::Array(ctx, msdb::dummy::star1024x1024::arrName)),
    msdb::Domain(msdb::Coordinate({ 100, 100 }), msdb::Coordinate({ 104, 104 }))
);
```
