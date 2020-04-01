## Quick Start

[Full source code of the example](../blob/master/examples/quick-start)

Let's get a simple example. Create file quick.ot2:

```c++
#include <otest2/otest2.h>

TEST_SUITE(QuickStart) {
  TEST_CASE(TestOK) {
    TEST_SIMPLE() {
      testAssertEqual(10, 10);
    }
  }

  TEST_CASE(TestFailed) {
    TEST_SIMPLE() {
      testAssertEqual(10, 9);
    }
  }
}
```

The file describes one test suite _QuickStart_ containing two test cases: _TestOK_ and _TestFailed_. The first case should pass, the second one should fail.

The OTest2 framework offers a cmake package, so the test can be easily used in your cmake project:

```cmake
cmake_minimum_required(VERSION 3.7)

project(otest2-example-quick-start)

find_package(OTest2)

add_executable(quick-start
    main.cpp  # -- just because add_executable must have at least one source
)
target_otest2_sources(quick-start
    quick.ot2
)
target_otest2_main(quick-start)
target_link_libraries(quick-start libotest2)

add_custom_target(check ALL COMMAND quick-start DEPENDS quick-start)
```
The _target_otest2_sources_ function adds otest2 sources into specified target. For each of them the pre-processor is run and the generated C++ file is added among other sources of the target.

The function _target_otest2_main_ generates a source file _main.cpp_ containing the _main_ function. The generated main parses command line arguments and runs all registered suites. As the framework allows integration with custom main loop, user may write his very own main function suiting his needs. Then this step is skipped.

Finally, the _libotest2_ must linked. After successful compilation
```
$ mkdir build
$ cd build
$ cmake ..
$ make
```
you should see similar output (cmake messages are removed and the actual terminal output is colorized):
```
 ================================= QuickStart =================================
  TestOK                                                              [Passed]
[.../examples/quick-start/quick.ot2:31] quick-start::QuickStart::TestFailed: che
ck 'a == b' has failed
    a = 10
    b = 9
  TestFailed                                                          [Failed]
 ------------------------------------------------------------------------------
  Suite total                                                         [Failed]
 ================================ Test results ================================
                      Passed              Failed               Total
  Suites                   0                   1                   1
  Cases                    1                   1                   2
  Checks                   1                   1                   2
  Errors                                                           0
  Test total                                                          [Failed]
 ==============================================================================
```
As it's expected the first case passes and the second one fails.

## Fixtures

[Full source code of the example](../blob/master/examples/fixtures)

In the world of unit-tests the term fixture means any preparation needed for run of the test like construction of the testing environment (insertion of mock dependencies), filling data into a database, generating of files used as inputs of the tests etc. And, of course, cleaning them at the end of the test.

The OTest2 framework supports fixtures at the both levels of suites and testcases. Furthermore, the fixtures can be set up and torn down by two ways:
1. by the constructor and destructor of the test object (suite or case),
2. in the TEST_START_UP and TEST_TEAR_DOWN methods.

The first way is more natural for C++ programmers - it's just a member initializer. It's possible because the OTest2 framework keeps precise lifetime of the testing objects. Suite or testcase is created just before entering the object and it's destroyed instantly at its end.

The methods are just member functions invoked at the beginning and at the end of the testing object. The framework promises that the tear-down method is called every time even if the test object fails or ends up with an unhandled exception.

Both ways can be combined together. Generally, any suite or testcase variable is initialized in the constructor (at least by the default constructor) and can be changed in the start-up method. Similarly, any variable is destructed in the objects destructor but it can be changed in the tear-down method.

OK, let's get an example:

```c++
#include <otest2/otest2.h>

#include <iostream>
#include <memory>

#include "myfixture.h"

namespace OTest2 {

namespace Examples {

namespace Test {

TEST_SUITE(Fixtures) {
  /* -- This is a suite's fixture initialized in constructor. The round
   *    braces are mandatory - OTest2 doesn't support other syntax of
   *    initializers. */
  MyFixture fixture1("Number one");

  /* -- This is a suite's fixture initialized in the start-up method. */
  std::unique_ptr<MyFixture> fixture2;

  TEST_START_UP() {
    /* -- This method is invoked at the beginning of the suite. The second
     *    fixture is created here. */
    fixture2.reset(new MyFixture("Number two"));
  }

  TEST_TEAR_DOWN() {
    /* -- This method is invoked at the end of the suite. The second fixture
     *    is explicitly destructed here. */
    fixture2.reset(nullptr);
  }

  TEST_CASE(FirstCase) {
    /* -- Fixtures of the first case. */
    MyFixture fixture3("Number three");
    std::unique_ptr<MyFixture> fixture4;

    TEST_START_UP() {
      fixture4.reset(new MyFixture("Number four"));
    }

    TEST_TEAR_DOWN() {
      fixture4.reset(nullptr);
    }

    TEST_SIMPLE() {
      std::cout << "enter case 1" << std::endl;

      testAssert(fixture1.checkName("Number one"));
      testAssert(fixture2->checkName("Number two"));
      testAssert(fixture3.checkName("Number three"));
      testAssert(fixture4->checkName("Number four"));

      std::cout << "leave case 1" << std::endl;

      throw "An exception - the fixtures are cleaned up anyway";
    }
  }

  TEST_CASE(SecondCase) {
    /* -- This fixture shadows the suite's fixture. In the whole testcase
     *    this variable is used instead of the suite's one. */
    MyFixture fixture1("Number five");

    TEST_SIMPLE() {
      std::cout << "enter case 2" << std::endl;

      testAssert(fixture1.checkName("Number five"));
      testAssert(fixture2->checkName("Number two"));

      std::cout << "leave case 2" << std::endl;
    }
  }
}

} /* -- namespace Test */

} /* -- namespace Examples */

} /* -- namespace OTest2 */
```

