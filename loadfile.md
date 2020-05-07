### loadfile
#### What it does:
It simply returns the contents of a file as Promise\<string\>
#### How to use it:
Simply call it like this:
```javascript
loadfile("path/to/file").then(contents => {
    // do whatever you want with contents here
});
```

#### How it works:
1. Create promise of opening file
2. Add a `.text()` to the promise
3. Return the promise