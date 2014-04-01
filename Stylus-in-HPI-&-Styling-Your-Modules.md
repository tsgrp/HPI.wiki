Since HPI is a "one page" application, we currently import all Stylus files at all times. They are imported in **{HPI_ROOT}/assets/css/index.css:**.

```css
/* VENDOR STYLES */
@import "hpi-default/jquery-ui-1.10.3.custom.css";
@import "../vendor/bootstrap/css/bootstrap.css";
...

/* HPI STYLES */
/***** HPI Base Styles - do not put any custom styles above this *****/
@import "styles/hpi.styl";

/***** Modules *****/
@import "styles/search/search.styl";
@import "styles/hpiadmin.styl";
...

/***** Actions *****/
@import "styles/actions/actionsCore.styl";
@import "styles/actions/sendEmail.styl";
...
```

