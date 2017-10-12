Below are known memory leaks that occur in HPI

- Right clicking in search causes a Slick Grid leak
  - File - tableview.js
  - Code causing the leak -
     `$("input[type='checkbox']").one("click", function() {
          $("#contextMenu").hide();
      });`
  - Additional info- The following code causes a leak in search because the listener is never properly cleaned. Simply doing a `$("input[type='checkbox']").off()` on cleanup does not solve the issue. For more details speak with Steve K.
