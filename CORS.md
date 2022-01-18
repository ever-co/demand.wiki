# CORS Issues

You may encounter CORS-related errors in your browser console during development.
Something like :

```shell 
Access to XMLHttpRequest at 'http://localhost:5500/socket.io/?...' from origin 'http://localhost:4201' 
has been blocked by CORS policy: No 'Access- Control-Allow-Origin' header is present on the requested resource.
```
To solve the problem, we recommend using the [Allow CORS: Access-Control-Allow-Origin](https://chrome.google.com/webstore/detail/allow-cors-access-control/lhobafahddgcelffkeicbaginigeejlf?utm_source=chrome-ntp-icon) extension (on google chrome), which allows you to easily add __" Access-Control-Allow-Origin: *"__ rule to the response header. This solution is the simplest and fastest for the moment.

Otherwise, we have a track that consists in setting the localhost protocol from HTTP to HTTPS directly in the script of the package.js file. 
Which gives something like:

``"script-name": "... && HTTPS=true && ...".`` or ``"script-name": "... && set HTTPS=true && ...".``

Feel free to bring us your contribution on this point if you have any, we will greatly appreciate your help 😀.