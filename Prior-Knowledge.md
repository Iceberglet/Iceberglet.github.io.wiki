# Bite-sized Prior Knowledge (with a flavor of examples!)

1. When you tell your browser to go to a particular website address (URL), it goes to your internet service provider (ISP) and ask the domain name servers (DSN) for the IP address. (e.g. `www.facebook.com` can resolve into IP: `66.220.144.0`, and localhost will be your local machine with IP: `127.0.0.1`) The IP address will let you know where your request is gonna be sent to. A request can be anything from 'Gimme this page, I wanna see it' to 'Here is my username and password, let me log in!'.

2. The server receives your request, and sends you data. Your browser processes this data from Webserver, and if the response is a page, translate it into a page on your display (screen).

3. There is a format for this 'page' that server sends you. It is not txt nor docx, but **HTML**, HyperText Markup Language.

4. It is called HyperText because it is (it sure is!) richer than the mundane, day-to-day, Rich Text. If you don't know what is Rich Text, Basically anything you can send via email is called Rich Text.

5. HTML defines the basic syntax for webpages. A simple HTML can be the following: (Copy the following text into your notepad and save it as something suffixed .html, such as HelloWorld.html)
```HTML
<html>
    <header><title>This is title</title></header>
    <body>
        Hello world
    </body>
</html>
```

6. If you open the .html above with a browser such as chrome, you should be able to see two words: `Hello World`. You might wonder: Where did the rest of the stuff go? Where is `<html>`? `<header>`? `<body>`? Well, at least you should be able to see the `This is title` as the title of your tab. All the `<>` symbols are called **tags**, and also **nodes**. The former is XML name, and the latter is the HTML name. Familiarize yourself with the structure of XML. HTML is simply an XML but has a list of predefined tag names, tag attribute names, etc. The meanings of the tabs should come natural to you now: `html` is the over-arching tag, basically saying: Whatever is inside me is an HTML. `header` contains all the meta-data about your page. and `body` gives you the page body.

7. It is no surprise your `Hello World` at top left appear as banal as it can be: Black in color, at top-left, normal font, no borders...After all, you never said anything about what its color should be, where its position on the page should be, or how big it should be. The fancy styles you might be after are defined by something we call: **CSS**

8. **CSS** is a set of key-value pairs that **are applied to individual tags**. A simple example: `<body style="color:red">Hello World</body>` should make your `Hello World` red. More CSS will come later. For now, just remember it is used to determine the layout, color and size of your page elements.

9. As web development progresses, people soon grow tired of static pages. There is need, as well as capacity to allow more logic processing *within* a page. For example, if someone wants to shop for "Californian Banana" on eBay, he may wish for the textbox to auto-complete his search at "Calif". This cannot be done with just plain HTML and CSS. To satisfy this need, Netscape invented **Javascript** for its browser (Now nobody is using Netscape anymore, but this language persisted through generations of hatred from developers and programmers, and has started to thrive)

10. **Javascript** is invented for page interactions with elements defined in HTML. A common practice, in its early days, is to do something like: *If a button with id='submit' is clicked, verify that user has filled in all fields of the form, and if yes, submit the form to server. If no, pop up an alert.* It can of course go beyond and add, remove, alter stuff in your **HTML** nodes, e.g. change your `Hello World` into `Goodbye`.

11. **Javascript** is more or less loaded together with **HTML**, as part of the page, into the browser display. As computing powers increase, and as chrome is capable of eating away more and more of your memory, the usage of **Javascript** appear less and less "expensive". In fact, we may very well have a page with an HTML as simple as the one given in 5) above, and use Javascript (ReactJS) to build all the blocks.

Congratulations! if you have reached here after reading point by point, you should be tolerant enough of my tutorial styles. Read ahead!



