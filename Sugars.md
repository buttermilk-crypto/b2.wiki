# The Adapter Pattern

In Bracket Properties prior to version 2.0, I had methods like intValue(key) in the Properties interface. Version 2.0 and above Properties interface has defined what I call a sugar:

	// sugar interface
	public Sugar sugar();

Which is shorthand for syntactical sugar. A Sugar is a class implementing the Adapter pattern, which is a runtime wrapper mediating a different interface, such as Types:

    public interface Types {
        public int intValue(String key);
        ...
    }

    public class TypeAdapter{

        Properties props;
        public TypeAdapter(Properties props){
            this.props = props;
        }

        public int intValue(String key){
            return Integer.intValue(props.get(key));
        }

        // ...
    }

Which allows a construction like:

    Types ts = props.sugar().types();
    int ival = ts.intValue(key);

Sugars are not implementing the Decorators pattern, they can't be added one on top of another, i.e., sugars do not actually implement the Properties interface. 

Some sugars work to change the value of a property in the form of a side effect, such as the Sec.obfuscate(key) method:

    Properties props =  ...;
    props.put("key", "sensitive value");
    Sec ss = props.sugar().sec(char [] password);
    ss.obfuscate("key"); 
    String obfuscated = props.get("key"); // returns something like lHvK4ifXj7CFYh+8gIsOODjT5hWmpMtYe+By9+yTsb4= 

After this call, props.get("key") will keep returning the obfuscated value and it will also be output on serialization. There is a complementary "deobfuscate" method to decrypt it back as well.

Other sugars add additional capabilities to do something interesting which would be overkill in the Properties interface, such as Dot:

    Properties props = ...;
    props.put("item.0", "value0");
    props.put("item.1", "value1");
    props.put("item.2", "value2");
    props.put("item.3", "value3");

    Dot dot = props.sugar().dot();
    String list = dot.delimitedList("item", ":"); // list is value0:value1:value2:value3

There is a simple templating sugar for accessing Environment variables and system properties:

    



