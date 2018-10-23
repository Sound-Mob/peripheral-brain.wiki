<h3>Server</h3>
<ul>
 <li>
<h4>Node</h4> 
 </li>
 <li>
<b>what is a server?</b> In computer science, a server is a a software program, or the computer on which that program runs, that provides a specific kind of service to client software running on the same computer or other computers on a network. ... It is a major element of modern operating system and network design.
 </li>
 <li>
<b>what is Node?</b> : Node is an open source cross platform javascript runtime environment designed to execute code outside of a browser. 
 </li>
 <li>
<b>Streams</b> : A node stream is a method of transferring large amounts of data on mobile devices or websites by breaking the file or data down into manageable chunks.
 </li>
 <li>
<b>How does Node compare to other server-side technologies</b> : NodeJS is known for event driven I/O server-side Javascript environments based on Chrome's V8 Engine. It's advantages vs other server-side technologies? First, it's speed, it uses Javascript on the back end and run's on google's V8 engine which compiles the Javascript directly into machine code making it blazingly fast. Second, NPM modules are an ever increasing source of tools and modules built specifically to work with Node. Third, Node's event driven architecture is useful for real-time applications, ie. chat and games. Since both the front end and back end are written in Javascript, it will sync faster. Fourth, productivity will see an increase since merging the front-end and back-end into a single entity will be efficient. According to a report from PayPal, since switching to NodeJS, they estimated a 2x increase in developer productivity.
 </li>
 <li>
<b>why Node is useful, why it might suck</b>: Please read the above answer, NodeJS's strengths are also its weaknesses. Since it is single threaded it will be hard to take advantage of better hardware ie. multiple cores/processors. The asynchronous nature of NodeJS which is a great strength can also be considered a weakness in the context of CPU intensive tasks that would slow down the process.
 </li>
 <li>
<b>Useful packages</b>: Useful packages for NodeJS? Most of these will be found on NPM, this is a strength that node has because there are many developers using it, there will be many developers testing, troubleshooting and group thinking packages that can make everyone's lives easier. In order to find the best packages simply go to NPM and navigate to the highest rated packages, or most downloaded packages and do your own research to determine the if you can use it for your project.
 </li>
 <li>
<b>Node-inspector</b>: According to node-inspector's github it is a debugger interface for Node.js applications that uses the Blink Developer Tools, this is something we will not be using according to the overview on github. <br><i>Since version 6.3, Node.js provides a built-in DevTools-based debugger which mostly deprecates Node Inspector, see e.g. this blog post to get started. The built-in debugger is developed directly by the V8/Chromium team and provides certain advanced features (e.g. long/async stack traces) that are too difficult to implement in Node Inspector.</i>
 </li>
 <li>
<b>Nodemon</b>: Nodemon is a tool used to launch node, simply npm install nodemon and you now have a tool that will relaunch your node server when changes are made. The official description of this package is <br> <i> 
nodemon is a tool that helps develop node.js based applications by automatically restarting the node application when file changes in the directory are detected.
nodemon does not require any additional changes to your code or method of development. nodemon is a replacement wrapper for node, to use nodemon replace the word node on the command line when executing your script. </i>
 </li>
 <li>
<b>Express</b>: According to <a href="expressjs.com">expressjs.com</a> Express is a <i> fast, unopinionated, minimalist web framework for Node.JS </i> 
 </li>
 <li>
<b>vs. HAPI, Koa, and others</b>: All three of these frameworks have a lot in common, they can create a server with just a few lines of code and make creating a REST API very simple. Here is a quick summary taken from this article <a href="https://www.airpair.com/node.js/posts/nodejs-framework-comparison-express-koa-hapi">comparing the three.</a> <br> <i> Express is definitely the most popular and most recognized framework of the three. It is almost a reaction to first create a server using Express when starting new development on an application but hopefully now there might be some thought involved whether to use Koa or Hapi as an alternative. Koa shows real promise for the future and is ahead of the pack with embracing ES6 and the web component ideology that the web development community is moving towards. Hapi should be the first consideration for large teams and large projects. It pushes for configuration over code which almost always benefits teams and the re-usability most teams strive towards. </i>

 </li>
 <li>
