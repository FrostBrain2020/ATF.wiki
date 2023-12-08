# Implementing Phases
## Phase 1
1. Create test users used in each test.
2. Saving created user data to CSV files for reuse in performance tests.
3. Creating environments that can be managed from a configuration file.
4. Writing unit tests for user creation methods (including running unit tests from the console).

## Phase 2
1. Running the first tests from the console
2. Adding BDD annotations to the project
3. Creating sample tests using the REST API
4. Assertion implementation
5. Implementing a way to report all tests
6. Creating a script that generates a PDF with a list of all functionalities along with a list of tests\
**input**: name of test Suite \
**output**: PDF file with list of each features with tests describing in BDD approach  

## Phase 3
1. Create the first E2E test
2. Application of the POM (Page Object Model) approach using Factor
3. Implementation of a base class to eliminate duplication of pre- and post-test phrases in each test class. Combine this requirement with the concept of writing tests using BDD
4. Appropriately implement waiting for a given website element until it loads
5. Expand the script from point 6 phase for new version of tests - E2E

## Phase 4
1. Creating a base Docker image that will allow you to run both integration and E2E tests (using browsers)
2. Creating a script that was automatically created by the release framework: \
**input**: providing the name of the new framework version \
**output**: 
   - boosting the framework version in POM and committing it to the development branch
   - Run a script to document all running tests and save it to the release folder (potentially S3 bucket)
   - creating a tag on the development branch with the new version number
   - making a merge commit to the master branch 

## Phase 5
1. Implement Selenium Grid solution for at least 2 browsers
2. Building a CI pipeline for:
   1. Building a new version of the framework:
       - Running all unit tests and checking if the build is correct on the development branch
       - Running script from point 2 phase 4
   2. 
 
