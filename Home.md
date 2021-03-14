
## Scenarios are split in two main categories:

1. [Application Level Operators](Application-Level-Operator)
1. [Cluster Level Operators](Cluster-Level-Operator)


# Application-Level-Operator Scenarios:

 


|# |OPER-MODE |HOST-MODE   |HTTP-MODE       |DB-MODE      |NOTES|
|--|----------|------------|----------------|-------------|-----|
|01|AppLevel  |SINGLE-HOST |PLAIN           |EMBEDDED     ||
|02|AppLevel  |SINGLE-HOST |SELF-SIGNED-MAN |INTERNAL     ||
|03|AppLevel  |SINGLE-HOST |SELF-SIGNED-OS  |INTERNAL     ||
|04|AppLevel  |SINGLE-HOST |SELF-SIGNED-MAN |INTERNAL     ||




## SCENARIO-01
```
OPER-MODE:        APP-NAMESPACE
HOST:             SINGLE-HOST HTTP
HTTP MODE:        PLAIN
DB-MODE:          EMBEDDED DATABASE
```
## SCENARIO-02
```
OPER-MODE:        APP-NAMESPACE
HOST:             SINGLE-HOST HTTP
HTTP MODE:        PLAIN
DB-MODE:          INTERNAL, MANAGED POSTGRESQL
```

