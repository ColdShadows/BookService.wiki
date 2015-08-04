Q1. What attribute makes a one way data binding?

A. The "data-bind" attribute creates a binding from the HTML to the view model.

Q2. What attribute creates a list of elements?

A. The line /* <!-- <ul class="list-unstyled" data-bind="foreach: books"> //--> */ in our code is what created the list of elements. It loops through each book and binds them into the list.

Q3. What URL does the JavaScript use to load the data from the server? What method is called in your server code?

A. The JavaScript is using the URL "~/bundles/app" to load the data from the server. The method that is called to load the data is the "getAllBooks()" inside of app.js.  
