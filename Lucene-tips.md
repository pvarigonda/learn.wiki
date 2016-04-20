### `@IndexedEmbedded` and Analyzers
When you use `@IndexedEmbedded` you can't rely on the class level `@Analyzer` of the target class.  It will use whatever `@Analyzer` is on the indexing class.