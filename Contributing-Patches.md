> :bouquet: _New to github and pull requests?_ We're happy to walk you through the steps.  
> :star: These are the conventions we use for MyPaint [[contributions|Contributing]].

### Coding style

In general, please follow the coding conventions of the files you are editing. New Python code should follow the [[Python Style Guide for MyPaint]].

All contributed program code should be wrapped at 78 columns regardless of language. Python docstrings and commit messages should be wrapped at 72 columns.

We use four spaces per indent level for Python, C, C++, and shell, and two spaces per level for XML code.

### Documenting code

Python code should always have docstrings describing _what_ a public function or class does. We would like to use Sphinx's `autodoc` to generate API documentation one day, but conventions have not yet been settled for it. For now, please document parameters using Sphinx-style [info field lists](http://www.sphinx-doc.org/en/stable/domains.html#info-field-lists), and try not to use too much additional ReStructuredText markup.

```python
class Example (_ExampleBase):
    """Demonstrative example class."""

    def add_two(self, n1, n2):
        """Adds two numbers, or other objects.

        :param object n1: The first object to addify.
        :param object n2: The second object to addulate.
        :returns: The summified results of the two arguments.

        Any kind of object can be added provided it's supported
        by the builtin "+" operator. You might as well use that.

        """
        return n1 + n2
```

When it's not obvious what a bit of code is doing, add comments to explain _why_ you are doing something.

### Automated tests

We like to use `doctest` in Python code. There are a number of standalone test scripts too.

```python
def tested_func(a, b):
    """Multiplies two things.

    >>> tested_func(42, 3)
    126
    >>> tested_func("A", 4)
    'AAAA'
    """
    # Feel free to write tests before you write any code.
```

The doctests in `lib/` and `brushlib/` are run by [Travis-CI](https://travis-ci.org/mypaint/mypaint) whenever a new commit is made, because these are the tests which can run ‘headless’ (without a graphical user interface).

You can run the tests from the command line using the third-party `nose` tools.

```sh
$ sudo apt-get install python-nose
$ nosetests --with-doctest gui lib brushlib
```

Modules in `gui/` are difficult to write automated tests for, due to their GTK dependency. Tests which rely on GTK objects may not run on a headless system, so they're omitted from our Travis CI configuration. However, don't let that stop you from writing tests for your GUI code. You can use doctest as above, or write your own test driver for a module's widgets.

### Making pull requests

:bookmark: _See also:_ <https://help.github.com/articles/fork-a-repo/>.  
:seedling: _TODO:_ this section could use some video instructions or screengrabs.

We prefer changes to be sent as Github “pull requests”. That way they won't get forgotten, and it's easy for us to review them.

The best way of doing this is to “fork” the mypaint or libmypaint repository within Github, then clone it locally so you can fiddle with the code and test it. When you're ready, commit your changes onto a new working branch in your local clone, and push the committed branch back into your forked repository on Github. When your branch is ready, you can send a request to us asking us to pull it onto the master branch.

Please keep your branch's commit history clean. For each change you want to propose, use a separate branch which contains only the relevant commits

Make sure your commits apply cleanly to the latest master branch version. If master has moved on since you started work on your branch, we may ask you to “rebase” and do a “forced push” to catch up. If we do, we'll walk you through the process because it's quite involved.

Please split your commits into logical changes, one per commit.

### Commit messages

> :bookmark: _See also:_ <http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html>  

Each commit you contribute should have a good commit message. Please format it so that each line is less than 72 characters long, and make sure that the summary line is 50 characters or less. The summary line must always be separated from the body by a blank line.

```
Splarp view: fix rotation direction.

The direction of rotation for the splarp was incorrect.
When the user turned it clockwise, it went anticlockwise
and vice versa. This commit swaps the two directions.

Closes mypaint/mypaint#666.
Makes mypaint/libmypaint#999 a little better.
```

The summary line normally has a particular format: “\<thing-you-changed\>: \<what-you-did-to-it\>”. Not every commit summary follows the convention, but many do.

If a commit fixes or refers to an issue, please refer to the issue by number, either as `mypaint/mypaint#nnn` or as `mypaint/libmypaint#nnn`. Using the full issue reference notation means that when you commit to a branch in a forked repository you own, a note about it will appear in the main repository's bug.

Write your commit messages so they automatically close any related issues when we merge your pull request. See Github's own docs about [closing issues via commit messages](https://help.github.com/articles/closing-issues-via-commit-messages/).

### Licensing

We don't (yet) have a Contributor License Agreement, but we probably should. For now, you must make sure that your code or artwork is licensed so that we, and others, can redistribute it. See the [[Licensing Policy]] for more.