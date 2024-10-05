* MEP added Impact Analysis questions in Appendix A
* MEP added scoring grid in Appendix B
* MEP added vendor support for validation as of 2021 in Appendix C (with extra line for BVR)

# SECTION 1 Specific Detailed Questions

## Modeling
1. Model editor - web based or locally installed, 
1. where are models stored? central repository, separate files
1. Is it possible to have a single decision model process many test cases in a single execution or does the model need to be invoked for each test case.
1. i.e in production can a user send many different transactions in one call or does each transaction require a separate call?(eg TLP)
1. Can decision tables execute FEEL expressions?
1. Can FEEL expressions execute decision tables (for example in a loop, passing many different values)
1. Can you copy/paste one model into another model to build a mode complex model?
1. Can you import a model into another so you can use its functionality without copying the actual model) Eg like a java import
1. Can you reference another model without importing it 
1. Is it possible to create DMN models that can create or modify other DMN models?

## Syntax Checking 
1. How are syntax errors indicated to the user (cryptic or plain English text). 
1. Does it tell how to fix the error?
1. Is there a summary of errors?

## Validation
1. Logic checks for a) rules may conflict, b) rules may be missing, c) rules may be redundant
1. Checks for inputs not used or inputs not supplied
1. Checks for mismatched values eg we set "average" in one place but test "avg" in another
1. Validation checks applied to tables and or expressions?
1. Checks on the dependency arrows in the DRD? Do they connected the right things?

## Testing
1. Test data generation? manual and or automatic. What is the mechanism for test data generation?
1. How are test cases executed? separate test environment? or can you create DMN models that can run tests of other DMN models
1. How can you determine if any rules did not fire or if the same rule fired multiple times?
1. What is the process for regression testing models when changes are made

## Deployment
1. DMN model deployed as is (no other coding required)? - runs in a DMN execution engine
1. Or some compiling to an executable form? What forms - java? other?
1. Or must be implemented in some other tool by technical folks?

## Client invocation in production
1. call a deployed decision using REST API just passing input data
1. call a DMN execution engine using REST API and passing the DMN XML and the input
1. other ways to invoke a decision?

## Execution of External Components from within the DMN Model
1. can it make a REST API call
1. Can it invoke a DLL (on a Windows platform), or a shell command
1. Can it invoke other components on other operating systems 
1. Can it support parallel execution of those external components?

## Auditing (how would I get answers to these questions)
 see list in appendix A


# SECTION 2 Generic Open-Ended Questions

## Functionality
1. Does the tool support full DMN 1.x (or latest) compliance?
1. Can the tool handle all DMN components (Decision Tables, Decision Requirements Diagrams, Knowledge Models, etc.)?
1. Does it support modeling decision logic through FEEL (Friendly Enough Expression Language) or additional languages (eg js or java etc)?
1. How does it integrate with BPMN (Business Process Model and Notation) or CMMN (Case Management Model and Notation) models if needed?
1. Can it handle both simple and complex decision logic effectively? Functions, iteration, recursion, abstraction
1. Are there built-in testing, validation, or simulation features for decisions?

## Ease of Use
1. Is the interface user-friendly and intuitive, especially for non-technical users?
1. How long does it take to become productive with creating models and diagrams?
1. Does it provide drag-and-drop features, reusable components, or templates?

## Collaboration
1. Can multiple users collaborate on the same model in real-time? i.e. see the same DRD but edit different tables within it concurrently 
1. Does the tool support version control or change tracking? Including comparison of versions (in a user friendly way - not an XML diff - highlighting important differences)
1. Are there features for role-based access and permissions? eg look but not change, execute but not look etc so a tester could execute the model but not look at the underlying rules and cheat with his expected results.

## Integration
1. Does the tool integrate with other business systems or tools, such as BPM suites, RPA (Robotic Process Automation) tools, or data analytics platforms?
1. Can it integrate with cloud-based solutions or on-premise systems?
1. Does the tool provide APIs for automation or integration into custom workflows?

## Deployment and Execution
1. Does the tool support deployment of DMN models as executable services (e.g., as part of a business process management system)?
1. Is there support for decision automation and real-time decision execution?
1. Can models be exported in formats like XML or JSON for integration with other systems?
1. How is monitoring of production execution achieved
1. Can DMN models be written to monitor the execution of other DMN models? How would this be done?

## Performance and Scalability (are these handled in the tool or by some other tool)
1. How well does the tool perform with large and complex decision models? Actual examples of models with statistics?
1. How does it handle high volumes of decision requests in real-time? Again - actual examples
1. How is scalability achieved in enterprise environments? How would a 100 million transaction batch execution be handled. How would real time high response be achieved withe high volumes of transactions. 

## Cost and Licensing
1. What is the pricing structure (subscription-based, one-time purchase, open source)?
1. Does the tool offer a free trial or free version for evaluation?
1. Are there any additional costs for advanced features, integrations, or support?

## Vendor Support and Community
1. What level of technical support does the vendor provide (e.g., training, documentation, online forums)?
1. How active is the user community, and are there resources like tutorials, examples, or user forums?
1. How frequent are updates with new features and bug fixes?
1. Tutorials?
1. Documentation?
1. Working examples?
1. Videos?

