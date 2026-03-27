- Cookie-parser package is used to convert  the request cookies into js object format
- cookie is temp file that will be stored in browser memory, which will be submitted to server on each request
- we can create, retreive and delete cookies by using cookie-parser package
- package name : `cookie-parser`

```node
var cookie = require('cookie-parser)
app.use(cookie())
```

## send cookie to client
```js
response.cookie("key","value",{options});
```

`options`: `maxAge: num in milli sec` and `httpOnly:true/false`

## to get the values from client 

```js
request.cookies.key
```

## delete the cookie

```js
response.clearCookie("keyname")
```


```node
const express = require("express")
const cookie = require("cookie-parser")


const app = express()
const port = 3000

app.use(cookie())


app.listen(port,()=>{
	console.log("server started");
})



app.get('/',(req,res)=>{
	res.cookie("username","sova",{maxAge:5*60*1000,httpOnly:true})
	res.send("Server started")
})


app.get('/getcookies',(req,res)=>{
	console.log(req.cookies.username)
	res.send("Server started")
})


app.get('/delete_cookie',(req,res)=>{
	console.log(res.clearCookie("username"))
	res.send("Server started")
})

```



