# Single execution of the Validation engine on the server
```
const fs = require('fs'), axios = require('axios');
const  vvsUrl = 'http://137.220.51.183:7300/exec/vv'
let path = 'export.bvr'
var content = fs.readFileSync(path, { encoding: 'utf8', flag: 'r' });

exec_vv_engine(content)

function exec_vv_engine(d) {
    let content = JSON.parse(d)
    let dec = content.space.projects[0].decisions[0]
    console.log('rexi-space | [exec_vv_engine] started}');
    var start = new Date().getTime();
    let data = {
        id: 'qwewqe qwewqe wqewqewqewq',
        rules: dec.rulesets,
        input: dec.rulesets
    }
    //console.log(data)
    axios.post(vvsUrl, data)
        .then(function (response) { // handle response
            var end = new Date().getTime();
            console.log(`duration (ms) ${end - start}`)
            //console.log(response.data)
            fs.writeFileSync("export.vv", JSON.stringify(response.data));
            console.log('rexi-space | [exec_vv_engine] completed }');
        })
        .catch(function (error) {
            // handle error
            console.log(error);
        })
}


```