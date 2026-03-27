
fs module is used to manage files and dir with the node

> list of important functions of `fs`

1. readFile()
2. readFileSync()
3. writeFile()
4. writeFileSync()
5. rename()
6. unlink()
7. stat()
8. readdir()

## fs module

### readfile
```js
var fs = require('fs')
let data = fs.readFile('./sample.txt',"utf8",(error,data)=>{
	if (error){
		console.log("some error here")
	}
	else{
	console.log(`this is the file data: ${data}`)
	}
})

```

### readFileSync

same as `readFile` but without callback function

```js
var fs = require('fs')
let data = fs.readFileSync('./sample.txt',"utf8")
console.log(data)
```



### writeFile
```js
var fs = require('fs')
let content = "i have been written"
fs.writeFIle("data.txt",content,utf-8,(error,data)=>{
	if(error){
		console.log("some error")
	}
	else{
		console.log("data written")
	}
})

```

### writeFileSync
same as write file but without callback function
```js
var fs = require('fs')
let content = "i have been written"
fs.writeFIle("data.txt",content)

```


### rename
this will rename the file
```js
var fs = require('fs')
fs.rename("data.txt","content.txt",(error,value)=>{
	if (error){
		console.log("some error");
	}else{
		console.log("renamed successfully")
	}
})
```


### Copy
combination of the mixture of the read and write
```js
var fs = require('fs')
let data = fs.readFile("data.txt",'utf8',(error,data)=>{
	if (error){
		console.log("some error");
	}
	else{
		console.log("data copied")
	}
})

fs.writeFile("data2.txt",data,'utf8',(error,value)=>{
	if (error){
		console.log("some error");
	}
	else{
		console.log("data written")
	}
})
```


### Unlink

unlink means delete

```js
const fs = require('fs')
fs.unlink('data.txt',(error,value)=>{
	...
})
```

### stat
knowing the file stats like its details of creation accessdate and time

```js
const fs = require('fs')
fs.stat('data.txt',(error,value)=>{
	...
})
```

### readdir

to know the contents of the folder and its sub

