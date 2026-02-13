Welcome to the tech-matching wiki!

Ons doel voor dit vak is om een matching website te maken.

## HTML Style Guide

Naming
1. Camelcase gebruiken.
2. Gebruik maken van ; na elke regel.

### Format
1. Comments toevoegen om html tags uit te leggen.

## CSS Style Guide
### Naming
1. Camelcase gebruiken.
2. Logische en duidelijke namen voor classes gebruiken.

### Format
1. Zoveel mogelijk em gebruiken.
2. Logisch formaat gebruiken, afhankelijk van het onderwerp wat we kiezen.

### Structure
1. Algemene stijl gebruiken, en aanpassen per element als dat nodig is.

## JavaScript Style Guide
### Naming
1. Camelcase gebruiken.
2. Logische en duidelijke namen gebruiken.
3. Gebruik maken van ; na elke regel.
4. Comments gebruiken om de code uit te leggen.

### Structure
1. 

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