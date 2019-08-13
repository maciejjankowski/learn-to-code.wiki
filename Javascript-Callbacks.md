- prosty fetch, jak działa, r => r.json()
- fetch aktora + fetch wszystkich filmów po jednym
- boom!

/*

  print "3..."
  wait 1s
  print "2..."
  wait 1s
  print "1..."
  wait 1s
  print "Boom!"

*/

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


https://jsbin.com/howuqem/edit?html,js,console,output