# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:
What it means is, express makes it a simpler and more sustainable way to receive request and send responses. How I would handle `GET /api/users` in `node:http` is 
```js
const http = require('node:http');

const server = http.createSever((req, res) => {
    const {method, url} = req;

    if(method === 'GET' && url === '/api/users') {
        res.writeHead(200, { 'Content-Type': 'application/json' })
        res.end()
        return;
    }

})
```
How I would do it in express is 
```js
const express = require('express');
const app = express();

const serveUsers = (req, res) => {
    res.send();
}

app.get('/api/users', serveUsers);
```

What express does automatically is route the request to the right method and url to the controller we want to use. It automatically sends the header information, and it sends the body and ends the connection and stops code from running with `res,send()` instead of returning every time like we do in `node:http`.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:
**Controllers** are functions that are linked to specific **endpoints** like `/api/users` with a specific method like `GET`. **Middleware** is used to run functions not associated with a specific endpoint or method. They work together to handle income request by making **controllers** receiving and responding to a request with specific endpoints and method, and **middleware** is used as a controller that is invoked in for all income request before the final controller sends a response. 


## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:
**Query strings** and **route parameters** are similar because they both hold a value that we can use to filter out specific data or execute code with the value. They are different because **query strings** can hold many key pair values, while **route parameters** hold only one specific value. A example for when we would use **route parameters** is maybe we want only one user based on a id input.
```js
const express = require('express');
const app = express();

const users = [
    {id: 1, user: 'Mark', location: 'brooklyn'}
]

const serveUser = (req, res) => {
    const { id } = req.params;
    const user = users.find(user => user.id === Number(id));
    res.send(user);
};

app.get('/api/user/:id', serveUser);
```
A example for **query strings** is if you want to have multiple values or filter with a search term.
```js
const express = require('express');
const app = express();

const serveName = (req, res) => {
    const { first, last } = req.query;
    
    res.send({message: `hello, ${first} ${last}`});
}
```


## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:

The difference between fetching from endpoints with relative paths vs fetching with endpoints with a full URL is the relative path refers to the same host that served the page, and this works when it is a same origin request meaning the frontend and the backend live in the same server. You don't want to use the whole url with local host because when you deploy it, the url will change and it will still be fetching from local host which will not work. Fetching from full Urls works when you want to fetch data from a different origin.   