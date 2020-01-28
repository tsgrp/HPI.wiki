A database is needed to run SuggestR. The commonly used one is Derby DB. Any DB may be used with SuggestR, but that will be done at your discretion 
http://db.apache.org/derby/derby_downloads.html
1. Download Derby DB from here: `http://db.apache.org/derby/papers/DerbyTut/install_software.html`. Make sure to download version 10.14.2.0 of Derby DB.
2. Go to this link: `http://db.apache.org/derby/papers/DerbyTut/install_software.html` and perform all the sections up to and including `Set DERBY_INSTALL`, but do not do anything after that.
3. Next, go to this link `http://db.apache.org/derby/papers/DerbyTut/ns_intro.html`. Complete the two sections titled `Configure environment` & `Start Network Server`.
4. To start Derby, navigate to the derby bin directory and run the `startNetworkServer.sh`. Note the URL it is running on.
