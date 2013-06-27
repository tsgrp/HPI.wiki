Now that we're under way with more of the client customizations type stuff, it's time to think about how we're going to handle one client wanting 'Upload' and the next wanting 'Add Document'.

There are few options available.
* Override a View and reset the template to a copy of the original where you changed the text you needed to change.
    * Worst Option
* Make the things you need ko observables, use the text data-bind and just sett the observables to what you need in your extended View.
    * Also a bad option. Observables are expensive.
* Use the built in functionality of Handlebar templating.
    * IMO the best option.

Take this mark up welcome.html:

    <div>Welcome to HPI</div>
 
Used in welcome.js

    Module.WelcomeView = Backbone.View.extend({
        template: welcome.js
    }};
 
We don't use it everywhere so you might not be aware of the serialize function. Any view can implement it and return a model to be compiled against the template:
 
welcome.html:

    <div>{{welcomeHeader}}</div>
 
welcome.js

    Module.WelcomeView = Backbone.View.extend({
        template: welcome.js,
        serialize: function(){
            return {
                welcomeHeader: "Welcome To HPI"
            };
        }
    }};
 
That's great! No all you have to do is override the serialize function. Taking it even further:
welcome.html:

    <div>{{welcomeHeader}}</div>
    <p>{{welcomeText}}</p>
 
welcome.js

    Module.localization = {
         welcomeHeader: "Welcome To HPI",
         welcomeText: "Lorem Ipsum foo bar"
    }
    Module.WelcomeView = Backbone.View.extend({
        template: welcome.js,
        serialize: function(){
            return Module.localization;
        }
    }};
 
Now in my welcome-custom.js if i just want to change the header but not the text:

    Module.localization.welcomeHeader = "Welcome to MAX"
