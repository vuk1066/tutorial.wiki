# Good to knows: 
:monkey:

## What is event delegation

**Event delegation** refers to the process of using event propagation (bubbling) to handle events at a higher level in the DOM than the element on which the event originated. It allows us to attach a single event listener for elements that exist now or in the future.

**Event bubbling** directs an event to its intended target, it works like this: A button is clicked and the event is directed to the button. If an event handler is set for that object, the event is triggered. If no event handler is set for that object, the event bubbles up (like a bubble in water) to the objects parent.

Event delegation allows you to avoid adding event listeners to specific nodes;  instead, the event listener is added to one parent.

```
document.getElementById("myDiv").addEventListener("click",function(e) {
  // e.target was the clicked element
  if (e.target && e.target.matches("a.classA")) {
    console.log("Anchor element clicked!");
  }
});
```

## What is 'this'?
In JavaScript *this* is the current execution context of a function.
When used outside of any function, this refers to the global object (even in "use strict" mode)
In the browser, that would be *window*.
In Node REPL it is *global*
Within Node module it is *module.exports*

When a function executes it gets the this property - a variable with the value of the object that invokes the function where this is used.

```
var numbers = {  
   numberA: 5,
   numberB: 10,
   sum: function() {
       return this.numberA + this.numberB;
   }
};
var test = numbers.sum();
console.log(test);
```

```
function Person (name) {
   console.log(this);  // Person {}
   this.name = name;
   console.log(this);  // Person {name: 'Jane'}
}

const person = new Person('Jane');
```

## Function invocation types
Invocation of a function is executing the code that makes the body of a function, or simply calling the function.

1. function invocation: alert('Hello World!')

2. method invocation: console.log('Hello World!')

3. constructor invocation: new RegExp('\\d')

4. indirect invocation: alert.call(undefined, 'Hello World!')

### Strict mode

The strict mode was introduced in ECMAScript 5.1, which is a restricted variant of JavaScript. It provides better security and stronger error checking.
To enable the strict mode, place the directive 'use strict' at the top of a function body.

Once enable, the strict mode mode affects the execution context, making this to be undefined in a regular function invocation. The execution context is not the global object anymore.

```
function multiply(a, b) {  
  'use strict'; // enable the strict mode
  console.log(this === undefined); // => true
  return a * b;
}
// multiply() function invocation with strict mode enabled
// this in multiply() is undefined
multiply(2, 5); // => 10  
```

## How does prototypal inheritance work?

In JavaScript, all functions are also objects, which means that they can have properties. And as it so happens, they all have a property called `prototype`, which is also an object.

JavaScript supports inheritance only through the prototype property. In case of an inherited object, the prototype property points to the object’s parent. 

```
function Dog() {
}
Dog.prototype.bark = function() {
 console.log(‘woof!’);
};
var fido = new Dog();
fido.bark(); // ‘woof!’
```

by placing bark on Dog.prototype, we made it available to all instances of Dog.

Methods aren’t copied from parent to child. Instead, children have an “invisible link” (prototype chain) back to their parent object.

```
var parent = {
 foo: function() {
 console.log(‘bar’);
 }
};
var child = Object.create( parent );
child.hasOwnProperty(‘foo’); // false
child.foo(); // ‘bar’
```

```

function Rectangle( width, height ) {
 this.width = width;
 this.height = height;
}
Rectangle.prototype.area = function() {
 return this.width * this.height;
};

var rect = new Rectangle( 3, 4 );
rect.area(); // 12

function Square( length ) {
 this.width = this.height = length;
}
Square.prototype = Object.create( Rectangle.prototype );

var square = new Square( 4 );
square.area(); // 16

Square.prototype.diagonal = function() {
 return Math.sqrt( this.area() * 2 );
};

```

## What’s the difference between .call and .apply?

Both .call and .apply are used to invoke functions and the first parameter will be used as the value of this within the function. However, .call takes in a comma-separated arguments as the next arguments while .apply takes in an array of arguments as the next argument. An easy way to remember this is C for call and comma-separated and A for apply and array of arguments.

```.call``` is defined on the function prototype, and therefore available on every function

```
function add(a, b) {
  return a + b;
}
console.log(add.call(null, 1, 2)) // 3
console.log(add.apply(null, [1, 2])) // 3
```
Only if you use call or apply you can modify the this context inside the function.

Unlike other languages - in JavaScript this does not refer to the current object - rather to the execution context and can be set by the caller.

## Creating a bound function

The simplest use of bind() is to make a function that, no matter how it is called, is called with a particular this value. A common mistake for new JavaScript programmers is to extract a method from an object, then to later call that function and expect it to use the original object as its this (e.g. by using that method in callback-based code). Without special care, however, the original object is usually lost. Creating a bound function from the function, using the original object, neatly solves this problem:

```
this.x = 9;    // this refers to global "window" object here in the browser
var module = {
  x: 81,
  getX: function() { return this.x; }
};

module.getX(); // 81

var retrieveX = module.getX;
retrieveX();   
// returns 9 - The function gets invoked at the global scope

// Create a new function with 'this' bound to module
// New programmers might confuse the
// global var x with module's property x
var boundGetX = retrieveX.bind(module);
boundGetX(); // 81
```
## What is the difference between == and ===?

== is the abstract equality operator while === is the strict equality operator. 

