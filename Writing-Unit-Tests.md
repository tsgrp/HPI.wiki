For information on running unit tests, see [this page](https://github.com/tsgrp/hpi/wiki/Running-Unit-Tests)

## What is a Unit Test?

Unit tests test a very small section (a ‘unit’) of code. It is the most granular type of test that can be written. They are intended to test basic logic (if/else), and to make sure things occur in a code block that you would expect (a method is called, a variable’s value is updated, etc).
    
**Original Code:**

    var blah = 0;
    myFunc = new function(blahValue){
        blah = blahValue;
        if(blah > 3){
            blah = blah - 1;
        } else {
            blah = blah + 1;
        }
    }

**Test Code:**

    it("decrements blah's value by one if the param value is greater than 3", function(){
        myFunc(4);
        expect(blah).toEqual(3); 
     });

    it("increments blah's value by one if the param value is less than 3, function(){
        myFunc(1);
       expect(blah).toEqual(2);
    });

A unit test should not test the following:

* 3rd party library logic - we assume that when we use jquery functions or call save on a backbone model, that it does the right thing.

* Code that spans multiple modules/views/models/files - A unit test shouldn’t test code by triggering an event in one module that calls code in another. This should be split into two separate tests. One tests if the event is triggered in the first module. The second (or more tests) should confirm that code that is called by the trigger does what it is supposed to.

## Where should my unit test file go?

Most files in HPI have a corresponding unit test file. For example, formsupport.js has a corresponding formsupportSpec.js file in codetest/tests/modules. If the file you are writing a unit test for doesn’t have a spec file, create a new one. Use the other spec files for examples on the general file syntax

## Where should my test go in the spec file?

If you read the documentation, you know that tests are divided into ‘describe’ sections and each test uses an ‘it’ function to run an individual test. Describes can be nested, which is useful for creating very specific testing sections. 

If you are writing a test in a spec file that already exists, find the describe section that best matches your test. There could be only one describe, there could be describes nested to the very function you are testing. It depends on the module. If you are unsure, talk to your analyst. They should be able to point you in the right direction. In general, my recommendation is that each view should have its own describe, and, if there is a large, complex method, give it its own nested describe as well.

Don’t let the fact that you don’t know where to put your test keep you from writing a test! Better to have a misplaced test than no test at all.

## How do I write a unit test?

First things first - read the documentation! We use the jasmine testing suite to test HPI. We are a few versions behind. Read the documentation [here](http://jasmine.github.io/1.3/introduction.html). This gives a very good overview of the capabilities of jasmine to test code and how to write tests generally.

After reading the documentation above, the next best resource are other tests in HPI. Big caveat here - no test you write will be the exact same as another test (even if you are testing the same method), so make sure your test is complete, tests what you expect it to test, and doesn’t cause any phantom errors (see below).

##What should my unit test look like?

This depends heavily on what module you are testing, but in general a test should do the following:

1. Mock out anything you need for the test - config, model, view, variable, etc.
1. Spy on any functions you don’t want called - this includes any jquery call, any method that will get called in the course of the test that doesn’t affect your test (see common pitfalls below), any event triggers (no trigger should ever be called through in a unit test)
1. Set-up everything you need to get to your testing scenario - create view, call method, set property values, etc.
1. Run the code you are testing - call the method, initialize the view, trigger the event, etc.
1. Test the results of running that code - use expect statements to see if what you expect from the results happened - variable value was updated, view was created, method was called, event was triggered, etc.
1. Clean up - remove views and subviews (see phantom errors below), reset global variables (if you set app.user to something odd, put it back where it belongs, for other tests), turn off event listeners.

## How do I debug my unit test?

1. Open a browser tab to localhost:9876, you should see a screen with a green bar at the top and a ‘Debug’ button on the right
1. Click ‘debug’, opens up a new tab
1. Use Chrome Dev Tools (F12) and refresh this page (F5) to debug through tests. Will need to close/reopen if changes to code are made.

## Phantom Errors - What are they?

Phantom error is a TSG-coined term that refers to unit tests that fail ‘randomly’ and not in all environments. There can be a variety of causes, but the most common are:

* Timing issues - an ajax call is made/mocked out and a waitsFor/run block isn’t used

**Original Code**

    var myCollection = new Backbone.Collection();
    var myNum = 0;
    var myFunc = function(){
        myCollection.fetch().done(function(){
            myNum++;
        });
    };

**BAD Test Code**

    it("increments myNum after myCollection is fetched", function(){
        myFunc();
        //this will fail if the fetch doesn't return before the expect
        //statement is
        expect(myNum).toEqual(1);
    });

**GOOD Test Code**

    it("increments myNum after myCollection is fetched", function(){
        myFunc();
        waitsFor(function(){
            return myNum > 0;
        });
        runs(function(){
            expect(myNum).toEqual(1);
        });
    });

* Expect statement in andCallFake methods
* View listener sticking around - you trigger an event and a view that is hanging around in the background listens to and executes code that causes an error

**Original Code**

    myView = new Backbone.View.extend({
        initialize: function(options){
            this.subView = new Backbone.View();
            this.listenTo(this.subView, "someEvent", function(param){
                //do something here
            });
        },
        someFunction: function(){
         //does something
        }
    });

**BAD Test Code**

    it("does something", function(){
       var testView = new myView();
       //test something
       expect(something).toEqual(somethingElse);
       //NO CLEAN UP OF VIEWS
    });

**GOOD Test Code**

    it("does something", function(){
        var testView = newView();
        //it does something
        expect(something).toEqual(somethingElse);
        testView.subView.remove();
        testView.remove();
    });

* Global variable is changed in a different test, and your test depends on it having a specific value (or no value) and so your test bombs.
* A mock object isn’t generated using _.extend or a function, its value is changed, and then a test uses it with the updated value. It bombs because the mock object doesn’t match what the test expected. EXAMPLE NEEDED
* The method ‘setTimeout’ is used, and fires off code randomly while in the middle of another test that causes it to bomb

## Unit Test Best Practices

To avoid phantom errors and to make sure your tests run smoothly, follow these general guidelines:

* Read the section above on phantom errors and follow their examples.
* Unit test reporting names are composed in the following way: Top-level describe string, Sub-level describe string, (etc), it string. Make sure your final string makes a coherent statement for easy debugging. EXAMPLE NEEDED
* When spying on a function and using andCallFake, the function you pass in will replace the function you are spying on. Make sure it takes in the same parameters and returns the same thing as the function you are spying on. EXAMPLE NEEDED
* Spy on any method the code calls that you aren’t testing. This includes any ko.computeds, event-triggered methods, callback functions, etc. You never know what these methods will do and how they will interfere with future tests. Remember, unit tests work on small parts of code, so nothing besides what code you are testing should be run.


## How do I code review unit tests?

1. Does the test name match what the test is doing?
    * Is the test name readable/understandable?
    * Do the expect statements line up with the test name?
    * Are there expect statements that don’t directly apply to this test?
1. Phantom error check (see examples above)
    * Are they cleaning up subviews and views after each test?
    * Are all mock variables coming from a function or _.extend?
    * When making asynchronous calls, are waitsFor/run blocks being used?
    * Are any global variables being set or changed? Are they being returned to the state they were in before the test?
    * Are expect statements in the right place?
1. Is all new functionality being tested?
    * Are all new functions being tested?
    * Are all if/else blocks being tested?
1. If a bug fix, if the new code is taken out, does the unit test fail?