Welcome to the macc wiki for Automated Unit testing!!

As of now, all the tests are housed [here](https://github.com/mish24/automated-testing/tree/develop/MACCTests2017)!

This page is for the automated and unit testing of the project - Mobile App Control Center.

## Why testing ?
In every project, we need to know what we are doing before pushing the new developments to the production site. That’s why we need to have a quite wide spectrum of tests and barriers to prevent pushing unwanted code or security issues, or broken features in front of the users.For any system, there can be many kinds of tests possible which depend upon what we require from our site. We need to test from the developer’s point of view, from the user’s point of view, testing whether the data is saved in the database correctly, under any kind of network conditions, interactions with the hardware, other applications, or systems.

## Types of tests - 
1. Functional tests
2. Redirection tests
3. Unit tests
4. Database tests
5. Security and Cross browser testing

## Main libraries used - 
1. Pytest
2. Pytest-django
3. Selenium
4. Unittest
5. Mock

All these libraries are included in the [Requirements](https://github.com/mish24/automated-testing/blob/develop/MACCTests2017/requirements.txt) part of the automated testing repository. These can be installed individually or all together just by typing `pip install library_name`

## Details of the work done for Phase 1 of GSoC 2017
The main work done here is to make `pytest` the default library for testing the properties from users' and the developers' point of view. From the eyes of the developer, it has to be ensured that all the redirections are done properly, only registered users or Pcusers have access to the required information, there is security maintainance etc. Along with that we need to test the proejct from the user's perpective, whether all information is displayed correctly, the alignment of the pages is done or not, and whether the page is responsive or not.

## How to run these tests ?
Just place them in the same folder where we have the `manage.py` file and run `pytest -v tests`.
This will run all the tests. If someone wants to run any test individually that can be referred directly via `python -v test_name`.
