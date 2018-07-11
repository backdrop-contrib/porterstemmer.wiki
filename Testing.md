The Porter Stemmer module includes tests for the stemming algorithm and functionality. If you would like to run the tests, enable the core Testing module, and then navigate to Administer > Configuration / Development / Testing.

Each "Stemming output" test for the Porter Stemmer module includes approximately 2000 individual word stemming tests (which test the module against a standard word list downloaded from the site above). Due to the way output is displayed in SimpleTest, you may run into browser timeout or memory issues if you try to run all 16 of the "Stemming output" tests during the same test run.

Tests are provided both for the internal algorithm and the PECL library.

There are also functional tests and tests for some of the internal steps of the stemming algorithm.