# Javascritpt Code Rules
1. Do not use jQuery. Always use vanilla JavaScript.
2. Do not implement any third-party / vendor scripts or styles without CTO approval.
3. Do not use import and export without CTO approval. We employ a monolithic file structure where all utility functions and code pertinent to a specific module or component reside in a single JavaScript file. This practice is geared towards streamlining codebase management and optimizing page load performance by reducing superfluous script file downloads. Additionally, it simplifies the debugging and editing process, as there are fewer individual files to work with in our codebase.
4. Always check for the existence of an element before querying it to prevent undefined errors. [Example](https://github.com/codelinden/coding-standards/wiki/Javascritpt-Code-Standards#1-always-check-for-the-existence-of-an-element-before-querying-it-to-prevent-undefined-errors)
5. Minimize the occurrence of timeouts and, wherever feasible, implement or utilize event listeners. [Example](https://github.com/codelinden/coding-standards/wiki/Javascritpt-Code-Standards#2-minimize-the-occurrence-of-timeouts-and-wherever-feasible-implement-or-utilize-event-listeners)
6. In JavaScript functions, use the args parameter as an array when it's relevant to your code. By defining a function with function abc(args) {}, you can utilize args as an array to handle multiple inputs effectively. [Example](https://github.com/codelinden/coding-standards/wiki/Javascritpt-Code-Standards#3-use-the-args-parameter-as-an-array)
7. Ensure variables, constants and function names are written in camelCase, and they must be both descriptive and succinct. Asking chatGPT for these names is recommended. [Example](https://github.com/codelinden/coding-standards/wiki/Javascritpt-Code-Standards#4-ensure-variables-constants-and-function-names-are-written-in-camelcase-and-they-must-be-both-descriptive-and-succinct)
8. Maintain a single empty line to separate functions for clarity. [Example](https://github.com/codelinden/coding-standards/wiki/Javascritpt-Code-Standards)
9. Ensure thorough documentation with extensive comments in the code. [Example](https://github.com/codelinden/coding-standards/wiki/Javascritpt-Code-Standards#5-maintain-a-single-empty-line-to-separate-functions-for-clarity)
10. Comment format: Utilize the // format for comments, ensuring there is a space immediately following // . Comments should be lowercase letter, except the first word, which should be capitalized, and they must conclude with a full stop.
11. Ensure comments are both succinct and adequately descriptive. [Examples](https://github.com/codelinden/coding-standards/wiki/Comment-examples)
12. Variable declarations and querying elements should be placed at the beginning of a function or script. [Examples](https://github.com/codelinden/coding-standards/wiki/Comment-examples)
13. Always omit spaces between parentheses, brackets, and braces, such as in '(', '{', and '['." [Examples](https://github.com/codelinden/coding-standards/wiki/Comment-examples)


# Javascritpt Code Standards

To ensure consistent code quality throughout our site, we must adhere to these coding standards.

## 1. Use Double Quotes
Replace each instance of '{string}' with "{string}". 

```
// Incorrect format
let text = 'This is a string example';

// Correct format
let text = "This is a string example";
```

## 2. No space between the quotes and parentheses.
Replace ( ' ' ) with (''), ensuring there is no space between the quotes and parentheses.

```
// Incorrect format
const text = alert( "Hello World" );

// Correct format
const text = alert("Hello World");
```












# Code Examples

## Always check for the existence of an element before querying it to prevent undefined errors.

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
## Minimize the occurrence of timeouts and, wherever feasible, implement or utilize event listeners.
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
## Use the args parameter as an array.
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
## Ensure variables, constants and function names are written in camelCase, and they must be both descriptive and succinct.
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
## Maintain a single empty line to separate functions for clarity.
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
## Ensure thorough documentation with extensive comments in the code
```
// Finds and returns the largest number in an array.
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
## Comment format: Utilize the // format for comments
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
## Variable declarations and querying elements should be placed at the beginning of a function or script.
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
## Always omit spaces between parentheses, brackets, and braces, such as in '(', '{', and '['."
```

// Incorrect.
if ( width > 0 && height > 0 ) {}
isAssetAlreadyAdded( url )
stripVersion( element.getAttribute( elementType === "script" ? "src" : "href" ) )

// Correct.
if (width > 0 && height > 0) {}
isAssetAlreadyAdded(url)
stripVersion(element.getAttribute(elementType === "script" ? "src" : "href"))
```
