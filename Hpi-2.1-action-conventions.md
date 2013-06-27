How to add an action:

1. Place the javascript file in modules/actions/myaction.js (all lowercase)
1.     Place the action markup in templates/actions/myaction.html (lowercase)
1.     Add an entry for your action in configs/config-actions.js  (lowercase)
1.     myaction : "modules/actions/myaction.js"
1.     Add an entry in modules/actions/actionmodules
    1. In the define array add the action. (this is the key from config.js) "myaction"
    1. In the method sig, add the package as a param at the same index as the action is in the define array. (Starts with Uppercase)
    1. Add a mapping to the array. This maps the actionId (as known to OC and the module export in the method sig
        myAction : MyAction