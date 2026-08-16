<<<<<<< HEAD
# javascript-notes
Comprehensive JavaScript DOM notes covering DOM manipulation, element selection, content updates, traversal, and modern selectors with practical examples for beginners.
=======
# ***Javascript Fundamentals*** 

# 1. What is Javascript
JavaScript serves as the architect in the realm of web development, forming the structural framework alongside HTML and CSS. Positioned as the third layer in the layered language model, JavaScript orchestrates the creation of dynamic and interactive web pages and applications. This versatile, object-oriented scripting language adheres to the ECMAScript specification, embracing a multi-paradigm approach that encompasses event-driven, functional, and imperative programming styles.
```mermaid
flowchart TD
    A["📄 Document"]

    A --> B["Root Element<br/>&lt;html&gt;"]

    B --> C["Element<br/>&lt;head&gt;"]
    C --> D["Element<br/>&lt;title&gt;"]
    D --> E["Text<br/>I am a Page Title"]

    B --> F["Element<br/>&lt;body&gt;"]

    F --> G["Element<br/>&lt;h1&gt;"]
    G --> H["Text<br/>I am a Heading"]
    G -.-> I["Attribute<br/>align='center'"]

    F --> J["Element<br/>&lt;p&gt;"]
    J --> K["Text<br/>I am a Paragraph"]
    J -.-> L["Attribute<br/>style='background-color:red'"]

    F --> M["Element<br/>&lt;img&gt;"]
    M -.-> N["Attribute<br/>src='myImage.png'"]

    classDef document fill:#16a34a,color:#fff,stroke:#0f5132,stroke-width:2px;
    classDef root fill:#1e3a8a,color:#fff,stroke:#000,stroke-width:2px;
    classDef element fill:#3b82f6,color:#fff,stroke:#1d4ed8,stroke-width:2px;
    classDef text fill:#ef4444,color:#fff,stroke:#991b1b,stroke-width:2px;
    classDef attribute fill:#86efac,color:#000,stroke:#166534,stroke-width:2px;

    class A document;
    class B root;
    class C,D,F,G,J,M element;
    class E,H,K text;
    class I,L,N attribute;
```

While HTML provides the structure and CSS provides the styling, JavaScript adds behavior and functionality.

| Technology	| Purpose |
|:--------|:------|
| HTML	| Creates the structure of a webpage |
| CSS	| Styles and designs the webpage |
| JavaScript	| Adds interactivity and logic |



```mermaid
mindmap
  root((JavaScript))
    Respond to User Actions
    Change HTML Content
    Change CSS Styles
    Show or Hide Elements
    Validate Forms
    Create Animations
    Fetch Data from Servers, APIs
    Build Complete Web Applications
```

# 2 Ways to Embed JavaScript
JavaScript can be added to HTML in **3 ways**:
```mermaid
flowchart TD
    A[JavaScript]

    A --> B[Inline JavaScript]

    A --> C[Internal JavaScript]

    A --> D[External JavaScript]
```

# a`)`Inline JavaScript
-JavaScript is written directly inside an HTML element using event attributes like onclick, onchange, etc.
-Useed for small examples and testing
-It is simple but difficult to maintain.
-Example:
```
<button onclick="alert('Hello')"> Click Me </button>
```

# b`)`Internal JavaScript
-JavaScript is written inside a `<script>` tag within the same HTML file, usually in the `<head>` or before the closing `</body>` tag.
-Used for small websites or single-page applications.
-Example:
```
<script>
  console.log("Hello from internal script");
</script>
```

# c`)`External JavaScript
-JavaScript is stored in a separate .js file and linked to the HTML using the `<script src="..."></script>` tag.
-It improves readability, reusability, maintainability, and browser caching, making it the preferred method for most web applications.
-Example:
```
<script src="script.js"></script>
```
***#NOTE***:
**Best Practice**: Use External JavaScript for real-world projects because it keeps your HTML clean and allows the same JavaScript file to be reused across multiple web pages.

# Defining Functions:
-> A function definition consists of the function keyword following by:-

