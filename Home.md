# Origins

Bracket Properties is a project started by Dave Smith in 2011. I was challenged at the time by configuration issues at work with Liferay Portal. Liferay had a properties driven configuration solution but it seemed to be hampered by limitations in the properties file format itself. The challenge was to merge configurations which are external-overrides along with classpath-based defaults. 

Looking into the matter I noticed some potential deficiencies in Java(tm) properties. The java.util.Properties class looks like it was put together in an afternoon, not thought through or designed: it is a Map, rather than having a map, and it lacked sufficient object-oriented structure for the role it was proposed to fill. For example, the entire serialization was compressed into two methods, load() and store(). The actual documentation on the format is also compressed into comments in the javadoc on these two methods.

Initial work on an improvement was done mostly in 2011-2012. At the time I was learning about parsing and wanted to do something practical (but simple) in that vein. 

Java(tm) properties actually are not a good vehicle for studying parsing because, as I found out, the format contains inherent ambiguities. For many users, the following constructs are all expected to work:

    # whitespace after the key and before the value
    key0 = value0   
    # whitespace before and after the key and value
     key1   =   value1
    # no whitespace, key and value are concisely expressed
    key2=value

There is also an expectation for keys like this to be valid:

    \:\==value1

Which is a key := for a value called "value1".
 

A more subtle problem endemic to the properties format is the issue of strict ASCII encoding. That might have been OK in 1995. Today we really no longer have any excuse for ASCII limitations. It's an internationalized world. 


