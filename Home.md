
# SCENARIOS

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

# Expectations:

## General Expectations:

* Access to the URL reported on "Networking->Routes"
* Process completion in reasonable times
* Progress Indication (Operator’s screen in the Openshift Web Console)
* The containers deployed are listed among the compliant ones

## Entando Custom Resource Definitions

* Given that I have successfully installed the Entando Operator
* When I select the “create instance” action on any of the Entando custom resources
A screen appears with each of the elements on the screen being succinctly documented as to the function of its input element

## DNS

In the test cases requiring it

* A proper test {HOSTNAME} has been registered and propagated
