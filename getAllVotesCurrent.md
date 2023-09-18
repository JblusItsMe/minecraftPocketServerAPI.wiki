```javascript
api.getAllVotesCurrent().then(data => {
    console.log(data);
}).catch(error => {
    console.error(error.message);
});
```