*) The name of the function.
*) A list of parameters to the function,enclosed in paranthesis and separated by commas.
*) The javascript statements that define the function,enclosed in curly braces,{/*...*/}.

#Example:=
function square(number) {
  return number * number;
}

#Calling Function:
-> Calling the function actually performs the specified actions with the indicated parameters. For example, if you define the function squareFunctions must be in scope when they are called, but the function declaration can be hoisted (appear below the call in the code).

#Example:-
function factorial(n) {
  if (n === 0 || n === 1) {
    return 1;
  }
  return n * factorial(n - 1);
}
#Function Parameters:
-> In JavaScript, parameters of functions default to undefined. However, in some situations it might be useful to set a different default value. This is exactly what default parameters do.
#Example:-
a.) function multiply(a, b) {
   b = typeof b !== "undefined" ? b : 1;
   return a * b;
 }

 console.log(multiply(5)); // 5

b.)function multiply(a, b = 1) {
  return a * b;
}

console.log(multiply(5)); // 5

->Rest parameters
The rest parameter syntax allows us to represent an indefinite number of arguments as an array.

#Example:-
function multiply(multiplier, ...theArgs) {
  return theArgs.map((x) => multiplier * x);
}

const arr = multiply(2, 1, 2, 3);
console.log(arr); // [2, 4, 6]

# Where to Put`<script>` 
The location of the`<script>`tag affects when JavaScript is loaded and executed. Choosing the right location helps improve page performance and prevents errors.
| Location	| Description	| Advantages	| Disadvantages |
|:--------|:------:|:------:|:------:|
| Inside`<head>`| JavaScript is loaded before the HTML body.	| Suitable for scripts that must load early.	| HTML elements may not exist yet, causing DOM-related errors and slower page rendering. |
| Before`</body>`| JavaScript is loaded after the HTML content has been parsed.	| Ensures all HTML elements are available, improves page loading, and reduces errors.	| Scripts start downloading only after the HTML is parsed. |

# 3. What is the DOM?
DOM stands for ***Document Object Mode***l.
-The browser converts an HTML document into a tree-like structure of objects called the DOM.
-JavaScript uses the DOM toaccess, modify, add, or remove elements, change text, update styles, and respond to user actions.
-Example
```
<!DOCTYPE html>
<html>
  <head>
      <title>DOM Example</title>
  </head>
  <body>
      <section>
        <aside class="sidebar">
          <h1></h1>
        </aside>
        <main class="content">
          <ul>
            <li></li>
            <li></li>
            <li></li>
          </ul>
        </main>
      </section>
  </body>
</html>
```
-DOM tree:
```mermaid
flowchart TD
    A[Document]
    A --> B[html]

    B --> C[head]
    B --> D[body]

    C --> E[title]

    D --> F[section]

    F --> G[aside.sidebar]
    F --> H[main.content]

    G --> I[h1]

    H --> J[ul]

    J --> K[li]
    J --> L[li]
    J --> M[li]
```
***#NOTE***
Open Chrome DevTools → Console tab → you can write JS directly here to poke at the DOM and see what gets returned.
document.getElementByTagName("h1")

# 4. Selecting Elements — getElement... Methods
Before modifying an element, JavaScript must first select it.

## getElementById
Selects one element using its ID.
returns a single value since id is unique for each element/tag.
Example:
```
document.getElementById("list");
``` 
## getElementsByClassName
Selects all elements with a given class.
Returns an HTMLCollection (array-like or list)all elements that have same class.
Example:
``` 
document.getElementsByClassName("sidebar")
```
## getElementsByTagName
Selects elements by HTML tag.
Example:
``` 
document.getElementsByTagName("li")
```
***#NOTE***
 **querySelector()/ querySelectorAll()**:
  -Modern JavaScript provides two powerful methods for selecting HTML elements using CSS selectors.
  -Unlike the getElement... methods, these functions can select elements using IDs, classes, tags, attributes, pseudo-classes, and more.

  | querySelector() | querySelectorAll() |
  |:--------:| :-----:|
  | selects the first element that matches a specified CSS selector. | selects all matching elements and returns a NodeList. |
  | document.querySelector("li") //returns the first match element | document.querySelectorAll("li") //returns list of all matching elements |

