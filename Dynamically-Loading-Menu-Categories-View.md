## How to get the data

All of the data are stored as JSON data at http://davids-restaurant.herokuapp.com/categories.json . This is a Ruby on Rails app. 

The fact that the data is located on a different URL is a bit of a problem due to the "same source" or "same origin" rule. What that means is that if you load JavaScript that tries to reach out through ajax, the browser will stop activity and not allow it because it's running as you. If JavaScript was allowed to reach out to other domain names that it shouldn't be able to access. 

So how can we get the data? That's where a technology called Cross Origin Resource Sharing (CORS) comes in. CORS has some HTTP headers that let the browser know that it is safe. 

**Tip:** Looking at JSON data in Chrome developer tools will structure it in a more readable way. 

