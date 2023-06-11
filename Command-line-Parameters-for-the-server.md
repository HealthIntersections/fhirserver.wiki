= Command Parameters =

The server always runs with parameters (running without parameters only happens in windows service mode). They key parameter is '''-cmd {parameter}''' - tell the server what to do. The '''-cmd''' parameter has a following command that identifies what the server should do:

  * '''console''' or '''exec''': Run the server directly, not as a service. 
  * '''install''': install the service (-name and -title options apply, see below). note that this is usually done by the installer, and so is not necessary
  * '''start''' - start the service (same as starting through the service manager) (-name option applies, see below)
  * '''stop''' - stop the server (same as stopping through the service manager) (-name option applies, see below)
  * '''remove''' - remove the service from the windows service catalogue (-name option applies, see below)
  * '''tests''' - run the tests 
  * '''unmount''' - remove the tables from the database for the nominated endpoint
  * '''mount''' - create the base tables in the database for the nominated endpoint
  * '''remount''' - combination of both unmount + mount
  * '''load''' - populate data into the database after mounting (needs -packages parameter too)

Note that it is highly recommended to only manage the database through the Console Manager for end points/ 

Alternatively, the server accepts a few special parameters in place of the '''-cmd''' parameter
* '''-tests''': Run the server test cases. Needs additional parameters for the 3 test content directories, see below, and also optionally '''-gui''' to run the tests using the interactive GUI mode
* '''-testinsight''' Only for use to debug under delphi TestInsight
* '''-gui: run the user interactive terminology service (for use with HL7 UTG)
* '''-help''': get a link to this page

The only one that should be relevant to users of the server is -help

= Configuration =

The server configuration is entirely defined by a configuration file. Generally, configuration files are edited through the FHIR Console (Management tab). The default configuration file is fhirserver.cfg in the same directory as the server, but you can nominate an alternative location using the -cfg parameter:

* '''-cfg {filename}''': The name of the server configuration file to use. Default is 'fhirserver.cfg' in the same directory

Alternatively, you can nominate a full url starting with either '''http:''', '''https:''', or '''file:''' that refers to an remote configuration, and the server will download the configuration from the given location. e.g. '''-cfg http://tx.fhir.org/config'''

When using remote configuration like this, there are three additional parameters that control the remote configuration:

* '''-realm {codes}''': A comma separated list of realms to load content for. Default is all realms ('''*''')
* '''-version {versions}''': A comma separated list of version end-points to support .e.g /r3 /r4 etc. Default is all versions ('''*''')
* '''-local {folder}''': The folder to store downloaded resources (typically 10GB or so). Default is a folder on the local system drive, but a local network drive can be specified here if the server runs e..g on a docker. 

= Additional parameters: =


* '''-log {filename}''': Specify the filename to log to. Otherwise the server logs to the nominated system temp folder (or, on windows, c:\temp if it exists)
* '''-name {name}''': for '''-install''': specify the name of the server to install (defaults to 'FHIRServer')
* '''-title {title}''': for '''-install''': specify the displayed title of the server to install (defaults to 'FHIR Server')
* '''-endpoint {code}''': for  '''-mount''' / '''-unmount''' / '''-remount''' / '''-load''' : specify the end point of the endpoint to perform database operations (on the database for the endpoint)
* '''-packages {list}''': for  '''-mount''' / '''-remount''' / '''-load''' : specify a set of packages to load into the database. A list of packages, separated by commas, with no spaces. Packages are identified by either {npm-id} or {mpn-id}#{version}
* '''-fake-console''': specially for debugging on OSX. On OSX, there's no console apps unless running in terminal, so when debugging, this parameter creates a fake console to watch what's going on
