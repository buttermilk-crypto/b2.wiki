# Origins

Bracket Properties is a project started by Dave Smith in 2011. 

I was challenged at the time by configuration issues at work with Liferay Portal. Liferay had a properties driven configuration solution but it seemed to be hampered by limitations in the properties file format itself. The challenge was to merge configurations which are external-overrides along with classpath-based defaults. The Liferay solution worked but was not elegant.

Looking into the matter I noticed some potential deficiencies in Java(tm) properties. The java.util.Properties class looks like it was put together in an afternoon, not thought through or designed: it is a Map, rather than having a map, and it lacked sufficient object-oriented structure for the role it was proposed to fill. For example, the entire serialization was compressed into two methods, load() and store(). The actual documentation on the format is also compressed into comments in the javadoc on these two methods.

Initial work on an improvement was done mostly in 2011-2012. At the time I was learning about parsing and wanted to do something practical (but beginner-level) in that vein. 

Java(tm) properties actually are not a good vehicle for studying parsing because, as I found out, the format contains inherent ambiguities. For many users, the following constructs are all expected to be equivalent:

    # whitespace after the key and before the value
    key0 = value0   
    # whitespace before and after the key and value
      key0   =   value0
    # no whitespace, key and value are concisely expressed
    key0=value0

There is also an expectation for keys like this to be valid:

    \:\==value1

Which is a key ":=" for a value called "value1". 

A more subtle problem endemic to the properties format is the issue of encoding. It requires unicode escapes for all but the ASCII char range. That might have been OK in 1995. Today we really no longer have any excuse for ASCII limitations within programming languages. It's an internationalized world. 

The final issue, which is the most important, was lack of ordering on the keys during serialization.

It turns out that in the broader picture of configuration systems, consistent ordering in a configuration file is critical to the possibility of effectively communicating higher order structures. Java(tm) properties are line-based, which means the basic structure depends on lines of text. This is not a problem in itself; but without consistent ordering of the lines the possible higher order data structures which can be communicated in the configuration is limited to keys and values - a raw hashmap. This turns out to be inadequate for many applications of the configuration task. 

The lack of comment serialization is just a reflection of the above problem. Comments or metadata are a higher order structure which can be easily represented in a line-based configuration, but not as a raw key-value hashmap. More structure - specifically ordering - is required to represent them.

A corollary is the desire to provide round-tripping in serialization. Java(tm) properties cannot do that due to order not being retained and lack of data structures sufficient to capture comments.    

[![ghit.me](https://ghit.me/badge.svg?repo=buttermilk-crypto/b2)](https://ghit.me/repo/buttermilk-crypto/b2)