<b>Middleware</b>: According to <a href="https://expressjs.com/en/guide/using-middleware.html"> ExpressJS </a>, <i>Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.</i>
 </li>
 <li>
<b>Router</b>: <a href="https://expressjs.com/en/guide/routing.html">Routing refers to how an application’s endpoints (URIs) respond to client requests. </a>
 </li>
<li>
<h3>
  Client
</h3>
</li>
  <li>
    <b>jQuery</b>: jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers. With a combination of versatility and extensibility, jQuery has changed the way that millions of people write JavaScript. <a href="https://jquery.com/"> jquery.com</a>
  </li>
  <li>
    <b>D3</b>: According to <a href="d3js.org"> d3js.org </a> <i>D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.</i> <br> Their introduction states <br> <i> D3 allows you to bind arbitrary data to a Document Object Model (DOM), and then apply data-driven transformations to the document. For example, you can use D3 to generate an HTML table from an array of numbers. Or, use the same data to create an interactive SVG bar chart with smooth transitions and interaction.

D3 is not a monolithic framework that seeks to provide every conceivable feature. Instead, D3 solves the crux of the problem: efficient manipulation of documents based on data. This avoids proprietary representation and affords extraordinary flexibility, exposing the full capabilities of web standards such as HTML, SVG, and CSS. With minimal overhead, D3 is extremely fast, supporting large datasets and dynamic behaviors for interaction and animation. D3’s functional style allows code reuse through a diverse collection of official and community-developed modules. </i>
  </li>
  <li>
    <h3> React </h3>
  </li>
  <li>
    <b>what is React?</b>: React is a javascript library used for building user interfaces. It is maintained by Facebook and a community of developers and companies. It can be used as a base in the development of single-page or mobile applications.
  </li>
  <li>
    <b>compare React vs Angular</b>: This is an extremely lengthy topic, here instead is a very recent article detailing the differences between <a href="https://appinventiv.com/blog/react-vs-angular">Angular and React.</a> 
  </li>
<li>
  <b>React Native</b>: According to <a href="https://facebook.github.io/react-native/"> React Native </a> <i> React Native lets you build mobile apps using only JavaScript. It uses the same design as React, letting you compose a rich mobile UI from declarative components. With React Native, you don't build a "mobile web app", an "HTML5 app", or a "hybrid app". You build a real mobile app that's indistinguishable from an app built using Objective-C or Java. React Native uses the same fundamental UI building blocks as regular iOS and Android apps. You just put those building blocks together using JavaScript and React. </i>


</li>
<li>
  <b>JSX</b>: JSX is a syntax extension to Javascript. It is recommended to use JSX with react to describe what the UI should look like. Although it might look like a template language, it comes with the full power of Javascript. JSX produces React Elements. <a href="https://reactjs.org/docs/introducing-jsx.html">JSX</a>
</li>
<li>
    <h3>Angular</h3>
</li>
<li>
    <b>What Is Angular?</b>: 
Angular is a platform that makes it easy to build applications with the web. Angular combines declarative templates, dependency injection, end to end tooling, and integrated best practices to solve development challenges. Angular empowers developers to build applications that live on the web, mobile, or the desktop
  </li>
  <li>
      <b>Ionic</b>: The open source <a href="https://ionicframework.com/what-is-ionic">Ionic Framework</a> features a rich library of front-end building blocks and UI components that make it easy to design beautiful, high-performance mobile and Progressive Web Apps using web tech like HTML, CSS and Javascript.
