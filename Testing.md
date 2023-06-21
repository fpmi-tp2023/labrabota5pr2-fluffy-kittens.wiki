## Overview

The project is supported by automated testing system "Google Test". Google Tests covers mainly work of login, password and data validators. Also tested authentication and work of hash function 

## Usage

All tests with their entry point are located in separated test folder. The entry point - test_driver.cc. Each file contains google tests corresponding to the file name. 

To run tests, use "make test" command in main project folder. The result will be shown in Terminal. 

You can also find information about completed tests in GitHubActions. Tests are run after pushing files with extensions ".cc" and ".h".


