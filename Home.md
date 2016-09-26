# REST api testing made easy .

I am constantly involved in developing backend services for team and
worked on simple framework to test the services. Here is thought behind the framework .

###Http Responses have some constant response ###

Services provide a response to indicate if the request was successful .
Some cases it would be just HTTP Status  =200 , other times its  part of JSON respose
like "status":"OK" . Framework test all the response for this response before procedding
to the actual test

###Set URL , HTTP Headers once### 

Base URL and the HTTP Headers to be setup can be setup once
and can be reused for all the tests .

Use Mustache templates to define HTTP Post and Put Payload


payload for POST and PUT are usually JSON and this can be easily setup as templates
This is the one from my example

  `  {`
      `"firstName":"{{firstName}}",`
      `"lastName":"{{lastName}}",`
      `"phone":"{{phone}}",`
      `"email":"{{email}}"`
    `}`
###Use JSON -&gt; Java Object for data###
Data from the template above has to be populated dynamically .
This can be done from JSON Object. Framework takes care of converting
the JSON data to Java Object for using it in the template

Example of JSON data

   ` {`
       `"firstName":"Arun",`
       `"lastName":"Selvamami",`
       `"phone":"000-000-000",`
       `"email":"arun2dot0@gmail.com"`
    `}`

###Easily setup for multiple environments ###

You can rerun the test for other environments by setting up different data
and changing the Base url

framework is powered by RestAssured , hamcrest and mustache

Check out the code at https://github.com/arun2dot0/TestRest
