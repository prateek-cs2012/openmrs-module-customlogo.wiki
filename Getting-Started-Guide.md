Wanna have a quick demo with openmrs? Need your logo and your login page? Install this module in your reference application-based project and it IS DONE. 

Here are the steps to follow on your existing reference application instance:

1. Clone the module using 
`git clone https://github.com/prateek-cs2012/openmrs-module-customlogo.git`
2. Go to the root directory of the module
3. Build the module using `mvn clean install` Note a .omod file is generated at the location omod/target/*.omod
4. Add the module to your application
   Here are a couple of ways in which you might install it: 
     4.1 Login to the application as a system administrator >>>> Go to System Administration >>> Advanced Administration >>> Manage Modules >>> Add or Upgrade module >>> Use the file chooser to locate the generated omod file >>> upload and wait for the system to respond.
    4.2 Add the generated file into the OpenMRS module directory and re-start the application server
5. Configure the logo: After the module is loaded, Go to the manage apps section 
and add an app with a structure like:

`{ 
   "id":"overrideSettings",
   "extensions":[ 
      { 
         "id":"override.configureStandardHeader",
         "extensionPointId":"org.openmrs.module.appui.header.config",
         "type":"config",
         "extensionParams":{ 
            "logo-icon-url":"/ms/uiframework/resource/customlogo/image.jpeg"
         }
      }
   ]
}`

6. Enjoy your beverage, as the task is complete.
