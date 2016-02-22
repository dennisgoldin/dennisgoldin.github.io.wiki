###How to use $.each()

It's hard to believe three weeks have flown by at The Iron Yard - Durham.  We have studied a vast number of front end web technologies and design topics including HTML, CSS, UX & design, JavaScript and recently my favorite, jQuery.  I have to admit, at first, I was a little leery.  The jQuery syntax was very confusing. The Examples had `$` and `.` characters riddled throughout the code. The word `this` was used a lot with no apparent rhyme or reason.  The first glance was overwhelming to say the least.  It wasn't until I had a break through attempting to learn how to use `$.each` that I suddenly fell in love with jQuery.

Lets start with some basic information.  `$.each()` is a part of the JavaScript library called jQuery.  The way you say `$.each()` is "jQuery each iterator". The dollar sign is shorthand for the word "jQuery".  The official definition is:

     $.each() is a generic iterator function for looping over object, arrays, and array-like objects.

Its important to realize that `$.each()` and `.each()` are significantly different.  `$.each()` works for array like objects including non-jQuery (a.k.a. vanilla JavaScript) objects while `.each()` is used specifically on jQuery collections. We will focus only on `$.each()` for the rest of this how-to.

Let's look at the following example.  We have created a variable called `sum` with a value of zero and an array, `myArray` containing the numbers 2, 3, 4, 5 and 6.

     var sum = 0;     
     var myArray = [ 2, 3, 4, 5, 6 ];

To calculate the sum of the numbers in `myArray` using `$.each()` one uses the following syntax:

     $.each( "name of array", function( index, value ) { "do something" } );

We still need to pass in `myArray` and define the function to have a running solution.  Replace "name of array" including the quotation marks with `myArray`, and replace "do something" including the quotation marks with `sum = sum + value;` to create the following:

     $.each( myArray, function( index, value ) { sum = sum + value; } );

In plain English the code above reads: The jQuery each iterator takes `myArray` and for each item in `myArray` performs the function `sum += value` with myArray's `index` and corresponding myArray's `value`. Notice there is no error prone for-loop-like counter set up. Also, the index and corresponding value of `myArray` are available without using syntax like `myArray[index]`. Depending on how much JavaScript code is in between the left `{` and right `}` curly braces, the following alternative format for `$.each()` may be easier to read:

     $.each( myArray, function( index, value ) {  
       sum = sum + value;    
     });


**Sources:**

[Iterating over jQuery and non-jQuery Objects] (https://learn.jquery.com/using-jquery-core/iterating/)
