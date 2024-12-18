# Node.js Architecture! 
There are a lot of great topics presented at continuation. This is a very exciting topic which helps understand more about Node.js architecture. Both new developers interested in trying some Node.js programming or experienced developers using Node.js on a daily basis can benefit from this content. Node.js provides many features and is pretty intuitive to use, but there is a lot going on behind the scenes. Let’s dive deeper into that.

## Node.js dependencies

Before anything it is worth mentioning some of the fundamental technologies used by Node.js:
Javascript programming language
V8 Javascript engine composed of a call stack and a heap
Libuv

Let’s explore how all these components work to be able execute server side applications using Node.js.

## Javascript on browsers vs server with Node.js

HIstorically Javascript programming single-threaded language has been used in web client side applications executed in browsers mostly. 

In this context, Javascript language is interpreted by browsers. User interactions are handled through the browser’s rendering event loop for asynchronous events like mouse click, network requests. Also there are Web APIs available that make it possible to interact with the DOM having dynamic content and other features. 

When talking about the server side of things there is no browser, then Javascript was not an option until the appearance of Node.js. Node.js allows the usage of Javascript because it incorporates Chrome Browser V8 javascript engine API to interpret the language.
But this would not be enough because when talking about asynchronous tasks it needs an event loop to handle them same as browsers have for asynchronous operations. Or actually to interact with operating system resources like files or network requests there is no native way to do it in Javascript then it needs some API simal on how Web APIs are available in browsers to use its resources. This is exactly what Libuv is used for in Node.js, it provides an event loop for asynchronous tasks and an unified API to interact with operating system resources.



## Node internal execution overview

Due to the nature of Javascript language, Node.js runs in a specific operating system process, which is called the “main thread”.

When Node needs to run some synchronous javascript code using V8 dependency, the task is executed using the main thread. If the synchronous task uses operating system resources it executs with Libuv dependency and waits for the operation to finish. It is important not to block the main thread with heavy synchronous tasks because otherwise the entire application would be blocked waiting for them to finish.

When asynchronous javascript code is found, it is handled over Libuv dependency along with javascript callback, which would use operating system resources as needed behind the scenes to complete the tasks and then enqueues javascript callbacks in the event loop. 

The asynchronous tasks using operating system resources are executed outside of the Node.js main thread preventing it from getting blocked, they are executed either using the operating system available async operations or in case there is no async version it would be executed in a different thread available in a thread pool implemented within Libuv. Some heavy CPU operations like encryption or compression, are also executed in the thread pool.


After all sync javascript code finishes its execution, Node js uses Libuv dependency to execute the “event loop” which will coordinate the execution of the javascript callbacks. When a javascript callback has the turn to be executed the V8 dependency is used to execute it, after it finishes the event loop in Libuv will continue its coordination to select the next callback for execution and so on.

Both the event loop in Libuv component and sync javascript code in V8 component are executed using the main thread, when event loop or javascript code executes it can be referenced as it “takes the control”, referring to which of them are using the main thread at the moment.

# Conclusion
Node.js enables javascript in the server side world through its dependencies V8 and Libuv.

