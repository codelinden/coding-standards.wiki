To ensure consistent code quality throughout our site, we must adhere to these coding standards, formatting and rules.

### Encourage use of ChatGPT.
Using ChatGPT can significantly save time and provide rapid responses and solutions. Typically, the code offered is of high quality, making it a highly recommended resource.

### Do not use jQuery. Always use vanilla JavaScript.
Utilizing vanilla JavaScript minimizes dependencies and file counts by eliminating the need for additional libraries or frameworks.

### Do not implement any third-party / vendor scripts or styles without CTO approval.
Requiring CTO approval for incorporating third-party scripts and styles is a strategic approach that enhances security by preventing potential vulnerabilities from external sources. It also ensures compatibility and performance standards are met, avoiding conflicts with existing code. Additionally, this policy helps manage legal and licensing implications, maintaining a clean and efficient codebase, and aligning external code integrations with the organization's technical and security guidelines.

### Ensure code formatting before submission using Prettier
Ensure to format your code properly before submission by using Prettier through the provided playground link. [https://prettier.io/playground/](https://prettier.io/playground/)

### Do not use import and export without CTO approval.
We employ a monolithic file structure where all utility functions and code pertinent to a specific module or component reside in a single JavaScript file. This practice is geared towards streamlining codebase management and optimizing page load performance by reducing superfluous script file downloads. Additionally, it simplifies the debugging and editing process, as there are fewer individual files to work with in our codebase.

### Always check for the existence of an element before querying it to prevent undefined errors.
```
const element = document.getElementById("myElement");
if (element) {
    // Safely access the element's properties or methods here.
    const text = element.textContent;
} else {
    // Handle the case where the element doesn't exist.
    console.log("myElement does not exist.");
}
```
### Use Debugging Console Logs

Insert the console.log statements where needed during debugging. 

Keep the format intact for consistency. 

Once debugging is completed, comment out the console.log statements to retain them for future reference. 

If they are commented out, they will be removed from the minified file.

Console logs must follow this format:
```
data = "abc123";
console.log('-> Debug flag', ['data = ' + data,	'filename = ' + 'filename.js', 'reference_code = ' + 'm<Q3J1n!']);
console.log('-> Debug flag', ['data = ' + JSON.stringify({ data }), 'filename = ' + 'filename.js', 'reference_code = ' + 'm<Q3J1n!']);

```
Explanation:

'-> Debug flag': This must be unique and descriptive and serves as a unique identifier to indicate it's your debug log.

'data = ' + data: Displays the value of the data variable.

'filename.js = ' + 'filename.js': Represents the filename path for easy identification.

'reference_code = ' + 'ff7sjr3': A unique reference code to locate the log in the file. This code must be obtained from [https://wintelguy.com/passgen.pl](https://wintelguy.com/passgen.pl). The uniqueness of this code is exceptionally high.

### Minimize alert() usage
Prefer console logs; never use alert.

### Minimize the occurrence of timeouts and, wherever feasible, implement or utilize event listeners.
```
// Register the event listener for the 'doXyz' event.
document.addEventListener("doXyz", function(e) {
    console.log("Popup opened event detected!");

    // Additional logic when the event is triggered.
    if (e.detail && e.detail.message) {
        console.log("Message from event:", e.detail.message);
    }
});

// Create a function to dispatch the "doXyz" event.
function triggerDoXyzEvent() {
    // Create a new event with some custom data.
    var event = new CustomEvent("doXyz", {
        detail: {
            message: "This is a custom message for the doXyz event."
        }
    });

    // Dispatch the event on the document.
    document.dispatchEvent(event);
}

// Trigger the event.
triggerDoXyzEvent();
```
### In JavaScript functions, use the args parameter as an array when it's relevant to your code. 
By defining a function with function abc(args) {}, you can utilize args as an array to handle multiple inputs effectively.
```
// Create a function using args.
function exampleFunction(args) {
    console.log('User Name:', args.userName);
    console.log('User Age:', args.userAge);
    console.log('User Email:', args.userEmail);
}

// Create an object with user details.
var userDetails = {
    userName: 'Alice',
    userAge: 30,
    userEmail: 'alice@example.com'
};

// Call the function with the userDetails object.
exampleFunction(userDetails);
```
### Ensure variables, constants and function names are written in camelCase, and they must be both descriptive and succinct. 
Asking chatGPT for these names is recommended. 
```
// Correct.
const maxLoginAttempts = 3;

// Incorrect.
const total_allowed_times_to_login = 3;

// Correct.
function toggleLoginButtonVisibility(elementId) {}

// Incorrect.
function show_hideLoginButton_onClick(elementId) {
```
### Maintain a single empty line to separate functions for clarity. 
```
// Function A.
function calculateSum(a, b) {
    return a + b;
}

// Function B.
function calculateDifference(a, b) {
    return a - b;
}

// Function C.
function calculateProduct(a, b) {
    return a * b;
}
```
### Ensure thorough documentation with extensive comments in the code. 
```
// Function to inds and returns the largest number in an array.
function findLargestNumber(numbers) {
    // Initialize a variable to hold the largest number.
    // Initially set to the first element of the array.
    let largest = numbers[0];

    // Loop through each number in the array
    for (let i = 1; i < numbers.length; i++) {
        // Compare each number with the current largest number.
        if (numbers[i] > largest) {
            // Update 'largest' if a larger number is found.
            largest = numbers[i];
        }
    }

    // Return the largest number found.
    return largest;
}

// Example usage of the function.
const exampleArray = [3, 21, 12, 9, 30, 4];
console.log(findLargestNumber(exampleArray)); // Outputs: 30
```
### Comment format: Utilize the // format for comments. Capitalized. Conclude with a full stop.
Esure there is a space immediately following // . Comments should be lowercase letter, except the first word, which should be capitalized, and they must conclude with a full stop.
```
Correct example:
// Calculate the area.

Incorrect example:
// calculate the area.
// CALCUALTE AREA
/* Calculate the area */
/* calculate the area */
//Calculate the area.
//Calculate the area
// Calculate the area
```
### Ensure comments are both succinct and adequately descriptive. 
[Examples](https://github.com/codelinden/coding-standards/wiki/Comment-examples)

### Variable declarations and querying elements should be placed at the beginning of a function or script. 
```
function setupUserInterface() {
    // Declare variables at the top of the function, including those for querying DOM elements.
    var userInfoDisplay, userStatusIndicator, userPermissionsList;
    var userIdInput;

    // Querying elements from the DOM.
    userInfoDisplay = document.getElementById('userInfoDisplay');
    userStatusIndicator = document.getElementById('userStatusIndicator');
    userPermissionsList = document.getElementById('userPermissionsList');
    userIdInput = document.getElementById('userIdInput');

    // Rest of the function logic, potentially involving interaction with these elements.
    userIdInput.addEventListener('change', function() {
        var userId = this.value;
        updateInterfaceWithUserData(userId);
    });
}

function updateInterfaceWithUserData(userId) {
    // Function to update interface elements based on user data.
    // ...
}

// Example of calling the function.
setupUserInterface();
```
### Always omit spaces between parentheses, brackets, and braces, such as in '(', '{', and '['." 
```
// Incorrect.
const text = alert( "Hello World" );
if ( width > 0 && height > 0 ) {}
isAssetAlreadyAdded( url )
stripVersion( element.getAttribute( elementType === "script" ? "src" : "href" ) )

// Correct.
const text = alert("Hello World");
if (width > 0 && height > 0) {}
isAssetAlreadyAdded(url)
stripVersion(element.getAttribute(elementType === "script" ? "src" : "href"))
```
### Use Double Quotes
Replace each instance of '{string}' with "{string}". 
```
// Incorrect format.
let text = 'This is a string example';

// Correct format.
let text = "This is a string example";
```
### No space between the quotes and parentheses.
Replace ( ' ' ) with (''), ensuring there is no space between the quotes and parentheses.
```
// Incorrect format.
const text = alert( "Hello World" );

// Correct format.
const text = alert("Hello World");
```
### Always terminate lines with a semicolon ';'
To avoid conflicts during code minification and to maintain clarity for developers who may not be familiar with best practices that allow for its omission.
```
// Incorrect format.
const text = alert("Hello World")

// Correct format.
const text = alert("Hello World");
```
### Translate all relevant strings
In order to facilitate translation within your JavaScript code, ensure that every relevant string is processed by the global function executeTranslation('') found in main.js. This step is crucial for enabling seamless translation capabilities.
```
executeTranslation(['class1', 'class2']); // Example with an array of class names
executeTranslation('single-class'); // Example with a single class name
```
### Naming Constants to avoid clashes
To enhance clarity and avoid potential conflicts in naming, it's advisable to prefix constant names with a descriptor related to their function. For instance, instead of using a generic term like userID, a more specific alternative such as chimeUserID should be employed. This practice helps in maintaining organized and unambiguous code, particularly in larger projects where userID may be used in multiple scripts.
```
// Incorrect format.
const userID;

// Correct format.
const chimeUserId;
```
### Translate all relevant strings
In order to facilitate translation within your JavaScript code, ensure that every relevant string is processed by the global function executeTranslation('') found in main.js. This step is crucial for enabling seamless translation capabilities.
```
executeTranslation(['class1', 'class2']); // Example with an array of class names
executeTranslation('single-class'); // Example with a single class name
```
### Use Fetch for Standardization
Instead of Axios, Ajax, or XMLHttpRequest, we exclusively utilize the Fetch API for standardized, modern, and consistent data fetching across our projects.

### WordPress REST API Local URL Format
When defining REST API URLs for local WordPress environments, use a constant like `const apiUrl = /wp-json/fs/v1/translate/;`, which omits the domain name for simplicity and adaptability within the local setup.

### Add a block comment to the top of the file
To create a similar comment for a JavaScript file, you should start with a multi-line comment block (enclosed in /** and */), then provide key details such as the file's purpose, version, author, and any dependencies, each on a new line, and use appropriate tags like @fileoverview, @version, @author, and @dependency for clarity and organization.
```
/**
 * Popup Scripts
 * 
 * @fileoverview Handles popups on the website.
 * @version 1.1
 * @author Linden May
 * @dependency main.js
 */
```
### Use unique classes for query selectors
When working with "Utility-first" or "Atomic" CSS, selecting elements using query selectors can be challenging. It's advisable to refrain from using utility CSS classes or IDs for this purpose. Instead, opt for unique classes dedicated to selection. Make sure that each class you use for querying is linked to a distinct element. To create a unique class name for the element you intend to target, you can use a tool like the one found at https://playground.codelinden.com/randomClassName/. This tool helps generate a unique class name, which you can then apply to your element. Using this approach simplifies your queries, as you only need to target this specific class. If you encounter a class formatted as elm_{string}, it's an indication that this class is uniquely associated with its element, making it straightforward for querying.
```
<!-- Note: elm_QxWbiI is the unique class to identify this element -->
<div class="elm_QxWbiI link"></div>
```
### Code Audit
Ask chatGPT the following questions:
1. Audit this code and provide your views and recommendations {add all your code here}
2. Audit this code, can you see any code that may likely break or result in errors? {add all your code here}
3. Audit this code are there any security considerations? {add all your code here}
4. Audit this code are there any performance considerations? {add all your code here}
5. Audit this code can you identify any potential compatibility issues with different browsers or platforms? {add all your code here}
6. Audit this code are there any best practices or coding standards that this code might not be adhering to? {add all your code here}
7. Audit this code is there any part of this code that might not be scalable or could cause issues as the application grows? {add all your code here}
8. Audit this code are there any dependencies used that are outdated or have known vulnerabilities? {add all your code here}
Update your code accordingly.

### Minify your code
Finally, backup then minify your code and ensure all the tasks are working prefectly in the minified code. To minify your code, visit this link [https://minify-js.com/](https://minify-js.com/). If the minified code breaks, try to establish which part breaks and update the unminified code, then minify again and test. Once confirmed monifed workds seamlessly, restoreto the unminified code and submt for approval stating that you have tested with minified.

It's crucial to remember that before you proceed with minification, all instances of console.logs or console.errors should be commented out. I typically use a search for the string 'console' and then update all occurrences by prefixing them with '//console', effectively commenting them out in a single action."