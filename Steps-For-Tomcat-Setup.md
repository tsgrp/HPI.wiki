Run bbb release:

1. run bbb tsgServer + overlay parameters ( for abbvie its: **bbb tsgServer:dctm-AbbVie:dctm**)
2. add  **console.log(JSON.stringify(conf));**  to the end of the compiled config.js file at code/app/config.js
3. open browser to hit localhost:9000
4. copy the stringified conf output from the console log
5. shutdown server
6. paste console log content (from step 4) to replace **conf** in **require.config(conf);**, which is at the very end of the config.js file
7. run bbb release
8. compiled js will be in the **code/dist/release** folder. (the code/dist/debug folder has the un-minified version of require.js file for debugging purposes)

