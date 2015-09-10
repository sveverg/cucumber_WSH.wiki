To run application, execute main.js with argument &lt;path to the project root&gt;. E.g.
`cscript.exe main.js testProject`

##### Project root and structure
CucumberWSH expects first argument to be path to the project root. This root contains executed features, step definitions, test reports, user scripts and all the data files, used by the application. Any path, which you specify among command line arguments or in the configuration file, considered by default as relative to the project directory. 

In project root you can arrange files with any method you wish. Configuration file (by default it's config.js in the application folder) contains records "features" and "scripts", destined for describing location of the same type files in your project structure. Good point is that you can use wildcard characters '*' and '?' in any part of path, not only in file name. Bad point, javascript requires double backslashes('\\\\');

##### Optional arguments
CucumberWSH accepts following command-line options: 
* **-r**: feature execution reports are also printed in console
* **-c &lt;path&gt;** : specifies configuration file
* **-C &lt;path&gt;** : specifies configuration file with absolute path
* **-f &lt;path&gt;** : specifies unique feature file, which will only be executed
* **-F &lt;file name&gt;** : same as -f, but accepts only file name. If some feature files in project share the same name, application is terminated with message "Too much files with same name &lt;file name&gt;".

Currently you should separate arguments with spaces (use "-r -c &lt;path&gt;", not "-rc&lt;path&gt;").