</li>
    <li>
        <b>compare React vs Angular</b>: This is an extremely lengthy topic, here instead is a very recent article detailing the differences between <a href="https://appinventiv.com/blog/react-vs-angular">Angular and React.</a> 
      </li>
      <li>
          <b>Angular 1.x vs Angular 2</b>: The biggest change from Angular1 to Angular 2++ is typescript, which is a superset of Javascript, giving angular a compile phase to help catch errors before they ever get into run time.
        </li>
        <li>
          <b>Typescript</b>: Superset of Javascript, primarily provides optional static typing, classes and interfaces. Catch errors as you TYPE! 
        </li>
        <li>
          <h3>Backbone</h3>
        </li>
        <li>
          <b>what is Backbone?</b>: According to <a href="backbonejs.org">BackboneJS.org</a> Backbone gives structure to web applications by providing models with key-value bindings and custom events, collections with a rich API of enumerable functions, views with declaritive event handling, and connects it all to your existing API over a restful JSON interface.
        </li>
        <li>
          <b>why Backbone is useful, why it might suck</b>: Backbone applications take up a big portion of the existing internet, new developers should touch backbone at least to familiarize themselves with how it works and why things have changed and moved away from it.
        </li>
        <li>
          <h3>  Ember </h3>
          </li>
          <li>
            <b>what is Ember?</b>: <a href="https://ionicframework.com/what-is-ionic">EmberJS</a> is a framework used by companies like Microsoft, Netflix, Heroku. It is an open-source web framework based on the MVVM pattern. It allows developers to create SAP web applications by incorporating common idioms and best practices into the framework.
          </li>
          <li>
            <b>why Ember is useful, why it might suck</b>  Here is a list of it's pros and cons. <a href="https://www.slant.co/versus/34/10513/~ember-js_vs_react"> Ember v React </a>
          </li>
          <li>
            <h3>
              Code management
            </h3>
          </li>
          <li>
            <b>git</b>: is a version-control system for tracking changes in computer files and coordinating work on those files among multiple people. It is primarily used for source-code management in software development, but it can be used to keep track of changes in any set of files.
          </li>
          <li>
            <b>git basics</b>: Here are the <a href="https://git-scm.com/book/en/v2/Getting-Started-Git-Basics"> Git Basics </a> according to Git.
          </li>
          <li>
            <b>git gotchas</b>: Here are a list of common git problems according to <a href="https://www.codementor.io/citizen428/git-tutorial-10-common-git-problems-and-how-to-fix-them-aajv0katd">codementor.io</a>
</li>
<li>
  <b>why do people refer to "the SHA-1"?</b>: SHA-1 is a cryptographic hash function which takes an input and produces a 160 bit hash value known as a message digest, typically rendered as a hexadecimal number, 40 digits long. SHA-1 has not been considered secure since 2005. In the context of Git <i>Git stores all data in “objects.” Each object is named after the SHA-1 hash of its contents, and objects refer to each other by their SHA-1 hashes. If two distinct objects have the same hash, this is known as a collision. Git can only store one half of the colliding pair, and when following a link from one object to the colliding hash name, it can’t know which object the name was meant to point to.
<br>
Two objects colliding accidentally is exceedingly unlikely. If you had five million programmers each generating one commit per second, your chances of generating a single accidental collision before the Sun turns into a red giant and engulfs the Earth is about 50%.
</i>
<br>
and here is a link to the github blog that explains what happened in March 2017. 
<br>
<a href="https://blog.github.com/2017-03-20-sha-1-collision-detection-on-github-com/">SHA-1 collision detection on GitHub.com</a>

</li>
<li>
  <b>merge vs rebase debate. where do you stand?</b>: Currently, the debate between merge and rebase is very controversial. <a href="https://www.atlassian.com/git/articles/git-team-workflows-merge-or-rebase"> merge vs rebase </a>
</li>
<li>
  <b>GitHub</b>: GitHub Inc. is a web-based hosting service for version control using Git. It is mostly used for computer code. It offers all of the distributed version control and source code management functionality of Git as well as adding its own features.
</li>
<li>

  <h3>
    Package management
  </h3>
</li>

<li>
    apt-get
  </li>
  <li>
      brew
    </li>
    <li>
        npm
</li>
<li>

  <h3>
    Dependency management
  </h3>
</li>
<li>
Webpack
</li>
<li>
Browserify
</li>
<li>
nvm
</li>
<li>
<h3>
  Deployment
  </h3>
</li>
<li>
AWS
  </li>
  <li>
      Digital Ocean
    </li>
    <li>
        Heroku
