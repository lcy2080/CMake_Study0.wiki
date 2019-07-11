# CMAKE 3.15.0-rc4

***

### Get host system system.

`cmake_host_system_information(RESULT [CustomKey] QUERY [Key])`

| Keys        |               Description                        |
|-------------|:-------------------------------------------------|
| OS_NAME     | Host System Name (Linux, Windows, Darwin(MacOS)) |
| OS_REALEASE | The OS sub-type e.g. on Windows Professional     |
| OS_VERSION  | THE OS build ID                                  |
| OS_PLATFORM | Host System Processor                            |

### Condition Syntax
```
if(<condition>)
    <commands>
elseif(<condition>)
    <commands>
else()
    <commands>
endif()
```
... now working