Unittests provide a way to check the code one has written, making sure that it satisfies a comparison to a known result. Tests let us write more code, building on old, and let us know if we accidentally break expected behaviour.
Tests are often written first, _before_ the code, and then the code is written attempting to pass all tests.

When you submit a PR to the hyperspy repo, all tests are automatically run, and after a short while the results of the tests are available. It is better to test code oneself - running the tests can be quite quick. Here follows the installation procedure for the testing package, as well as a few examples of how to use it:
# Installation
`pip install pytest # The testing package`
`pip install pytest-html # This allows the creation of a html page, more elegantly showing the result of the tests`
# Running tests
pytest can be called by simply calling pytest in the terminal. pytest will run all files in the current directory and its subdirectories of the form test_*.py or *_test.py.

You can also specify a particular test file by `pytest path_to_file.py`

The result of running many tests can be difficult to read in the terminal. Installing pytest-html makes the process easier by outputting an interactive html webpage. Calling `pytest --html=report.html --self-contained-html` will do this.