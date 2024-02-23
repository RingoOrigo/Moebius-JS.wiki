# Moebius Contribution Guidelines
Moebius-JS is an open-source project, which means that anyone can contribute code to it. This is a fantastic thing, but can easily become a burden as time goes on. In order to prevent that from happening, here are some guidelines for contributing code to this project.<br>

*If you do not follow these guidelines, your pull requests and attempted contributions will be ignored*

# Contribute Without Programming
You can contribute without programming by [making an issue](https://github.com/RingoOrigo/Moebius-JS/issues/new)!<br>

Here are a few tips for making a good issue:
- Make a simple, but descriptive title
   - Your title should briefly explain your issue or suggestion
- Have a thorough description 
   - If you are reporting a bug, have a thorough description regarding how to reproduce the error, what the expected behaviour is, and how the actual behaviour differs from that.
   - If you are submitting a suggestion, have a thorough description regarding how you would like the feature to work, expected behaviour, and examples.
- Label your issue appropriately
   - Bugs should be labelled as `bug`, while suggestions should be labelled as `enhancement`, general questions as `help wanted`, etc.

*The rest of this page is dedicated to those who wish to contribute code*

# Code-Style (ESLint)
While ESLint was stated to be optional in the [repository's readme](https://github.com/RingoOrigo/Moebius-JS/blob/main/README.md#optional-install-eslint), it is mandatory for contributors.

### Why is ESLint Mandatory for Contributors?
ESLint forces a specific style of code onto the programmer, and will cause errors and warnings if that style is inconsistent anywhere in any file unless it is overwritten with a comment. If you create a pull request without using ESLint, or using ESLint with a different configuration, then any other contributor with a different ESLint configuration will need to reformat your code in order to build and run this project.

### How to Install ESLint
Installing ESLint is simple, thanks to `npm`! Just run the following command via your terminal in the project's directory.
```bash
npm instal --save-dev eslint
```
### How to configure ESLint
In order for ESLint to mean anything, you need to use an identical configuration to every other contributor. This can be done in a few easy steps!
1. Create a new file (eslintrc.json) in your project's directory
2. Paste the following contents into the file:
```JSON
{
	"extends": "eslint:recommended",
	"env": {
		"node": true,
		"es6": true
	},
	"parserOptions": {
		"ecmaVersion": 2021
	},
	"rules": {
		"arrow-spacing": ["warn", { "before": true, "after": true }],
		"brace-style": ["error", "stroustrup", { "allowSingleLine": true }],
		"comma-dangle": ["error", "always-multiline"],
		"comma-spacing": "error",
		"comma-style": "error",
		"curly": ["error", "multi-line", "consistent"],
		"dot-location": ["error", "property"],
		"handle-callback-err": "off",
		"keyword-spacing": "error",
		"max-nested-callbacks": ["error", { "max": 4 }],
		"max-statements-per-line": ["error", { "max": 2 }],
		"no-console": "off",
		"no-empty-function": "error",
		"no-floating-decimal": "error",
		"no-inline-comments": "error",
		"no-lonely-if": "error",
		"no-multi-spaces": "error",
		"no-multiple-empty-lines": ["error", { "max": 2, "maxEOF": 1, "maxBOF": 0 }],
		"no-shadow": ["error", { "allow": ["err", "resolve", "reject"] }],
		"no-trailing-spaces": ["error"],
		"no-var": "error",
		"object-curly-spacing": ["error", "always"],
		"prefer-const": "error",
		"quotes": ["error", "single"],
		"semi": ["error", "always"],
		"space-before-blocks": "error",
		"space-before-function-paren": ["error", {
			"anonymous": "never",
			"named": "never",
			"asyncArrow": "always"
		}],
		"space-in-parens": "error",
		"space-infix-ops": "error",
		"space-unary-ops": "error",
		"spaced-comment": "error",
		"yoda": "error"
	}
}
```
3. Install your IDE's ESLint plugin.
     - This varies by IDE. We recommend Visual Studio Code, where you can simply search "ESLint" in the extensions menu.

# Forking the Project
In order to make proper changes to the project, you must first [fork the project](github.com/RingoOrigo/Moebius-JS/fork).

After you've forked the project, you can then play with the source code in any way you would like. 

# Submitting a Pull Request
After you've forked the project and fixed your desired bugs or added your desired features, [create a pull request](https://github.com/RingoOrigo/Moebius-JS/compare)!<br>
Here are some guidelines to make good pull requests:
- Make a clear and descriptive title
   - Like an issue, make your title a brief, but clear, description of what your pull request is made to do.
- Have a thorough description
   - Once again, much like an issue, your description should detail exactly what issues your pull request would fix and/or exactly what features your pull request adds.
- If your pull request fixes a specific issue, link the two together
   - If your pull request exists to resolve a specific issue, link the pull request to that issue. More information can be found [in GitHub's docs](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue).