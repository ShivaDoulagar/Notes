
- testing the individual module
- module :filename.js

test frameworks:
1. Mocha : it is used to Execute testcases
2. Chai : it is used to compare the values [expected vs actual]


## basic unit testing using mocha

`addition.js`

```js
function add(a,b){
	return a+b
}

exports.add = add;
```

install mocha globally
```bash
npm install mocha -g
```

initalize the package.json using `npm init -y`

download `chai` not global
```bash
npm install chai --save
```

for test create a file in test dir
```bash
mkdir test | touch add.test.js
```


in `add.test.js`
```js
const chai = require('chai')
let expect = chai.expect;
const code = require('../add.js')

describe("add function testing",()=>{
	it("add function test",=>{
		let result = code.add(10,20);
		var exprected_result = 30;
		expect(result).to.equal(expectedResult);
	})
})


```



