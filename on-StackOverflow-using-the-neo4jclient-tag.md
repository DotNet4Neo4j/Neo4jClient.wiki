Hi!

I'm trying to create a generic repository. For some reason, having a parameter in the Match() clause does not seems to work. Anyone know what the problem might be? My code looks like this (I'm a C#/.net Developer):

     private IEnumerable<T> GetNodCollectionByLabel<T>(string nodLabel)
        {
            IEnumerable<T> entityList = new List<T>();

            var currentNodLabel = nodLabel;

            entityList = _graphClient.Cypher
                .Match("(entity:{entitytLabel})")
                .WithParam("entitytLabel", currentNodLabel)
                .Return(entity => entity.As<T>())
                .Results;

            return entityList.ToArray();
        }

The exception is:

SyntaxException: Invalid input '{': expected whitespace or a label name (line 1, column 15 (offset: 14))
"MATCH (entity:{nodLabel})"
              ^