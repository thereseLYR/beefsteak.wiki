(The content for this section was lifted from Samuel's gist page [here](https://gist.github.com/upieez/0f956a21872adcd6634c3e4f0998fa2c))

# What went well
- Excellent name and logo
- Comprehensive documentation which includes your diagrams, userflow, current features and future features
- Using a library 
  - Chart.js 
- Using custom middleware for your protected routes
- Using promises to make code easier to read instead of callbacks for your query
- Handled error cases by catching them in your promises
  - Can enhance further by rendering the error page that you created
- Great use of partials in your `.ejs` to make your code reusable (i.e "single-task-table", "user-chart")
- Simple and easy to use interface when using your app
- App is responsive and can be used on both desktop and mobile

# What can be improved
- Consider removing comments that don't provide any meaning (e.g console.log)
  - Consider removing `console.log` from your codebase entirely and only use it for debugging purposes
- Consider abstracting out longer code into a different function and importing that function from another file
  - Helps to make your code readable 
- Be extremely careful when you are using template literal inside your SQL Query. Use ($1,$2,...) for all your queires instead
- Perhaps using another font might enhance your app's visuals