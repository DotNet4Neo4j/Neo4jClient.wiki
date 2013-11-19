## Influencing Serialization

The supplied object instance will be serialized to JSON using the
[JSON.NET library](http://json.codeplex.com/). If you want to influence this process, you can do so
using [their attributes](http://james.newtonking.com/projects/json/help/):

    public class MyNode
    {
        [JsonProperty("Bar")]
        public string Foo { get; set; }
    
        [JsonIgnore]
        public string Bar { get; set; }
    }
