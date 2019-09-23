- prosty fetch, jak działa, r => r.json()
- fetch aktora + fetch wszystkich filmów po jednym
- boom!

````javascript
console.clear();
console.log("3...");
setTimeout(function() { 
  console.log("2..."); 
  setTimeout(function() { 
    console.log("1..."); 
    setTimeout(function() { 
      console.log("Boom!"); 
    }, 1000);
  }, 1000);
}, 1000);
````

https://jsbin.com/howuqem/edit?html,js,console,output


* [read more about callbacks and async/await](https://www.freecodecamp.org/news/javascript-from-callbacks-to-async-await-1cc090ddad99/)
* [and more](https://medium.com/front-end-weekly/callbacks-promises-and-async-await-ad4756e01d90)