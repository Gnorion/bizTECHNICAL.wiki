USER DEFINED FUNCTIONS IN DMN - SUMMARY

So we have three forms of function in DMN

* a function defined and used inside an expression - its local to that expression and can't be reused anywhere else
* a function defined as a BKM  - its local to the Model - it can be used anywhere within that model but not outside
* a function defined in java and added to the editor's library of functions - its local to your environment - it can be used in ANY model - but someone in a different environment can't use it unless you send them the java code.

It seems right now that to create a DMN user defined function that can be referenced in a table or an expression you have to write it in java and then add it to the DMN editor environment. While this would work technically you now need to go find a friendly java programmer to create that function. Still for now its an option since such a function would be available to ANY decision model.

More here: https://docs.camunda.org/manual/7.14/user-guide/dmn-engine/feel/custom-functions/

# Examples
## Function Defined Inside an Expression
Details here: [[Functions Defined Inside An Expression]]
## Function Defined Using a BKM
Details here: https://docs.camunda.io/docs/components/modeler/dmn/
## Function Defined Using java
Details here: https://docs.camunda.org/manual/7.14/user-guide/dmn-engine/feel/custom-functions/
