# How To Create Tests

### Background:
So we had issues with using rostest to initiate a new stage on each function call, but there doesn't seem to be any support for it. Instead we're using regular python testing, and Ofek should have a build script up and running soon to first, run roscore, then for each test file... run stage, then when the test is finished close it and continue to the next test.

### Test Writing Conventions

* Place all tests within SoftEng-306-Project1/se306Project1/test/
* Tests will have a file name of "Test_[EntityName]_[FunctionName].py" e.g. Test_Robot_goto
* Class name within Test File will have the same name as the file
* Class will inherit from unittest.TestCase and TestModule
* Each test function within the class will have the format of "test_[Description]"
* Each test function will have "self.print_function_name(inspect.stack()[0][3])" as the first line. This is for debugging purposes and logging. The contents of the test will be sent to an output file soon, so it will be good in that aspect.

### Important Notes

* Each test file runs on a single stage, so be aware that within a file... each function will build off it's predecessor. Don't have things that will assume you're on a clean slate every function all, because you're not. A good example of what I mean is Test_Robot_face_direction.py I've used 4 tests within that file, but they are all independent. For example, if you use a move forward and assume it's always from the start position, that might be a mistake because you may have run another test within the same file that changes it's current location. 

### How To Run A Test

Initial Setup : 

* add "export PYTHONPATH=$PYTHONPATH:~/SoftEng-306-Project-1" to your .bashrc file
* rosmake your s306Project1 folder

Individual Tests:

* run roscore
* run stage
* run the test how you'd run any other python file e.g. rosrun se306Project1 Test_Robot_goto.py (make sure they're executable)
* restart stage before running the test again, or any other test. 

### Template For Code

* The best template for code I've written so far is the Test_Robot_face_direction.py file. Make sure to check it out.

### Final Notes

This is something we're using for now, If I do come across a way to integrate stage resetting then I'll make sure to let you guys know. This testing style should be pretty straight forward, if you need any help don't hesitate to contact me (Haseeb)