If you compile and run this test you'll got similar output (without added line numbers):
```
01: started 'Number one'
02:  ================================== Fixtures ==================================
03: started 'Number two'
04: started 'Number three'
05: started 'Number four'
06: enter case 1
07: leave case 1
08: error fixtures::Fixtures::FirstCase: unexpected unknown exception
09: stopped 'Number four'
10:   FirstCase                                                           [Failed]
11: stopped 'Number three'
12: started 'Number five'
13: enter case 2
14: leave case 2
15:   SecondCase                                                          [Passed]
16: stopped 'Number five'
17: stopped 'Number two'
18:  ------------------------------------------------------------------------------
19:   Suite total                                                         [Failed]
20: stopped 'Number one'
21:  ================================ Test results ================================
22:                       Passed              Failed               Total
23:   Suites                   0                   1                   1
24:   Cases                    1                   1                   2
25:   Checks                   6                   0                   6
26:   Errors                                                           1
27:   Test total                                                          [Failed]
28:  ==============================================================================
```
* line 01: the test suite object is created and _fixture1_ is initialized in its constructor.
* line 02: the suite object is entered and it reports that fact self.
* line 03: the start-up method of the suite object is invoked and _fixture2_ is initialized in.
* line 04: the test case object is created and _fixture3_ is initialized in its constructor.
* line 05: the start-up method of the test case object is invoked and _fixture4_ is created in.
* line 06: the test case body is run.
* line 08: the test case ends up by an exception. The framework catches it and reports failure.
* line 09: the tear-down method of the test case object is invoked. _fixture4_ is destroyed in.
* line 10: the test case object reports its result.
* line 11: the test case object is destroyed. During its destruction _fixture3_ is destroyed too.
* line 12: the second test case is created and the shadowing _fixture1_ too.
* line 15: the second test case ends up successfully and it reports that fact.
* line 16: the tear-down method of the second test case is invoked and the shadowing _fixture1_ is destroyed.
* line 17: the tear-down method of the suite is invoked and the _fixture2_ is destroyed in.
* line 18: the suite object ends up without success and it reports that.
* line 20: the suite object is destroyed. During its destruction _fixture1_ is destroyed too.

## Exception Handling

[Full source code of the example](../blob/master/examples/exceptions)

The framework offers a simple way how to check an exception really happens:

```c++
#include <otest2/otest2.h>

#include <exception>

namespace OTest2 {

namespace Examples {

namespace Test {

TEST_SUITE(Exceptions) {
  TEST_CASE(TryCatchPassed) {
    TEST_SIMPLE() {
      testTry {
        throw std::bad_exception();
      }
      testCatch(std::exception&, exc_) {
        testAssertEqual(exc_.what(), "std::bad_exception");
      }
    }
  }

  TEST_CASE(TryCatchFailed) {
    TEST_SIMPLE() {
      testTry {
        /* -- no exception -> the test must fail */
      }
      testCatch(std::exception&, exc_) {
        testAssertEqual(exc_.what(), "std::bad_exception");
      }
    }
  }

  TEST_CASE(UnhandledException) {
    TEST_SIMPLE() {
      /* -- any exception thrown out of the test case is considered an error */
      throw std::bad_exception();
    }
  }
}

} /* -- namespace Test */

} /* -- namespace Examples */

} /* -- namespace OTest2 */
```
Result of the test looks like:

```
 ================================= Exceptions =================================
  TryCatchPassed                                                      [Passed]
[.../exceptions.ot2:43] exceptions::Exceptions::TryCatchFailed: an exception is expected but no one has occurred
  TryCatchFailed                                                      [Failed]
error exceptions::Exceptions::UnhandledException: unexpected exception: std::bad_exception
  UnhandledException                                                  [Failed]
 ------------------------------------------------------------------------------
  Suite total                                                         [Failed]
 ================================ Test results ================================
                      Passed              Failed               Total
  Suites                   0                   1                   1
  Cases                    1                   2                   3
  Checks                   2                   1                   3
  Errors                                                           1
  Test total                                                          [Failed]
 ==============================================================================
```

The **testTry/testCatch** block works as the same as the ordinary **try/catch** directive, including the possibility to write several catch blocks. The only difference is that the exception must happen. If not the test will fail. The first testcase in the example catches the exception correctly and passes. The second testcase fails because no exception happens although one is expected.

The third testcase shows another feature of the framework. If some exception unwinds out of a testcase, it's caught and the case is affirmed being failed. As you can see, the framework shows message provided by the _std::exception::what()_ method. The default exception catcher understands the _std::exception_ objects and shows their messages. If the thrown object is not a child of the _std::exception_, some generic message is shown. If your exceptions don't derive from the standard exception class you can implement a custom exception catcher and inject it into the framework - more info in the chapter [[Extending Framework|Extending-Framework]].