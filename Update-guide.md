## Update to 0.0.5
In WebAssembly
```cs
builder.Services.AddMudMarkdownServices();
```
In Server
```cs
services.AddMudMarkdownServices();
```
## Update to 0.0.4
Property `H*Typo` has been replaced with `OverrideHeaderTypo`.
```razor
<MudMarkdown OverrideHeaderTypo="HandleHeaderTypo" />

@code
{
	private static Typo HandleHeaderTypo(Typo originalTypo) =>
		originalTypo switch
		{
			Typo.h1 or Typo.h2 => Typo.h3,
			Typo.h3 => Typo.h4,
			_ => originalTypo
		}
}
```
## Update to 0.0.3
Add a JavaScript file reference to `Pages/_Host.cstml` (Server) or `wwwroot/index.html` (WebAssembly) at the end of the `<body>` element.
```html
<script src="_content/MudBlazor/MudBlazor.min.js"></script>
<script src="_content/MudBlazor.Markdown/MudBlazor.Markdown.min.js"></script> <!-- Add this line -->
```