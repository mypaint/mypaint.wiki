Please follow these best practices when writing code. It will make it easier for maintainers to review your code, increasing the chance that it will be included into mainline MyPaint significantly.

* Follow the code conventions of the files you are editing.
  * [[Python Style Guide for MyPaint]]
* Document your code
  - Write docstrings describing _what_ a function or class does
  - When it is not obvious, add comments to explain _why_ you are doing something
* Write tests! We like to use `doctest`, the the ones in lib/ are hooked in to [Travis-CI](https://travis-ci.org/mypaint/mypaint).
* Keep commits/patches atomic, containing only one logical change
* Keep commit history clean, use a separate branch which contains only the relevant commits
* Let your commits or patches apply cleanly to the latest git version 
* Tell us about your work and bug us to look at it. Please make Pull Requests on Github for that.
* Make sure your code or artwork is licensed so that we, and others, can redistribute it. See the [[Licensing Policy]] for more.