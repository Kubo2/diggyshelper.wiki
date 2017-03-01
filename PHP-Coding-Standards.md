This is a stylistic guide on how to write a nice **dh Forum** backend PHP code. It demonstrates some basic coding standards, to which all of the _new_ PHP code should conform.

<!-- Kubo2 -->
In long term I am kinda aiming for the [Nette Coding Standards](http://nette.org/en/coding-standard) (with some customizations), but for now we are pretty far from there.
<!-- /Kubo2 -->


# General

Some general ideas:

- tabs should be used for indentation
- `TRUE`, `FALSE` and `NULL` always **uppercase**
- round braces `(` `)`: no preceding spaces, no inner spaces
- curly braces `{` `}`: opening always on the same line, closing on its own line; preceded by a space
- single quotes `'` preferred over double quotes `"` when not required for interpolation


# Functions

How to write down functions? Well, let's look at this example:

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

How to start a new PHP file? Probably not an often task in this project, but one certainly may encounter it.

New PHP files should be given any ASCII-valid name and the file extension `.php`. They should also be saved in _UTF-8_ (without BOM)
and use **UNIX-like line endings**. By basic content structure, they should look like this:

```php
<?php

/**
 * File description
 */


// the main contents

```

The first five characters of the file should be the PHP start tag `<?php`, always followed by a newline. Then `require` lines can be placed preceded and followed by a blank line, and the main comment of the file should follow, if no preceding `require` lines preceded by a blank line, describing the purpose of the file. Then, two blank lines should follow leading to the main contents of the file. There can be any mixture of PHP and other code in the file, using start, end and quick ouput PHP tags.

Always, a PHP file must end with a trailing blank line.

## `include`ing/`require`ing

If there's a need to load another PHP file into the current file, `require` is preferred for this task over `include`. `include`, however, can be used for loading various semi-templates into the current template. In a standard PHP file, `require` should be placed just after the first PHP start tag in the file, between it and the main comment, separated by a blank line from both.
