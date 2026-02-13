Welcome to the tech-matching wiki!

Ons doel voor dit vak is om een matching website te maken.

## HTML Style Guide

Naming
1. Camelcase gebruiken.

### Format
1. Comments toevoegen om html tags uit te leggen.

## CSS Style Guide
### Naming
1. Camelcase gebruiken.
2. Logische en duidelijke namen voor classes gebruiken.

### Format
1. Size zoveel mogelijk in em gebruiken.
2. Logisch formaat gebruiken, afhankelijk van het onderwerp wat we kiezen.
3. 

15. @media screen and (min-width: 768px) {
16. .my-class {
17. /* This will override the opacity: 0.7 */
18. opacity: 1;
19. }
}
20. Set correct breakpoints:
From Up to Corresponding name
0 575px XS
576px 767px SM
768px 991px MD
992px 1199px LG
1200px 1599px XL
1600px 2559px XXL
2600PX above TV
Only add custom media queries if necessary.
Structure
1. Write general styles for basic elements into a shared file, these styles are shared
by all components, e.g. button-main.
2. Write layout specific styles within each layout component. These styles are only
shared with components within that layout, e.g. auth-layout.
3. Overwrite the styles of an element in its own component if necessary by adding
a new class.
4. Write component specific styles into style tag, only import shared styles and
SCSS base files.
## JavaScript Style Guide
Naming
1. Write words in camel case.
2. Write meaningful and descriptive names, e.g. toggleInfoPanel,
displayTableData, etc.
3. Write no more than 4 words for each variable name unless it’s really necessary.
4. Write question sentence as function name for checking functions, e.g.
isPageLoaded, isPanelShown, etc.
Format
1. In methods, write function syntax like
2. <myFunctionName>: function () {
3. …
}
4. Add semi-colon (;) at the end of each line.
5. Always use curly braces ({}) even if there is just one line.
6. if (<condition>) {
7. … (even just one line)
}
8. Always use uppercase and snake_case for exported constants, especially in
router and store, e.g. export const AUTH_LOGIN. For local constants, define
them in camel case.
9. Add sufficient and descriptive comments to explain important lines of code or
complex logic to help other developers understand.
10. Set the indentation to 2 spaces.
Structure
1. Try to avoid a function with too many lines (maximum around 50 lines).
Refactor relevant lines of code into separate functions. Do not exceed the limit
unless it is really necessary.
2. // Possible grouping of relevant lines of code.
3. login () {
4. this.checksBeforeLogin();
5. this.sendLoginRequest();
6. this.afterLoginRequest();
}
Vuex Store Style Guide
Naming Convention
1. Write words in camel case, e.g. myVariable, myFunction.
2. Write meaningful and descriptive names, e.g. getProductList,
displayLoadingIcon, etc.
3. Write no more than 4 words for each variable name unless it is really necessary.
4. Write question sentence as function name for checking functions, e.g.
isLoadingSet, isModalShown, etc.
Format
1. In methods, write function syntax like <my-function-name> () {...}.
2. my-function-name () {
3. ...
}
4. Add semi-colon (;) at the end of each line.
5. Always use curly braces ({}) even if there is just one line.
6. if(<condition>) {
7. ... (even just one line)
}
8. Always use uppercase + snake_case for exported constants, e.g. SET_LOADING.
9. Add sufficient and descriptive comments to explain important lines of code or
complex logic to help other developers understand.
10. Set the indentation to 2 spaces.
Structure
1. Export each function as a constant and import in components.
2. All exported constants go to the top of the page below imports.
3. Try to avoid a function with too many lines (around 50 lines), refactor relevant
lines of code into separate
functions. Do not exceed the limit unless it is really necessary.