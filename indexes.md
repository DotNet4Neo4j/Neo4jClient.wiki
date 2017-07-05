Manual indexing via the REST API is now called [Legacy Indexing](https://neo4j.com/docs/rest-docs/current/#rest-api-indexes) by Neo4j itself.

You should stop using it, and migrate to [indexes defined in schema instead](http://neo4j.com/docs/developer-manual/current/cypher/schema/index/).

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
