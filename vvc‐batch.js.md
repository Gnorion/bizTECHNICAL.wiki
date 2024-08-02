# Batch execution of Validation engine on the server
```
const fs 		= require('fs')
const axios 		= require('axios')    ;
const path 		= require('path');
const vvsUrl 		= 'http://137.220.51.183:7300/exec/vv'
const fileListPath 	= 'dir.txt'; 							// list of export file names to be processed
//var start = new Date().getTime();		   
console.log('rexi-space | [exec_vv_engine] starting }');				// log completion
processFiles(fileListPath);								// start here
console.log('rexi-space | [exec_vv_engine] completed }');				// log completion
//var end = new Date().getTime();
//console.log(`duration (ms) ${end - start}`)						// console.log(response.data)

// PROCESS THE SPECIFIED DIRECTORY
function processFiles(fileListPath) {							// Read the file with the list of BVR export files
		fs.readFile(fileListPath, 'utf8',(err, data) => {			// data is the file content
		if (err) { console.error('Error reading the file list:', err); return; }// error
		const fileNames = data.split(/\r?\n/).filter(Boolean);			// create a list of the filenames in the data
		console.log('Total files to process: ' + fileNames.length);  		// Display count after all files are processed
//		PROCESS THE LIST OF FILENAMES	   
		fileNames.forEach((fileName, index) => {				// for each file name
			var filePath = path.resolve(fileName);      			// resolve path;	
			console.log('rexi-space | [exec_vv_engine] started} ' + fileName );// message to console
			exec_vv_engine(filePath) });					// call the validation engine
		});
   }
// EXECUTE THE VALIDATION ENGINE ON ONE EXPORT FILE
function exec_vv_engine(filePath) {							// validate a single export file
    let oneFile = filePath								// the full path to the export file
	fs.readFile(oneFile, 'utf8', (err, fileContent) => {				// fileContent is the json content of the file
		if (err) {console.error(`Error reading file ${oneFile}:`, err);return;}
		let content = JSON.parse(fileContent)					// content is the parsed form of fileContent
		let dec = content.space.projects[0].decisions[0]			// dec is the decision component
		let data = { id: 'decision x', rules: dec.rulesets, input: dec.rulesets }   // console.log(data)
//      INVOKE VALIDATION
		axios.post(vvsUrl, data)
        .then(function (response) {							// handle response from vv
			var outputFile=oneFile + ".vv2"					// append .vvN for the output file name. Use .vv for the baseline
            fs.writeFileSync(outputFile, JSON.stringify(response.data));		// write the output
        })
        .catch(function (error) {console.log(error, oneFile);})
    })

}

```