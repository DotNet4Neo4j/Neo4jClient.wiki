Manual indexing via the REST API is now called [Legacy Indexing](http://docs.neo4j.org/chunked/2.0.0-M06/indexing.html) by Neo4j itself.

You should stop using it, and migrate to [indexes defined in schema instead](http://docs.neo4j.org/chunked/2.0.0-M06/graphdb-neo4j-schema.html).

The following code still works with Neo4jClient, using the REST API under the covers, but is actively discouraged:

    // Create Index
    client.CreateIndex(
        "book_idx",
        new IndexConfiguration
        {
            Provider = IndexProvider.lucene, 
            Type = IndexType.exact 
        }, 
        IndexFor.Node);
    
    // Create and index a node in one go
    var bookRef = client.Create(
        book,
        new[] { new HasBook(client.RootNode)}, 
        new [] { new IndexEntry("book_idx") {{ "title", "p. stone" }} });
    
    // Re-index a node
    client.ReIndex(
        theBook.Reference,
        new[] { new IndexEntry ("book_idx") {{ "description", "philosophers stone" } }});
    
    // Query Index
    var books = client.Cypher
        .Start(new { book = Node.ByIndexQuery("book_idx", "title", "philosophers stone")
        .Return(book => book.As<Book>())
        .Results;