</li>
<li>
  
  <h3>
    Concepts
  </h3>
</li>
<hr>
<li>
  <h3>
    Problem-solving
  </h3>
</li>
<hr>
<li>
    problem decomposition
  </li>
  <li>
      Case-based reasoning
    </li>
    <li>
        Back-of-the-envelope
      </li>
      <li>
          "examplify"
        </li>
        <li>
            pattern-matching
          </li>
          <li>
              simplify then generalize
            </li>
            <li>
                Base case, then inductive reasoning
              </li>
              <li>
                  How to apply scientific method to programming?
</li>
<li>
  <h3>
    Programming paradigms
  </h3>
</li>
<li>
    imperative vs. declarative
  </li>
  <li>
      object-oriented
    </li>
    <li>
        functional programming
      </li>
      <li>
          functors / monads
        </li>
        <li>
            higher-order functions
          </li>
          <li>
              lambda expressions
            </li>
            <li>
                Reactive programming
</li>
<li>
  
  recursion
</li>
<li>
    dynamic programming / memoization
  </li>
  <li>
      Limiting the call stack
</li>
<li>
  <h3>
    System design
  </h3>
</li>
<li>
    Client-server
  </li>
  <li>
      Workers
    </li>
    <li>
        Service-oriented architecture
      </li>
      <li>
          Multi-tier architecture
        </li>
        <li>
            MVC
          </li>
          <li>
              MV* (pronounced "MV-star")
            </li>
            <li>
                asynchronous programming
              </li>
              <li>
                  callback hell
                </li>
                <li>
                    multi-threading
                  </li>
                  <li>
                      race condition
                  </li>
                  <li>
                      Pub/sub
</li>
<li>
  Middleware
</li>
<li>
    loose coupling / separation of concerns
  </li>
  <li>
      ReST
    </li>
    <li>
        HTTP "verbs"
      </li>
      <li>
          CRUD
        </li>
        <li>
            what should you consider when you design an API?
          </li>
          <li>
              DRY (related to "single source of truth")
            </li>
            <li>
                single-responsibility principle
              </li>
              <li>
                  idempotency
</li>
<li>
  cohesion versus coupling
</li>
<li>
    statelessness
  </li>
  <li>
      "shared-nothing" architecture
    </li>
    <li>
        abstraction
      </li>
      <li>
          contracts (interfaces) between components
        </li>
        <li>
            modules
          </li>
          <li>
              classes
            </li>
            <li>
                duck typing
              </li>
              <li>
                  data-hiding
                </li>
                <li>
                    interface versus implementation
</li>
<li>
  <h3>
    Networking
  </h3>
</li>
<li>
  TCP/IP
</li>
<li>
    TCP vs. UDP
  </li>
  <li>
      ports
    </li>
    <li>
        socket
      </li>
      <li>
          WebRTC
        </li>
        <li>
          DNS
        </li>
        <li>
          HTTP
        </li>
        <li>
          HTTPS
              </li>
              <li>
                hostnames
</li>
<li>
  domains and subdomains
</li>
<li>
    how email works
  </li>
  <li>
      proxy
    </li>
    <li>
        reverse proxy
      </li>
      <li>
          load balancer
        </li>
        <li>
            MIME types
          </li>
          <li>
              URI
            </li>
            <li>
                CDN
              </li>
              <li>
                  DDOS
                </li>
                <li>
                  standards/RFC's
                </li>
                <li>
                  what really happens when you upload a file?
                </li>
                <li>
                  <h3>
                    Operationalizing / Productionizing your system
                  </h3>
                </li>
<li>
  Scaling