## Classes

JavaScript classes provide a much simpler and clearer syntax to create objects and deal with inheritance.

Classes are in fact "special functions", and just as you can define function expressions and function declarations, the class syntax has two components: class expressions and class declarations.

An important difference between function declarations and class declarations is that function declarations are hoisted and class declarations are not. 

The bodies of class declarations and class expressions are executed in strict mode

The constructor method is a special method for creating and initializing an object created with a class. There can only be one special method with the name "constructor" in a class.

A constructor can use the super keyword to call the constructor of a parent class.

Class bodies are implicitly in strict mode

```
class Point {
    constructor(x, y) {
        this.x = x
        this.y = y
    }

    toString() {
        return '[X=' + this.x + ', Y=' + this.y + ']'
    }
}

class ColorPoint extends Point {
    static default() {
        return new ColorPoint(0, 0, 'black')
    }

    constructor(x, y, color) {
        super(x, y)
        this.color = color
    }

    toString() {
        return '[X=' + this.x + ', Y=' + this.y + ', color=' + this.color + ']'
    }
}

console.log('The first point is ' + new Point(2, 10))  //The first point is [X=2, Y=10] 
console.log('The second point is ' + new ColorPoint(2, 10, 'green')) //The second point is [X=2, Y=10, color=green] 
console.log('The default color point is ' + ColorPoint.default()) //The default color point is
```

## Arrow function

- has an implicit return
- does not create a new context (no need to .bind ```this```)

```
this.setState((nextState) => {
  console.log(nextState)
  return {
    repos: repos
  }
});
```

becomes this:

```
this.setState((nextState) => console.log(nextState) || ({
  repos: repos
}));
````

## Headless browser

A headless browser is a web browser without a graphical user interface.

Headless browsers provide automated control of a web page in an environment similar to popular web browsers, but are executed via a command-line interface or using network communication. They are particularly useful for testing web pages as they are able to render and understand HTML the same way a browser would, including styling elements such as page layout, colour, font selection and execution of JavaScript and AJAX which are usually not available when using other testing methods.

## Snapshot Testing

Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.
A typical snapshot test case for a mobile app renders a UI component, takes a screenshot, then compares it to a reference image stored alongside the test. The test will fail if the two images do not match: either the change is unexpected, or the screenshot needs to be updated to the new version of the UI component.

## DOM

The Document Object Model (DOM) is an application programming interface (API) for valid HTML and well-formed XML documents. It defines the logical structure of documents and the way a document is accessed and manipulated. 

It represents the page so that programs can change the document structure, style and content. The DOM represents the document as nodes and objects. That way, programming languages can connect to the page.

A Web page is a document. This document can be either displayed in the browser window, or as the HTML source. But it is the same document in both cases. The Document Object Model (DOM) represents that same document so it can be manipulated. The DOM is an object-oriented representation of the web page, which can be modified with a scripting language such as JavaScript.

```var paragraphs = document.getElementsByTagName("P");```

The short example above, is written in JavaScript, but it uses the DOM to access the document and its elements. The DOM is not a programming language, but without it, the JavaScript language wouldn't have any model or notion of web pages, HTML documents, XML documents, and their component parts (e.g. elements). Every element in a document—the document as a whole, the head, tables within the document, table headers, text within the table cells—is part of the document object model for that document, so they can all be accessed and manipulated using the DOM and a scripting language like JavaScript.

## SVG versus Canvas

SVG is XML based, which means that every element is available within the SVG DOM. You can attach JavaScript event handlers for an element. ... If attributes of an SVG object are changed, the browser can automatically re-render the shape. Canvas is rendered pixel by pixel.

SVG is like a "draw" program. The drawing is specified as drawing instructions for each shape and any part of any shape can be changed. Drawings are shape-oriented.

Canvas is like a "paint" program. Once the pixels hit the screen, that is your drawing. You cannot change shapes except by overwriting them with other pixels. Paintings are pixel-oriented.

Being able to change drawings is very important for some programs; e.g. drafting apps, diagramming tools, etc. So SVG has an advantage here.

Getting great animation performance for user-manipulation via mouse drags is easier with Canvas than SVG.

**Canvas**

* a javascript API for drawing vector graphics to a bitmap of a specific size
* Pixel based (Dynamic .png)
* Single HTML element.(Inspect element in Developer tool. You can see only canvas tag)
* Modified through script only
* Event model/user interaction is granular (x,y)
* Performance is better with smaller surface, a larger number of objects (>10k), or both

**SVG**

* a document format for scalable vector graphics
* Shape based
* Multiple graphical elements, which become part of the DOM
* Modified through script and CSS
* Event model/user interaction is abstracted (rect, path)
* Performance is better with smaller number of objects (<10k), a larger surface, or both

## Progressive Enhancement and Graceful Degradation?

The direction from a chosen **baseline** for each concept is different.

Graceful Degradation starts at a ideal user experience level and decreases depending on user agent capabilities down to a minimum level, catering for agents that don't support certain features used by the baseline.
When you build something cool but it is not supported in every browser so you need to apply patches.

Progressive Enhancement starts at a broad minimum user experience and increases depending on user agent capabilities up to a more capable level, catering for agents that support more advanced features than the baseline. 
Building something that just works, on an entry level, everywhere, through the most basic methods available, to provide all the functionality that the user needs.





