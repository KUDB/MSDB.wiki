### Synopsis
```Bash
build(arrayId, arrayName, vector<DefDimension>, vector<DefAttribute>);
```

_build_ Example:
```C++
msdb::Build(
    0, msdb::dummy::star1024x1024::arrName,
    {
        msdb::DefDimension("Y", 0, 1024, 128, 32),
        msdb::DefDimension("X", 0, 1024, 128, 32)
    },
    {
        msdb::DefAttribute("ATTR_1", msdb::core::concreteTy<uint8_t>())
    }
);
```
