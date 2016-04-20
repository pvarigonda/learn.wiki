### `@IndexedEmbedded` and Analyzers
When you use `@IndexedEmbedded` you can't rely on the class level `@Analyzer` of the target class.  It will use whatever `@Analyzer` is on the indexing class.

### Using wildcard characters * and ? as starting chars for a wildcard query Luke
Remember to check `Allow leading * in wildcard queries` checkbox, otherwise you will get `You cannot use a * or ? symbol as the first character of a search.` error.