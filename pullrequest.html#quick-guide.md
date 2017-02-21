----

DRAFT
-----
Source: https://cpython-devguide.readthedocs.io/pullrequest.html#quick-guide

----

3.1.4. Quick Guide
-------------------

[Clear communication](https://opensource.guide/how-to-contribute/#how-to-submit-a-contribution) is key to contributing to any project, especially an [Open Source](https://opensource.guide/) project like Python. To ensure that the technical workflow runs smoothly, here is a quick overview of how to make a contribution to CPython on Github:

1. [Create an Issue](#) that describes your change, if it doesn't exist and you're explicitly working on something
1. [Get started](https://cpython-devguide.readthedocs.io/setup.html#getting-started) and set up your system
1. Fork [CPython on Github](https://github.com/python/cpython) (using the Fork button in the upper-right on Github)
1. [Compile Python](https://cpython-devguide.readthedocs.io/setup.html#compiling-for-debugging) on your system
1. [Run tests](https://cpython-devguide.readthedocs.io/runtests.html#running-writing-tests) after you have built Python
1. [Add an "upstream" Remote in Git](https://cpython-devguide.readthedocs.io/committing.html#remotes-setup) on your system 
1. [Create a Branch in Git](https://cpython-devguide.readthedocs.io/committing.html#active-branches) where you can work on changes
1. Commit changes and [resolve conflicts in Git](https://cpython-devguide.readthedocs.io/committing.html#squashing-commits)
1. [Run tests](https://cpython-devguide.readthedocs.io/runtests.html#running-writing-tests) again
1. [Push commits](https://cpython-devguide.readthedocs.io/committing.html#pushing-changes) to your Github repo
1. [Create Pull Request](#) in Github to merge a branch from your Fork
1. Celebrate! You just contributed to Python. :)

3.1.5. Quick Guide Step-by-step
-------------------------------

**Set up your system:**

`git clone git@github.com:YOUR_GITHUB_ID/cpython.git` *(replace YOUR_GITHUB_ID with your Github account name)*

`git remote add upstream git://github.com/python/cpython.git`

**Work on new features or fixes:**

`git checkout -b MY_NEW_FEATURE upstream/master`

`git commit` *(as you work, create a separate commit for each bug fix, feature change, style or copy edit please)*

`git fetch upstream`

`git rebase -i upstream/master` *(using rebase -i lets you verify what you commit and squish small commits)*

`git push origin HEAD`

When you're ready, make a Pull Request on Github and refer to your MY_NEW_FEATURE branch.

>&#8288;* Though submitting a Pull Request on Github is the preferred method of contribution, you can alternatively [Upload a Patch](#) to bugs.python.org