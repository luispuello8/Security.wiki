# HTTP & HTTPS Basics

## What is HTTP?
**HTTP** (HyperText Transfer Protocol) is the basic way your computer talks to websites. It’s like the language they use to chat.

- When you type a website’s name, like `tryhackme.com`, your browser sends an **HTTP request** to the website’s server saying, "Hey, send me the stuff for this page!"
- The server then replies with everything needed to display the page – text, images, videos, etc.

## What is HTTPS?
**HTTPS** is a secure version of HTTP. Think of it like putting a lock on your chat with the website.

- **HTTPS** stands for **HTTP Secure**.
- It encrypts the information, meaning no one else can see or mess with what you’re sending and receiving. This is especially important for things like online banking or shopping.

---

## What is a URL?
A **URL** (Uniform Resource Locator) is the address you type in to visit a website. Think of it like the “home address” for a web page.

Here’s what the different parts mean:

1. **Scheme**: Tells your browser how to access the page, like `http` or `https`.
2. **User**: Used for logging in (you rarely see this part in URLs).
3. **Host**: The main website name, like `tryhackme.com`.
4. **Port**: Like a door number, it tells the server exactly where to go. Common ones are 80 (HTTP) and 443 (HTTPS).
5. **Path**: The specific page you’re trying to reach, like `/view-room`.
6. **Query String**: Extra info you want to send to the server, like `?id=1` (which tells the server exactly what you’re looking for).
7. **Fragment**: A shortcut to jump to a specific part of a page, like `#task3`.

---

## Making a Request
When you go to a website, your browser sends a **request**. Here’s a super simple example:

```plaintext
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/
GET: Asking for the homepage (/).
Host: Specifies the website, like tryhackme.com.
User-Agent: Tells the server what browser you’re using.
Referer: Tells the server which page you came from.
Every request ends with a blank line to signal, "I’m done!"

Example Response
The website then sends back a response. Here’s what it looks like:

plaintext
Copy code
HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html>
<head>
    <title>TryHackMe</title>
</head>
<body>
    Welcome To TryHackMe.com
</body>
</html>
Here’s what each line means:

HTTP/1.1 200 OK: The server is using HTTP 1.1, and "200 OK" means the request was successful.
Server: The software the website uses, like nginx.
Date: The date and time on the server.
Content-Type: The type of data being sent, like HTML, images, etc.
Content-Length: How long the response data is.
Then you see the actual webpage content (HTML), which is what displays on your screen.

Quick Recap:
HTTP: How your browser and websites talk.
HTTPS: A secure, encrypted version of HTTP.
URL: The web address, broken down into parts.
Request: What your browser sends to ask for the page.
Response: What the server sends back, with the data for the webpage.
And remember, HTTPS keeps your info safe and private when you’re online.