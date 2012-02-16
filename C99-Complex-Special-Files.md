This page is intended as a nexus for the checking of the C99 complex number transition. 

Since we're talking about a large number of changes, we want to minimize the amount of redundancy in the process. While it is possible to suggest corrections through comments, this is a slow process that requires thinking, writing and reading by both the spotter of a problem and the person to correct it. This is not only extra tedious, it also introduces a serious risk of suggestions getting lost.

Instead, we can leverage git for this, through the following work flow. To start, check out the `c99_complex` branch from `deuzeman/tmLQCD`. Pick one ore more files you want to audit and tag them on this page. Now make any corrections that you believe are needed or just aesthetically pleasing and commit them to your fork. Then send a pull request to the `deuzeman/tmLQCD/c99_complex` branch, where they'll be picked up. Don't worry about sending pull requests for small numbers of files, or even single ones. Small requests are easier to manage and we're not going to round out of integers to number them any time soon.

As those of you who have been looking at the branch will have noticed, there are a number of not-so-serious issues that one may encounter. These are usually related to the fact that a sed script was used to do many of the replacements. Common 'problems' are the replacing of `complex` by `_Complex double` in comments, or the removal of parentheses around assignment operations that reduce readability even if things remain syntactically correct. 

Tangentially related are missing (or weird) replacements of `(*x).` by `x->`. This is a change that was included in the script because many of the macros for SU(3) algebra, for example, contained loads of these. Note that this shouldn't cause problems with parentheses missing in macros, because the dereference was already inside the parentheses and the potential `(*(x)).` is still replaced correctly by `(x)->`. Otherwise, there are points where code starts to look ugly when macros are removed. Feel free to rewrite such sections, of course.

Within the branch `deuzeman/tmLQCD/c99_complex`, the code compiles for a subset of possible configurations. That suggests that you shouldn't find many syntactically invalid statements anymore, but the worry is about changes in meaning. Files that are particularly likely to have this type of problem are marked specially below and should be gone over carefully. The other straightforward test is running the compiled code and checking the results versus `etmc/tmLQCD/master`. That test, ideally, also includes some performance comparison. If you feel like running such a test, please indicate below -- just to minimize duplication of effort.



