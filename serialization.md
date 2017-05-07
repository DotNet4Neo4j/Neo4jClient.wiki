## Influencing Serialization

The supplied object instance will be serialized to JSON using the
[JSON.NET library](https://github.com/JamesNK/Newtonsoft.Json). If you want to influence this process, you can do so
using [their attributes](http://www.newtonsoft.com/json/help/html/SerializationAttributes.htm):

    public class MyNode
    {
        [JsonProperty("Bar")]
        public string Foo { get; set; }
    
        [JsonIgnore]
        public string Bar { get; set; }
    }
