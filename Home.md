# Neo4jClient

A .NET client for Neo4j, designed to make it easy to write Cypher queries in C# with IntelliSense.

For historical reasons, Neo4jClient also supports basic CRUD operations (legacy), legacy indexing (legacy) and Gremlin queries (also legacy). The Neo4j direction is towards everything being done via Cypher, and Neo4jClient is onboard with that vision. None of the non-Cypher interfaces are seeing active development. Over time, more and more of them will have `[Obsolete]` attribute added to that. This is primarily driven by the underlying Neo4j APIs becoming legacy themselves, and because Cypher is just a better way to do most things anyway.

Licensed under MS-PL. See LICENSE in the root of this repository for full license text.

## Getting the Library

Neo4jClient ships exclusively as [a NuGet package](http://nuget.org/List/Packages/Neo4jClient).

To install it, run `Install-Package Neo4jClient` in the NuGet Package Manager Console.

The NuGet package is automatically updated whenever new code is pushed to the central source repository. You may see several new builds per day during active development. We use a heavily test-driven approach to validate new features and to guard against regressions. In the absolute worst case, you can always roll back to an older version of the package anyway.

## Getting Help

For questions, ask [on StackOverflow using the neo4jclient tag](http://stackoverflow.com/questions/tagged/neo4jclient) and you'll generally get a response within 24 hours.

For general discussions, and the occasional announcement about more major updates to the library, join the [Neo4jClient Google Group](https://groups.google.com/forum/?fromgroups=#!forum/neo4jclient).

If you think you've found a bug or a missing feature, [open an issue](https://github.com/Readify/Neo4jClient/issues) so we can fix it.

## Documentation

These pages only document our .NET library. They are __not__ intended to explain how Neo4j works. We're assuming that you understand nodes, relationships, indexing and Cypher queries. If not, you should refer to the [neo4j documentation](http://docs.neo4j.org/) for that information.

1. [Getting Connected](wiki/connecting) (start here)
2. [Performing Cypher Queries](wiki/cypher) (all the principles of our Cypher support that you need to know)
3. [Cypher Examples](wiki/cypher-examples) (specific examples)
4. [Influencing Serialization](wiki/serialization)
5. [Async Support](wiki/async)
6. [Bad Habits](wiki/bad-habits) (some we've seen in the wild, that we'd like you not to write)
 
Blog posts:

* [Using Neo4j with F# - Cypher 2.0](http://geekswithblogs.net/cskardon/archive/2013/11/27/using-neo4j-with-f-ndash-cypher-2.0.aspx)

Legacy documentation:

1. [Basic CRUD Operations](wiki/crud) (legacy)
2. [Performing Gremlin Queries](wiki/gremlin) (legacy)
3. [Working with Relationships](wiki/relationships) (legacy)
4. [Working with Indexes](wiki/indexes) (legacy)

## Commercial Support

The library is predominantly written by consultants from [Readify](http://readify.net). This is done in the course of supporting some of our commercial customers who use Neo4j, then as a general open source project on a best-effort basis. If you'd like something more guaranteed, or related Neo4j and .NET consulting services, [get in touch](mailto:info@readify.net).

## Related Projects
Other projects of interest, but not maintained nor supported by this project are 

#### [Neo4jClient.Extension](https://github.com/simonpinn/Neo4jClient.Extension)
Merge, match and create nodes or relationships using domain objects directly.

#### [Trinity](https://github.com/neutmute/trinity)
Provides repository pattern classes for Neo4jClient including an AppSettings repository 

#### [graph-story-client](https://github.com/neutmute/graph-story-client)
A .NET client for API's exposed by the Neo4j host [GraphStory.com](http://www.GraphStory.com)


## CI Build

The CI build is run via [My-Get](https://www.myget.org/) and is currently: [![neo4jclient-tx MyGet Build Status](https://www.myget.org/BuildSource/Badge/neo4jclient-tx?identifier=57c22856-7609-4211-a432-a1ecdf6f1497)](https://www.myget.org/)
