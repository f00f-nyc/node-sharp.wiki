#node-sharp

Borrowing concepts from C# and functional languages to textually create a node.js-friendly javascript.

##Async/Await

Node.js does most of its work using functions passed in as callbacks with the (err, data) signature.  The basic idea here is to replace these with keywords which will render the code that much more readable.  Then, when it comes time to actually run it, simply create a temporary copy of the code using proper javascript.

    var value;
    function FUN(p1, p2, callback) {
      if (a==1 && b==1) {
        callback(null, "first case");
      } else if (a > 1 && b == 1) {
    	callback(null, "second case");
      } else {
        callback("error!", null);
      }
    }
    FUN(1,1, function FUN2(err, data) {
        if (err)
           return console.error(err);
    	value = data;
    });

becomes:

    async FUN(p1, p2) {
       if (a==1 && b==1) {
          return "first case";
       } else if (a > 1 && b == 1) {
          return "second case";
       } else {
          async_error("error!");
       }
    }
    var value = await FUN(1,1);

##Error Handling 

Likewise, error handling can be done textually, and be significantly more readable.  In the example above, the proposed method would be:

    async FUN(p1, p2) {
       if (a==1 && b==1) {
          return "first case";
       } else if (a > 1 && b == 1) {
          return "second case";
       } else {
          async_error("error!");
       }
    }

    async_try {
       var value = await FUN(1,1);
    } async_catch(err) {
       console.error(err);
    }


##Pattern matching

Functional languages offer a very readable way to create functions, which is sorely missing in procedural languages.  This idea also borrows from .Net by lifting the syntax of lambda expressions, although it uses ":" where c# uses "=>" to stay out of the way of the incoming ECMA6.

    async FUN(p1, p2)
       match (a==1 && b==1): "first case";
       match (a>1 && b==1): "second case";
       match_else: async_error("error!");
    
    async_try {
       var value = await FUN(1,1);
    } async_catch(err) {
       console.error(err);
    }
