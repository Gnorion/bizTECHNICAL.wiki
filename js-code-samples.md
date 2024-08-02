![image](https://github.com/user-attachments/assets/ffc22010-2094-4154-8809-752a852d3525)

js file|Description|Input|Output
-|-|-|-
[[vvc.js]] | Single execution of the Validation engine on the server| model.bvr| model.vv
[[vvc‐batch.js]] |Batch execution of Validation engine on the server| dir.txt with file names to be validated | .vv in same folder as the model
[[vv-findAndCompare.js]]|search for .vv (baseline) and .vv1 (new) report files and compare them|directory|console messages
[[vv‐compare.js]]|Generic Compare of two json files|file1,file2|console messages