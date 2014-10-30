## Context

This page shows examples of code that we've seen on projects which use Neo4jClient, but which could be written better.

## Using string.Format

This code is **very** unsafe:

    .Where(string.Format("x.EmailAddress = '{0}'", email))

It's open to Cypher-injection risks and encoding problems.

It's also very slow because it forces the query plan to be recompiled on every request, because the query text varies for each request.

Use a named parameter instead:

    .Where("x.EmailAddress = {email}")
    .WithParams(new { email })

Or, for simple scenarios like this, use the lambda syntax:

    .Where((User x) => x.EmailAddress == email)

This syntax automatically generates parameters.

## Returning Node<T> unnecessarily, then throwing it away

This code is pointless:

    graphClient.Cypher
        .Something(...)
        .Return(foo => foo.Node<T>())
        .Results
        .Select(n => n.Data)

It gets the node within the `Node<T>` wrapper object, then throws that object away by selecting the `Data` property (which is of type `T`).

Skip the wrapper object, and just return the type you need:

    graphClient.Cypher
        .Something(...)
        .Return(foo => foo.As<T>())
        .Results
