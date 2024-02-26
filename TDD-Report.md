# Test Driven Development (TDD) for “Horekkrokom” E-Commerce System

## Overview:
Test-Driven Development (TDD) is a software development approach where tests are written before the actual code. The process involves writing a failing test, then writing the minimum amount of code necessary to pass that test, and finally refactoring the code to improve its structure while ensuring all tests still pass. TDD promotes better code design, reduces bugs, and increases confidence in the codebase.
## Stages of TDD:
1.	**RED Stage:**
In the Red Stage, tests are created, initially failing as code isn't written or features aren't implemented yet. Failures here aren't considered bugs.

1.	**Green Stage:** Moving to the Green Stage, code is written to make the tests pass. Simplicity is key, even if the code quality isn't top-notch initially. This can be refined later.

1.	**Refactor Stage:** Then comes the Refactor Stage, where code quality is enhanced without altering its behavior. Duplicate code is eliminated, hardcoded data is parameterized, and bad practices are rectified. Existing tests should still pass after refactoring.
This process is known as Red/Green Refactor, reflecting the unit testing framework's red and green bars for failure and success respectively. TDD tests are swift, typically under 10 minutes.

### Prerequisites
**Tools:** Virtual Studio Code   

**Framework:** Python-Django    

**Required Installations:**
* 	For generating instances of Django models: pip install mixer
* 	For testing python core code: pip install pytest
* 	For testing Django-framework: pip install pytest-django
*	For generating test report: pip install pytest-cov




### Flow of Process (FOP)

1.	First, in base app “Horekkrokom”, we create **test_settings.py** as follows:
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/13e90e97-2633-4378-962b-6c3d96de126a) 

2.	In root project repo, create **pytest.ini**:

 
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/3667eee0-79a1-47d0-964a-be7330f6f33a)


3.	In root project repo, create **.coveragerc** file;

 
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/6c89ccfe-954b-4a31-b843-8f64f9b2b90b)


4.	Inside the project repo, create a folder tests:
In this folder, create two files: **__init__.py** and **test_views.py** :
test_views.py:
	 
 
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/075be81c-cd5c-44ae-b604-a8dcba06e960)
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/b9279546-1eda-4ccd-ad14-3294dbf28938)
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/fbb1ef58-95ca-458b-9bc3-9cdcce75f11d)

 
5.	Run the test_views.py file in terminal: **pytest**

6.	**Test Case Fail:** After running the test_views.py file for Refund, we faced three errors:
 
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/04a3f48b-cd1c-4f00-93ec-8261ba96046e)


7.	**Test Case Pass:** After resolving the errors, our test cases passed.
 
![image](https://github.com/nosiba28/SQA-Project/assets/54450304/dc006c0d-3e96-42d3-88ab-a9ce8d1c45ab)


### Test Coverage Statistics

