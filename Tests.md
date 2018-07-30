_Last Update: 21/12/2017_

![Test Example code Screenshot](https://cdn.pbrd.co/images/GZen0v7.png)

# Tests
Tests are found in the `Assembly-CSharp-Editor` project and are not included with the game build. The path is `Editor/Tests`. 

We tend to split tests by file, not by category. Our main testing framework is **_Nunit_**. Our general idea is that we want to only test the public API and only worry about the correct results returned from inner logic.

[Nunit documentation can be found here.](https://github.com/nunit/docs/wiki/NUnit-Documentation)

We place our tests in a namespace `AIMMOUnityTest`. We have a internal `[TestFixture]` class and each method are individual tests decorated by `[Test]`. 

## Running tests

* `Window` -> `Test Runner` 
* A window/tab opens with Playmode and Editmode tests, you can run all of them from here