</li>
<li>
    vertical scaling
  </li>
  <li>
      horizontal scaling
    </li>
    <li>
        sharding
      </li>
      <li>
        caching
      </li>  
      Database replication
    </li>  
    <li>
      Monitoring
    </li>  
    <li>
      Configuration management
    </li>                
    <li>
      Branch management
    </li>  
    <li>
      <h3>
        Project management
      </h3>
    </li>  
    <li>
      Release management
    </li>  
    <li>
      Agile vs waterfall
    </li>  
    <li>
      MVP
    </li>  
    <li>
      <h3>
        Testing and writing testable code
      </h3>
    </li>  
    <li>
        Try / Catch
              </li>  
              <li>
                  Black-box vs white-box
                </li>  
                <li>
                     Regression testing
                  </li>  
                  <li>
                    Unit testing vs integration testing
                  </li>  
                  <li>
                    Smoke-testing vs end-to-end testing
                      </li>  
                      <li>
                          Testing libraries
                        </li>  
                        <li>
                          selenium
                          </li>  
                          <li>
                            Debugging with Chrome Dev Tools
                          </li>  
                          <li>
                             mocha, chai, etc
                  </li>  
                  <li>
                      can you use these on the fly? no harness or setup provided...
                    </li>  
                    <li>
                        Continuous integration
                      </li>  
                      <li>
                          online CI services
                        </li>  
                        <li>
                            Jenkins
                          </li>  
                          <li>
                              Mocking & Stubbing
                            </li>  
                            <li>
                                How testing improves system design
                              </li>  
                              <li>
                                    <h3>
                                      Security
                                    </h3>
        </li>  
        <li>
           Hashing vs encryption
        </li>  
        <li>
            Authentication vs authorization
          </li>  
          <li>
              Common encryption ciphers
            </li>  
            <li>
                Public-Private Key Encryption
              </li>  
              <li>
                  oAuth
                </li>  
                <li>
                  Same-origin policy
                </li>  
                <li>
                  XSS
                    </li>  
                    <li>
                        CORS
                      </li>  
                      <li>
                            <h3>
                              Data structures
                            </h3>
        </li>  
        <li>
          Linked lists
        </li>  
        <li>
            Strings
          </li>  
          <li>
              Arrays
            </li>  
            <li>
                Trees
              </li>  
              <li>
                  Binary search tree
                </li>  
                <li>
                    Trie
                  </li>  
                  <li>
                      Heap
                    </li>  
                    <li>
                        Stacks
                      </li>  
                      <li>
                          Queues
                        </li>  
                        <li>
                          FIFO vs LIFO
                          </li>  
                          <li>
                              Dequeue
                            </li>  
                            <li>
                                Graphs
                              </li>  
                              <li>
                                  Hash tables
        </li>  
        <li>
           <h3>
            Algorithms
          </h3>
        </li>  
        <li>
             Big-O
          </li>  
          <li>
              Search
            </li>  
            <li>
                Sort
              </li>  
              <li>
                  Bubble sort
                </li>  
                <li>
                    Merge sort
                  </li>  
                  <li>
                      Insertion sort
                    </li>  
                    <li>
                        Quick sort
                      </li>  
                      <li>
                          Radix sort
                        </li>  
                        <li>
                            Time and Space Complexity (Big O notation)
                          </li>  
                          <li>
                            <h3>
                              How computers work
                            </h3>
                          </li>  
                          <li>
                               Memory
                            </li>  
                            <li>
                                Speed of different data storage options
                              </li>  
                              <li>
                                  What does the OS really do when your program instantiates an object?
                                </li>  
                                <li>
                                    Memory management
                                  </li>  
                                  <li>
                                      What does "swapping to disk" mean? Why would you care?
                                    </li>  
                                    <li>
                                        Garbage collecting
                                      </li>  
                                      <li>
                                          Index / Search
                                        </li>  
                                        <li>
                                            Binary stuff
                                          </li>  
                                          <li>
                                              Bit-twiddling
                                            </li>  
                                            <li>
                                                What are "floating point errors"?
                                              </li>  
                                              <li>
                                                  Code interpretation and compilation
                                                </li>  
                                                <li>
                                                    Call stacks
                                                  </li>  
                                                  <li>
                                                      What is a stack overflow?
        </li>  
        <li>
          common unix command line utilities
        </li>  
        <li>
            How does the internet work
        </li>  
        <li>
          What is the 'full stack'?
        </li>  
        <li>
          What is a cookie?
 </li>
      </ul>

