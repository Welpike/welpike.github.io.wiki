# Use Welpike redirect.js file

1. include the script in your `<head>`.
> `<script src="https://welpike.github.io/cdn/redirect.js"></script>`

2. create a `<script>` after the `<script>` include tag.
`
> <script> 
> 
>> let url = "https://welpike.github.io/docs.html"; // define the url  
>> delay = 5; // define the time before the redirecting  
>> redirect(url, delay); // call function  
> 
> </script> 
`
3. How does it works ?  

_N.B : This is the source code of redirect.js._

`
> // Welpike - welpike.github.io  
> function redirect(url,delay){  
>
>> url = new URL(url); // transform url from string to "url string"  
>> setTimeout(  
>> 
>>> "document.location.replace(url)", // function that replace the url of the window by the one who we define before  
>>> delay + '000', // convert the delay : milliseconds to seconds to milliseconds  
>> 
>>);
>
>}
`

4. Please enter this tag in the body of your page

> `<p style="font-family:monospace;width: 100%;height: 100%;display: flex;align-items: center;justify-content: center;">Redirect powered by welpike.github.io</p>`

5. Test

> [https://welpike.github.io/docs-test.html](https://welpike.github.io/docs-test.html)