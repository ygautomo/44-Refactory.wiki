***
### Running Node.js server on Linux?

1. Create working directory

 ```
  pwd
  sudo mkdir /home/root/work
  cd /home/root/work
 ```

2. Create helloworld.js

 ```
  const http = require('http'); // Loads the http module
http.createServer((request, response) => {
    // 1. Tell the browser everything is OK (Status code 200), and the data is in plain text
    response.writeHead(200, {
      'Content-Type': 'text/plain'
    });

    // 2. Write the announced text to the body of the page
    response.write('Hello, World!\n');

    // 3. Tell the server that all of the response headers and body have been sent
    response.end();
  }).listen(1337); // 4. Tells the server what port to be on
 ```

 3. Running Node.js server

  `$ node helloworld.js`

 4. Access Node.js server

  Click on web browser and type : `xxx.xxx.xxx:1337`

 5. You should see following image

  ![image](helloworld.png)

> Written with [StackEdit](https://stackedit.io/).