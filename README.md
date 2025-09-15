# comp101-lab2
You have created a GitHub repository and want to share it with your friend Bob by
sending him the repository link. When Bob clicks the link in his web browser, some
communication happens over the internet. Explain step by step what happens using the
concepts of client and server. In your explanation, make sure to mention:
• Which device acts as the client
• Which device acts as the server
• How Bob’s browser requests the repository content
• How the server responds and sends the content back to Bob

step 1 Bob is using a device like a laptop with a web browser

As soon as he clicks the link, his browser starts the process to request the content of that web page.

step 2
The browser first needs to find out where GitHub’s servers are 
It uses the Domain Name System to translate github.com into an IP address 

step 3 
Once the IP address is found, Bob’s browser opens GitHub’s server using the HTTPS protocol.

This involves a TCP/IP handshake, and then a TLS/SSL handshake to establish an encrypted connection.

step 4 

Bob’s browser sends an HTTP GET request to GitHub’s server.

The request means: "Please send me the page at this location."

step 5 
GitHub’s server receives the request and processes it.

It locates the repository page and prepares the necessary code, and other assets like images .

step 6 
The server sends an HTTP response back to Bob’s browser.

This response contains a status code 
The actual web page content in HTML format

step 7
Bob’s browser receives the data and starts rendering the page.

It displays the GitHub repository as a normal web page, and Bob can now see the files, README, and other content in your repository.
