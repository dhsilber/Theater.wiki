Tests should be specific and concise. They should test the results of the code under test (CUT), rather than their implementation.
Ideally, they should each test a single thing. Exceptions might be if the CUT is expensive, e.g. file handling. If your eyes glaze over trying to figure out what the test is doing, it is likely trying to do too much.

I like to format each test so that the CUT stands out, with a blank lines between the setup and CUT and between the CUT and the assertions. This does not fit all circumstances - e.g. testing for exceptions.

