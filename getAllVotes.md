```javascript
api.getAllVotes().then(data => {
    console.log(data);
}).catch(error => {
    console.error(error.message);
});
```