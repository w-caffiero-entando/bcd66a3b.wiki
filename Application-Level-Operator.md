# Application Level Operator

## Application Level Operator Scenarios:

| # |OPER-MODE   |HOST-MODE   |HTTP-MODE         |DB-MODE      |NOTES|
|---|------------|------------|------------------|-------------|-----|
|A01|AppLevel    |SINGLE-HOST |PLAIN             |EMBEDDED     ||
|A02|AppLevel    |SINGLE-HOST |SELF-SIGNED-MAN   |INTERNAL     ||
|A03|AppLevel    |SINGLE-HOST |SELF-SIGNED-OS    |INTERNAL     ||
|A04|AppLevel    |SINGLE-HOST |SELF-SIGNED-MAN   |INTERNAL     ||

## PreRequirements
* On the Test Environment Ope> nshift Cluster
* I can find the Entando Operator under Openshift Web Console / Operators / Operator Hub
* I can find a succinct description of the Operator and instructions on the Configmap and Secrets that can be used to configure the Entando Operator
## Installation
* Given the PreRequirements
* When I install the latest version of the Entando Operator to a specified application namespace
* The progress reflects on the Entando Operator’s screen in the Openshift WebConsole
* The installation completes with success