## Compliance and Security
1. Does the tool comply with relevant industry standards and regulations (e.g., GDPR, ISO)?
1. How does the tool handle data security, especially for cloud-based solutions?
1. Are there audit logs or other tracking mechanisms for decision-making processes?
1. Are there any built in automatic mechanisms for explaining how a decision was reached?
1. How would a user add his own explanation capabilities?

## Visualization and Reporting
1. How effective are the visualization capabilities for presenting DMN models to different stakeholders?
1. Are there customizable reporting features for decision outcomes, performance metrics, or logs?

## Extensibility and Customization
1. Can the tool be customized to fit specific business needs or integrated with custom plugins?
1. Are there options for extending the tool’s features or incorporating custom decision logic?

# Appendix A Impact Analysis
1. Find gaps or overlaps in the effective date ranges of a set of decision services (particularly the ones deployed in production)
2. Find all versions of a decision service along with its effective date range
3. Find which objects have changed from one version to another (If differences are detected then we can use the DIFF functionality to dig deeper and see exactly what changed)
4. Find attributes/entities defined in the vocabulary that are not used in any rule
5. Find all values/ranges against which a given attribute is tested in conditions [across all decision services that employ that vocab]
6. Find all values that a given attribute is assigned as part of an action [across all decision services that employ that vocab]
7. Find all disabled decision tables that are referred to in one or more DRDs
8. Find any decision tables that have no rules (but do have rule statements)
9. Find any decision table that has a rule statement with no corresponding rule
10. Find all test cases for a given DRD
11. Find any DRD that does not have a test case
12. Find all DRDs that refer to a given decision table
13. Find all decision tables that have unresolved ambiguities
14. Find all decision tables that have missing rules
15. Find all decision tables that are still flagged as invalid
16. Find all test cases whose test values do not match up with the condition values tested in the decision tables
17. Find all rules for which there is no test case
18. Find all mutually exclusive decision tables (by virtue of their preconditions)
19. Find all decision tables that a particular decision table X depends on (i.e the decision tables whose actions show up as conditions on decision table X – used recursively this could be the basis of a decision table dependency diagram)
20. Find all the test cases that cause a particular rule to fire
21. Find all decision tables that are not used in any DRD (maybe we forgot to connect it into a DRD)
22. Find all decision tables that are used in more than one DRD (this is very important to know since a change to that decision table will affect all the flows where it is used)
23. Find all the decision tables modified after a particular date or by a particular person
24. Find all the decision tables/DRDs that are currently deployed on a specified server
25. Find any decision tables where there is a difference in the values or value ranges of the same attribute used in a condition


# Appendix B Scoring Grid
Criteria | Weight (1-5) | Tool 1 | Tool 2  | Tool 3  | Tool 4 | Tool 5 | Tool 6
-|-|-|-|-|-|-|-
**Functionality** | 5 |   |   |   |   |   |  
Full DMN Compliance | 5 |   |   |   |   |   |  
Support for Decision Tables, etc. | 4 |   |   |   |   |   |  
Support for FEEL | 3 |   |   |   |   |   |  
**Ease of Use** | 4 |   |   |   |   |   |  
User-friendly Interface | 4 |   |   |   |   |   |  
Learning Curve | 3 |   |   |   |   |   |  
Drag-and-Drop Features | 3 |   |   |   |   |   |  
**Collaboration** | 4 |   |   |   |   |   |  
Real-Time Collaboration | 4 |   |   |   |   |   |  
Version Control | 3 |   |   |   |   |   |  
Role-Based Access | 3 |   |   |   |   |   |  
**Integration** | 5 |   |   |   |   |   |  
Integration with BPM/RPA Tools | 5 |   |   |   |   |   |  
API Support | 4 |   |   |   |   |   |  
Cloud/On-Premise Integration | 4 |   |   |   |   |   |  
**Deployment & Execution**| 5 |   |   |   |   |   |  
Decision Service Deployment | 5 |   |   |   |   |   |  
Real-Time Execution | 4 |   |   |   |   |   |  
Model Export (XML, JSON) | 3 |   |   |   |   |   |  
**Performance & Scalability** | 4 |   |   |   |   |   |  
Handling Large Models | 4 |   |   |   |   |   |  
High Volume Decision Processing | 5 |   |   |   |   |   |  
**Cost & Licensing** | 3 |   |   |   |   |   |  
Pricing Model | 4 |   |   |   |   |   |  
Free Trial/Version Availability | 3 |   |   |   |   |   |  
**Vendor Support & Community** | 4 |   |   |   |   |   |  
Vendor Support (Training, Docs) | 4 |   |   |   |   |   |  
Active User Community | 3 |   |   |   |   |   |  
**Compliance & Security** | 3 |   |   |   |   |   |  
Compliance with Standards (GDPR) | 3 |   |   |   |   |   |  
Data Security | 4 |   |   |   |   |   |  
**Visualization & Reporting**| 4 |   |   |   |   |   |  
Visualization Quality | 4 |   |   |   |   |   |  
Reporting Features | 3 |   |   |   |   |   |  
**Extensibility & Customization** | 3 |   |   |   |   |   |  
Customization Options | 3 |   |   |   |   |   |  
Plugin Support | 3 |   |   |   |   |   |  

# Appendix C Vendor support for validation
Take this with a pinch of salt since the categories are a bit ambiguous

![image](https://github.com/user-attachments/assets/3c519627-a806-419d-81e8-72bec9165702)

### Notes
DMN does not explicitly declare outputs from a decision (but BVR does)

No BPM yet

