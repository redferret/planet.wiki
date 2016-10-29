# NUnit Framework

The NUnit framework is used for testing all .NET languages. You can visit [NUnit](https://github.com/nunit) on git and for more reference when using NUnit visit there documentation page [here]()

## NUnit Test Adapter

To run NUnit tests on the fly you can install the NUnit3 Test Adapter. Search and install for the Solution within the NuGet package manager in the Tools window and clicking **Manage NuGet Packages for Soultion...** 

Open the Test Adapter by going to the Test menu at the top, select Window, then Test Window. You can anchor the window alongside the Solution Explorer.

## NUnit

NUnit offers many different kinds of attributes for marking test methods and classes. The ones that we'll most likely be focusing on are the `[TestFixture]`, `[Test]`, and `[TestCase(...)]`

`[TestFixture]` declares a class as a test fixture. All the methods in this class will be invoked if they have the `[Test]` or `[TestCase(...)]` attributes.


### Best Practices
1. Code groupings - According to Microsoft, a unit test should be split up in to three main categories. These are arrange, act, and assert.

1. Arrange – This is where you declare any of the variables that will be needed throughout the testing of each method. Everything but the method we’re testing should be set in this category.

2. Act – This is where the logic happens. All of the pieces that are required to run the method(s) have already been created, so it’s time to run the method in question. This will generally contain 1-2 lines of code.

3. Assert – This is the test itself. We will assert that the result of the method is supposed to either be equal to, or not equal to, the expected result defined by the user. This will generally only contain one or two lines of code.

``` C#
[TestFixture]
        public class MathHelperTest
        {
            [TestCase(10, 20, 30)]
            [TestCase(-5, 15, 10)]
            public void Add_PositiveNumbers(int a, int b, int expected)
            {
                //Arrange
                MathHelper helper = new MathHelper();

                //Act
                int result = helper.Add(a, b, expected);

                //Assert
                Assert.That(result, Is.EqualTo(expected);
            }
}

```