### Update to 0.0.3
Add a JavaScript file reference to `Pages/_Host.cstml` (Server) or `wwwroot/index.html` (WebAssembly) at the end of the `<body>` element.
```html
<script src="_content/MudBlazor/MudBlazor.min.js"></script>
<script src="_content/MudBlazor.Markdown/MudBlazor.Markdown.min.js"></script> <!-- Add this line -->
```