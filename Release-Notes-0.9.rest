:orphan:

===========
0.9 Release
===========

Release 0.9.0
=============

Release summary
---------------

Statsmodels is using now github to store the updated documentation which
is available under
http://www.statsmodels.org/stable for the last release, and
http://www.statsmodels.org/devel/ for the development version.


**Warning**

API stability is not guaranteed for new features, although even in
this case changes will be made in a backwards compatible way if
possible. The stability of a new feature depends on how much time it
was already in statsmodels master and how much usage it has already
seen.  If there are specific known problems or limitations, then they
are mentioned in the docstrings.


The following major new features appear in this version.

Statespace Models
-----------------

Major refactoring of the underlying code. This has been in master for more than a year and is considered stable.


Multivariate Methods
--------------------

statsmodels.multivariate has gained several new statistical methods

MANOVA
^^^^^^

Basic multivariate tests.
...

The implementation of MANOVA is based on a new _MultivariateOLS model which is currently an incomplete model class but contains the methods for multivariate hypothesis testing.

Factor Analysis
^^^^^^^^^^^^^^^

A new Factor class is available for 

Canonical Correlation
^^^^^^^^^^^^^^^^^^^^^

that's also new, ....

Within ANOVA
^^^^^^^^^^^^
A new class for within, repeated measures ANOVA for balanced data `AnovaRM` is available in `stats.anova`. 


discrete: new Count Models
--------------------------

New count models have been added as part of GSOC 2017. One additional set of models will be added for the next release.

The new models are:

* NegativeBinomialP (NBP): This is a generalization of NegativeBinomial that allows the variance power parameter to be specified in the range between 1 and 2. The current NegativeBinomial support NB1 and NB2 which are two special cases of NBP.
* GeneralizedPoisson (GPP): Similar to NBP this allows a large range of dispersion specification. GPP also allow some amount of under dispersion

* ZeroInflated ...






Other important improvements
----------------------------

Time Series
^^^^^^^^^^^

* seasonal_decompose: works now vectorized for multiple time series and extrapolates trend to the beginning and end of the sample
* 


Major Bugs fixed
----------------

* see github issues

While most bugs are usability problems, there is now a new label `type-bug-wrong`
for bugs that cause that silently incorrect numbers are returned.
https://github.com/statsmodels/statsmodels/issues?q=label%3Atype-bug-wrong+is%3Aclosed



Backwards incompatible changes and deprecations
-----------------------------------------------

* In MixedLM, names for the random effects variance and covariance
  parameters have changed from, e.g. G RE to G Var or G x F Cov.  This
  impacts summary output, and also may require modifications to user
  code that extracted these parameters from the fitted results object
  by name.

Development summary and credits
-------------------------------

Besides receiving contributions for new and improved features and for bugfixes,
important contributions to general maintenance came from

* Kevin Sheppard
* 
* Tom Augsburger

and the general maintainer and code reviewer

* Josef Perktold

Additionally, many users contributed by participation in github issues and
providing feedback.

Thanks to all of the contributors for the 0.8 release (based on git log):

.. note::

   * 
   * 
   * 

These lists of names are automatically generated based on git log, and may not be
complete.
