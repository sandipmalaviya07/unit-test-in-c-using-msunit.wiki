Unit testing is a type of software testing that examines individual units (components) of software. The goal of unit testing is to ensure that each component of the software works as intended. A unit is the smallest testable component of any piece of software.
 
The unit tests with asp.net core support three different test frameworks: MSTest, xUnit, and NUnit, which enable us to test our code consistently. Microsoft's MSTest is a unit-testing library. It supports all.NET programming languages.

We can put tests in the same project directory or in a separate directory.

Code Like below we can use in TestMethod:
 [TestClass]  
 public class UnitTest1 {  
        [TestMethod]  
        public void Test_Method1() {  
            // TODO : Add test logic here  
            Assert.AreEqual(result, expected);
        }  
 }  

The class is annotated with the [TestClass] attribute, the test methods are annotated with the [TestMethod] attribute. We use assertions to ensure the correct output.
Here, The assert method is one of the most effective methods to detect logic errors at runtime and making it easy to correct the error at the production level.
Assert.AreEqual(arg1, arg2), method check applied both are same, if same then it will be fine, and throws an exception if the two objects are not equal.

Therefore, a unit test is a piece of code that enables us to independently check the other code's intended behaviour. "In isolation" here denotes the absence of any dependencies between the tests. Testing the application code before it is submitted for quality control is a better approach (QA).