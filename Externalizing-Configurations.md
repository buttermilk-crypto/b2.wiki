# Properties References

The key idea with references is that configuration files are often found on several locations: on the classpath, in folder external to the application, or even as additions on the commandline. Beyond this, we typically want to load these configurations on an order which provides for overrides. 

So for example we might have a base template filled with default values, and that is found in the classpath. We then want to provide override capability to the System Admin. That file goes outside the classpath in a config folder.

Bracket Properties provides a merge() API, which will take as input a properties file and add it to what is already present, overwriting keys if required:

    Properties base = ...;
    Properties override = ...;
    base.merge(override); // base now has all of override's properties plus its own. 
                          
Conflict keys are resolved in override's favor.

The properties reference idea is that we can make a list of config locations and then merge them all in list order. This is done via the LoadList class:

    File externalFile = ...;
    PropertiesReference externalRef = 
        new PropertiesReference(externalFile, StandardCharsets.UTF_8); // implicitly ReferenceType.EXTERNAL
    PropertiesReference classpathRef = new PropertiesReference(ReferenceType.CLASSLOADED, "/crlf/test.properties");
    PropertiesReference directRef = new PropertiesReference(ReferenceType.DIRECT, "key0=my override");

    Properties result = new LoadList()
        .addReference(externalRef)
        .addReference(classpathRef)
        .addReference(directRef)
        .load()
        .getProps();

 Note that currently this API expects all the files to end in the .properties file extension. It also requires classpaths to be in absolute form (i.e., start with a slash). 



