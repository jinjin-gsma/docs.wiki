## CODING STANDARDS

Our team is working to gradually improve our code by maintaining a consistent style so the code can become clean and easy to read. 

We follow best practices set by Wordpress and please find below language-specific standards:

* [CSS Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/css/)
* [HTML Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/html/)
* [Javascript Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/)
* [PHP Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/)

We have linter tools for fixing our PHP and Javascript code to follow those standards above, please find below how the tools work.

### Javascript coding standards fixer

We are using [ESLint](https://eslint.org/) to identify coding standards problems and fix them automatically.

#### Installation
```
npm install eslint --save-dev

# or

yarn add eslint --dev
```

#### Configuration
Create a file with name `.eslintrc.json` and copy below content in the file
```
{
    "env": {
        "browser": true,
        "es6": true
    },
    "extends": "eslint:recommended",
    "globals": {
        "Atomics": "readonly",
        "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
        "ecmaVersion": 2018,
        "sourceType": "module"
    },
    "rules": {
        "quotes": ["error", "single"], // Use single-quotes for string literals.
        "indent": ["error", "tab"], // Indentation with tabs.
        "no-trailing-spaces": "error", // No whitespace at the end of line or on blank lines.
        "max-len": [
            "warn", {
                "code": 100,
                "ignoreComments": true,
                "ignoreTrailingComments": true,
                "ignoreUrls": true,
                "ignoreTemplateLiterals": true,
                "ignoreRegExpLiterals": true
            }
        ],
        "curly": "error", // if/else/for/while/try blocks should always use braces.
        "space-unary-ops": [
            "error", {
                "words": true,
                // Unary special-character operators (e.g., ++, --) must not have space next to their operand.
                "nonwords": false,
                "overrides": {
                    "!": true
                }
            }
        ], // Any ! negation operator should have a following space.
        "semi-spacing": ["error", {"before": false, "after": true}], // Any ; must not have preceding space.
        "comma-spacing": ["error", { "before": false, "after": true }], // Any , must not have preceding space.
        "space-infix-ops": "error", // The ? and : in a ternary conditional must have space on both sides.
        "key-spacing": ["error", { "beforeColon": false }], // Any : after a property name in an object definition must not have preceding space.
        "eol-last": ["error", "always"], // There should be a new line at the end of each file.
        "array-bracket-spacing": ["error", "always"], // Always include extra spaces around elements and arguments.
        "space-in-parens": ["error", "always", { "exceptions": ["empty"] }], // Always include extra spaces around elements and arguments.
        "no-empty": "off",
        "new-cap": "error", // Constructors intended for use with new should have a capital first letter (UpperCamelCase).
        "capitalized-comments": "error", // Capitalize the first letter of the comment.
        "spaced-comment": ["error", "always"], // There must be a single space between the comment token (//) and the comment text.
        "eqeqeq": "error", // Strict equality checks (===) must be used in favor of abstract equality checks (==).
        "no-array-constructor": "error" // Creating arrays in JavaScript should be done using the shorthand [] constructor rather than the new Array() notation.
    }
}
```

#### Usage
You can run ESLint on any file or directory like this
```
npx eslint yourfile.js
```
An example of output after running ESLint

```
npx eslint membership/wp-content/plugins/plugin_membership_templates/main.js

/Users/jinjin/Desktop/GSMA_dev/membership/wp-content/plugins/plugin_membership_templates/main.js
   4:10  error  'filterTestimonials' is defined but never used        no-unused-vars
   4:28  error  There must be a space after this paren                space-in-parens
   4:30  error  There must be a space before this paren               space-in-parens
   5:1   error  Expected indentation of 1 tab but found 2 spaces      indent

```
Auto fix problems:
```
npx eslint --fix yourfile.js
```

Unfortunately, some errors can't be auto fixed, then you need to fix them by hand.

#### Coding standards not covered by ESLint rules
* [Multi-line Statements](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/#multi-line-statements)
* [Chained Method Calls](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/#chained-method-calls)
* [Naming Conventions](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/#naming-conventions)
* [Abbreviations and Acronyms](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/#abbreviations-and-acronyms)
* [Iteration](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/#iteration)
