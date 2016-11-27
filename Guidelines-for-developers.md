# Github

~~Follow this [Github tutorial](https://github.com/hyperspy/hyperspy-demos/blob/master/Github_tutorial_IMC_2014.pdf) on how to use github to contribute to hyperspy.~~

There are three main branches for developing Hyperspy on Github:
* `RELEASE_next_patch`
* `RELEASE_next_minor`
* `RELEASE_next_major`

When planning a change, you should fork of Hyperspy to your local repository, and create a new branch from one of the three above based on what your change is. Use:
* `RELEASE_next_patch` if you are fixing a bug in the code or improving the docs.
* `RELEASE_next_minor` if you're planning to add a new feature or enhance an existing one.
* `RELEASE_next_major` only if what you're working on requires changing the API

The default branch is `RELEASE_next_minor`.

Normally, changes merged into `RELEASE_next_patch` must also be merged into `RELEASE_next_minor` and `RELEASE_next_major`.
Likewise, changes merged into `RELEASE_next_minor` must also be merged `RELEASE_next_major`.
This must be done manually.

# General style rules

The Style Guide for Python Code ([PEP 8](http://www.python.org/dev/peps/pep-0008/)) should always apply.

You can check your code with the [Python style guide checker](http://pypi.python.org/pypi/pep8).

# Docstrings

Python Docstring Conventions ([PEP 257](http://www.python.org/dev/peps/pep-0257/)) should always apply.

Example:

    def myfunction():
        """This is the first line of the docstring.
        This is the second line of the docstring.
        This is the last line of the docstring.

        """


The docstring is a phrase ending in a period. It prescribes the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...".

It is recommended to insert a blank line between the last paragraph in a multi-line docstring and its closing quotes, placing the closing quotes on a line by themselves.
This way, Emacs' fill-paragraph command can be used on it.

# Commit conventions

brief summary (max 80 chars)

KEYWORD_ONE: long description that specifies what has been done
(functions, methods, imports, renaming, moving etc.)

KEYWORD_TWO: same as before

KEYWORDS are:
* BUG-FIX: when fixing a bug
* ENHANCE: when improving existing code
* NEW: when adding new code or modules
* DELETE: when deleting modules
* MOVE: when modifying code or modules without changing what they to
* MERGE: when merging branches
* RELEASE: when releasing code