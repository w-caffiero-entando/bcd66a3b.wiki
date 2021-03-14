
## Scenarios are split in two main categories:

1. [Application Level Operators](Application-Level-Operator) (the operator is installed in the same namespace of the operator)
1. [Cluster Level Operators](Cluster-Level-Operator) (the operator is installed in a dedicated namespace)


## Application Level Operator Scenarios:

| # |OPER-MODE   |HOST-MODE   |HTTP-MODE         |DB-MODE      |NOTES|
|---|------------|------------|------------------|-------------|-----|
|A01|AppLevel    |SINGLE-HOST |PLAIN             |EMBEDDED     ||
|A02|AppLevel    |SINGLE-HOST |SELF-SIGNED-MAN   |INTERNAL     ||
|A03|AppLevel    |SINGLE-HOST |SELF-SIGNED-OS    |INTERNAL     ||
|A04|AppLevel    |SINGLE-HOST |SELF-SIGNED-MAN   |INTERNAL     ||

## Cluster Level Operator Scenarios:

| # |OPER-MODE   |HOST-MODE   |HTTP-MODE         |DB-MODE      |NOTES|
|---|------------|------------|------------------|-------------|-----|
|C01|ClusterLevel|SINGLE-HOST |SELF-SIGNED-MAN-WC|INTERNAL     |MultiApplication|



