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