***#NOTE***
In modern JavaScript, developers generally prefer querySelector() and querySelectorAll() because they support all CSS selectors and make code more flexible, readable, and consistent.

# 5. Ways to Change Content
JavaScript can modify webpage content in several ways.
| Method	| Description |
|:--------:| :-----:|
| innerHTML | Changes or retrieves the HTML content inside an element. |
| innerText | Changes or retrieves only the visible text of an element. It ignores hidden text and treats HTML tags as plain text. |
| textContent | Changes or retrieves all text inside an element, including hidden text. It does not parse HTML tags. |

# 6.Selecting an Element and Changing it
Selecting element:
```
document.querySelector('.content ul li')
```
It selects first li inside the ul inside content class as querySelector`()`returns a single value. 

Changing Color:
```
document.querySelector('.content ul li').style.color="blue"
// 'color: blue'
```
Changing Text:
```
document.querySelector('.content ul li').textcontent = "JavaScript"
// 'JavaScript'
```
# 7. :nth-child() Selector — Selecting by Position
The :nth-child() selector selects an element based on its position among its siblings.
-It is commonly used with querySelector() and querySelectorAll().
 Example:
 ```
 document.querySelector("li:nth-child(2)")
 document.querySelectorAll("li:nth-child(even)")
 ```

# 8. Selecting by Attribute
JavaScript can select elements based on HTML attributes using CSS attribute selectors with querySelector() or querySelectorAll().
Example:
```
document.querySelector('[class="sidebar"]')
document.querySelector('input[type="password"]')
```

# 9. DOM Traversal
-DOM Traversal means moving from one element to another within the DOM tree.
-It allows JavaScript to find related elements such as a parent, child, or sibling. 
-Traversing helps you locate and manipulate specific elements without searching the entire document.
| Property	| Description | Example |
|:--------| :-----:| :-----:| 
| .parentElement	| Gives the element directly above (parent) | document.querySelector('main').parentElement |
| .children	| Gives all direct children as an HTMLCollection | document.querySelector('ul').children |
| .firstElementChild	| The first child element | document.querySelector('ul').firstElementChild | 
| .lastElementChild	| The last child element | document.querySelector('ul').lastElementChild |
| .nextElementSibling |	The next element beside it, within the same parent | document.querySelector('li').nextElementSibling |
| .previousElementSibling |	The previous element within the same parent | document.querySelector('li').previousElementSibling |

```mermaid
flowchart TD

    W["🪟 Window"]
    D["📄 Document"]
    H["<html>"]

    HE["<head>"]
    B["<body>"]

    DIV["<div>"]
    SCRIPT["<script>"]

    IMG["<img>"]
    H1["<h1>"]
    P["<p>"]
    DIV2["<div>"]

    W --> D
    D --> H

    H --> HE
    H --> B

    B --> DIV
    B --> SCRIPT

    DIV --> IMG
    DIV --> H1
    DIV --> P
    DIV --> DIV2

    %% Relationship labels
    B -. Parent .-> Parent["Parent"]
    SCRIPT -. Sibling .-> Sibling["Sibling"]
    DIV2 -. Children .-> Children["Children"]

    %% Colors
    classDef window fill:#4FC3F7,stroke:#0277BD,stroke-width:2px,color:#000;
    classDef document fill:#D1C4E9,stroke:#512DA8,stroke-width:2px,color:#000;
    classDef html fill:#FFCDD2,stroke:#D32F2F,stroke-width:2px,color:#000;
    classDef body fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000;
    classDef element fill:#FFE082,stroke:#F9A825,stroke-width:2px,color:#000;
    classDef leaf fill:#EEEEEE,stroke:#757575,stroke-width:2px,color:#000;
    classDef label fill:#BBDEFB,stroke:#1976D2,stroke-dasharray: 5 5,color:#000;

    class W window;
    class D document;
    class H html;
    class B body;
    class DIV,SCRIPT element;
    class IMG,H1,P,DIV2 leaf;
    class Parent,Sibling,Children label;
```




>>>>>>> 01d3508 (upload README file)
