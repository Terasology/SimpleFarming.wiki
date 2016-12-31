Note: This test plan is created in order, please follow the test order so that it's easier for you to test the module. You can use the `give <item name>` command to get the items needed.

Setup Test (1 Tests)
----------
Before we begin testing the functionality of the module, we need to make sure that the module is running without any conflicts and errors by following this steps:

1. Download/Update the SimpleFarming module.
`gradlew fetchModuleSimpleFarming`

2. Create a new world with only SimpleFarming module and it's dependencies activated.
3. Verify that the world has been successfully created and loaded. Check for errors in the console.

Seed Test (1 Test)
----------
Seed is the most essential part of SimpleFarming, without it the whole module can't be tested. So we need to test it first!

 1. Right-click on the ground while holding a TestberrySeed.
 2. Verify whether or not the seed is planted.

Growth Test (3 Tests)
----------
After you planted the seed, the plant will start growing. Now we need to verify whether or not the plant is growing like it's suppose to be.

**Basic Growth Test**
 1. Plant a TestberrySeed.
 2. Verify whether or not the plant grows.

 **Random Interval Growth Test**
 1. Plant 5 TestberrySeed ***(Be as fast as you can)***
 2. Verify whether or not the plant grows in a random interval, somewhere between 5-10 seconds ***(Not all of them grow in the same time).***

*Note: If this test fails, try doing it again. This test can be a bit inconsistent due to the limited sample size.*

 **Fixed Growth Test**
 1. Plant 5 TestberrySeed ***(Be as fast as you can)***
 2. Verify whether or not the plant grows within 10 seconds at maximum.

Harvest Test (1 Test)
----------
1. Plant a TestberrySeed
2. Wait until it's fully-grown. ***(This is indicated by berries appearing in the bushes)***
3. Press `e` while facing the bush.
4. Verify whether or not a Testberry is dropped near the bush.

Destroy Test (1 Test)
----------
 1. Plant a TestberrySeed
 2. Destroy the TestberryBush by holding left-click while facing the bush until it's destroyed.
 3. Verify whether or not a TestberrySeed is dropped.

 
Item Test (2 Tests)
----------
**Growth Can**
 1. Plant a TestberrySeed
 2. Right-click on the plant while holding the Growth Can.
 3. Verify whether or not the plant immediately grows into the next growth stage.

**Ungrowth Can**

*Use the plant from the previous test*

1. Right-click on the plant while holding the Ungrowth Can
2. Verify whether or not the plant immediately goes back 1 growth stage.
