

Express is a framework which makes easier instead of using http module

to install:
```bash
npm install express
```

create a server

```node
const express = require("express")


const app = express()
const port = 3000

app.get('/',(req,res)=>{
	res.send("Server started")
})

app.listen(port,()=>{
	console.log("server started");
})

```


## request object in express

1. request.url 
2. request.method
3. request.headers
4. request.query

## response object in the express
1.  res.write()
2. res.end()
3. res.header()
4. res.status()
5. res.sendFile()
6. res.send()


## Express sessions

- `Express-Session` package is used to convert the session data(key-value pairs) into js object
- session is a temporaray memory location stored at the server
- for every browser the server creates a session at the server side
- the session will be deleted automatically when the user is inactive

to add the package:
```bash
npm install express-session
```


```js
var expressSession = require("express-session");
app.use(expressSession({secret:"a secret value here",cookie:{maxAge:milliSeconds}}));
```





```node
const express = require("express")
const cookie = require("cookie-parser")
const expressSession = require("express-session")


const app = express()
const port = 3000

app.use(cookie());
app.use(expressSession({secret: "very secret",cookie:{maxAge:10*60*1000}}));

app.listen(port,()=>{
	console.log("server started");
})



app.get('/',(req,res)=>{
	req.session.username = "harsha"
	res.send("created the session")
})


app.get('/getsession',(req,res)=>{
	let username = req.session.username
	console.log(username)
	res.send(username)
})


app.get('/delete_session',(req,res)=>{
	//req.session.username = null;
	request.session.destroy(); //deletes entire session
	res.send("Session deleted")
})

```











