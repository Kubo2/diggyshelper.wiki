
_Táto stránka je **neúplná**. Chýbajú napríklad pravidlá pre zápis menných priestorov, tried, podmienok, cyklov a ďalšie._

This is a stylistic guide on how to write a nice **dh Forum** backend PHP code. It demonstrates some basic coding standards, to which all of the _new_ PHP code should conform.

<!-- Kubo2 -->
In long term I am kinda aiming for the [Nette Coding Standards](http://nette.org/en/coding-standard) (with some customizations), but for now we are pretty far from there.
<!-- /Kubo2 -->


# General

Some general ideas:

- tabs should be used for indentation, `\n` for newlines
- `TRUE`, `FALSE` and `NULL` always **uppercase**
- round braces `(` `)`: no preceding spaces, no inner spaces
- curly braces `{` `}`: opening always on the same line, closing on its own line; preceded by a space
- single quotes `'` preferred over double quotes `"` when not required for interpolation

<!-- to mention:
	- newline is \n, blankline is \n\n
	- everything in UTF-8?
-->

# Functions

How to write down functions? Well, let's take a look at this example:

```php
/**
 * Returns a random integer.
 *
 * @param int range 0-$n
 * @return int returns a random integer
 */
function rand($n) {
	return 4;
}


/**
 * Finishes.
 */
function finish() {
	die();
}
```

**Every** function needs a phpDoc clearly describing its signature and job in present tense. For parameters and return types, all php.net pseudo-types may be used.
However, if a function does not have a parameter or a return value, **do not** write `@param void` or `@return void`, but rather skip the line.

There should be **two blank lines** between every two function definitions, but a blank line at the end of file. In-production functions should be **properly tested.**


# Files

<!-- keep at the end -->

How to start a new PHP file? Probably not an often task in this project, but one may certainly encounter it.

New PHP files should be given an ASCII-compatible filename and the `.php` file extension, and should be saved as _UTF-8 without BOM_.  By basic content structure, they should look like this:

```php
<?php

/**
 * File description
 */


// the main contents

```
<!-- ` ?> ` -->

1. the first five characters should be the PHP starttag `<?php`, followed by a blankline,
2. `require` statements follow, followed by a blankline,
3. the `/** main comment */` with an appropriate description of the purpose of the file should follow, followed by _two_ blanklines,
4. the effective code follows (using spaghetti is allowed),
5. the file should be terminated with a final newline character.


## `include`ing/`require`ing

If there's a need to load another PHP file into the current file, `require` is preferred for this task over `include`. `include`, however, can be used for loading various semi-templates into the current template. In a standard PHP file, `require` should be placed just after the first PHP start tag in the file, between it and the main comment, separated by a blank line from both.
