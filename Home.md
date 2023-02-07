# Neo4jClient

A .NET client for Neo4j, designed to make it easy to write Cypher queries in C# with IntelliSense.

Licensed under MS-PL. See LICENSE in the root of this repository for full license text.

## Getting the Library

Neo4jClient ships exclusively as [a NuGet package](http://nuget.org/List/Packages/Neo4jClient).

To install it, run `Install-Package Neo4jClient` in the NuGet Package Manager Console.

The NuGet package is automatically updated whenever new code is pushed to the central source repository. You may see several new builds per day during active development. We use a heavily test-driven approach to validate new features and to guard against regressions. In the absolute worst case, you can always roll back to an older version of the package anyway.

## Getting Help

For questions, ask [on StackOverflow using the neo4jclient tag](http://stackoverflow.com/questions/tagged/neo4jclient) and you'll generally get a response within 24 hours.

If you think you've found a bug or a missing feature, [open an issue](https://github.com/DotNetForNeo4j/Neo4jClient/issues) so we can fix it.

## Documentation

These pages only document our .NET library. They are __not__ intended to explain how Neo4j works. We're assuming that you understand nodes, relationships, indexing and Cypher queries. If not, you should refer to the [neo4j documentation](https://neo4j.com/docs/) for that information.

1. [Getting Connected](wiki/connecting) (start here)
2. [Performing Cypher Queries](wiki/cypher) (all the principles of our Cypher support that you need to know)
3. [Cypher Examples](wiki/cypher-examples) (specific examples)
4. [Influencing Serialization](wiki/serialization)
5. [Async Support](wiki/async)
6. [Bad Habits](wiki/bad-habits) (some we've seen in the wild, that we'd like you not to write)
 
## Commercial Support

The library is maintained by Charlotte Skardon on a best effort basis - if you want something specific for commercial reasons please feel free to reach out to her [via email](mailto:charlotte@anabranch.co.uk?subject=Neo4jClient)

## CI Build

The CI build is run via [AppVeyor](https://www.appveyor.com/) and is currently: [![Build status](https://ci.appveyor.com/api/projects/status/q96upd53uq0hyepe?svg=true)](https://ci.appveyor.com/project/CharlotteSkardon/neo4jclient)(https://www.myget.org/)