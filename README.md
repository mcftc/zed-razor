# Razor for Zed

Syntax highlighting for ASP.NET **Razor** files (`.cshtml`, `.razor`) in [Zed](https://zed.dev):

- C# inside `@{ … }` blocks, `@expressions`, `@if / @foreach / @switch`, `@model`, `@using`, `@inject` and other directives
- the HTML around them (highlighted by Zed's HTML support)
- `@* Razor comments *@`, bracket matching and auto-closing

Built on the [tree-sitter-razor](https://github.com/tris203/tree-sitter-razor) grammar.

Language-server features (completion, go to definition) come from the C# extension when the project is open; this extension adds the Razor file type and highlighting.

## Credits

See [NOTICE](NOTICE): C# highlight queries from [zed-extensions/csharp](https://github.com/zed-extensions/csharp) (Apache-2.0), Razor queries and grammar from [tris203/tree-sitter-razor](https://github.com/tris203/tree-sitter-razor) (MIT).
