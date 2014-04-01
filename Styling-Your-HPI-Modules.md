Module-specific Stylus files are found in **{HPI_ROOT}/assets/css/styles/{modulename}/{modulename}.styl**
- If you are creating a new module, follow the above folder structure.
- If you are modifying an existing module, look for a .styl file first, and feel free to create one if one doesn't exist.
- Then import your new file in **{HPI_ROOT}/assets/css/index.css**. Make sure it is below the vendor and hpi.styl files.