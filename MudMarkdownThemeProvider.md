# Quick start

**1. Use `MudMarkdownThemeProvider`** instead of `MudThemeProvider` (typically in `MainLayout.razor` or `App.razor`):

```razor
@* Replaces <MudThemeProvider ... /> *@
<MudMarkdownThemeProvider Theme="_theme" @bind-IsDarkMode="_isDarkMode" />
<MudPopoverProvider />
<MudDialogProvider />
<MudSnackbarProvider />

@code {
    private bool _isDarkMode;

    private readonly MudTheme _theme = new()
    {
        PaletteLight = new MudMarkdownPaletteLight
        {
            CodeHighlight = MudCodeHighlightThemes.Light.GitHub,
        },
        PaletteDark = new MudMarkdownPaletteDark
        {
            CodeHighlight = MudCodeHighlightThemes.Dark.Dracula,
        },
    };
}
```

**2. Render markdown** as usual - code blocks now use the palette:

```razor
<MudMarkdown Value="@_markdown" />
```

# The provider

`MudMarkdownThemeProvider` derives from `MudThemeProvider`, so it accepts **all** the same parameters (`Theme`, `IsDarkMode`, `@bind-IsDarkMode`, `ObserveSystemThemeChange`, …). Swap the tag name and keep everything else:

```razor
<!-- before -->
<MudThemeProvider Theme="_theme" @bind-IsDarkMode="_isDarkMode" />

<!-- after -->
<MudMarkdownThemeProvider Theme="_theme" @bind-IsDarkMode="_isDarkMode" />
```

The code-highlight colors are read from the palette assigned to the theme:

| Mode | Palette read | Type it should be |
|------|--------------|-------------------|
| Light | `Theme.PaletteLight` | `MudMarkdownPaletteLight` |
| Dark  | `Theme.PaletteDark`  | `MudMarkdownPaletteDark`  |

`MudMarkdownPaletteLight` / `MudMarkdownPaletteDark` extend MudBlazor's `PaletteLight` / `PaletteDark`,
so you can still set every standard palette color on them:

```csharp
PaletteDark = new MudMarkdownPaletteDark
{
    // standard MudBlazor palette colors …
    Primary = "#bd93f9",
    Background = "#282a36",
    // … plus the code-highlight colors
    CodeHighlight = MudCodeHighlightThemes.Dark.Dracula,
};
```

> If the active palette does **not** implement `IMudMarkdownPalette` (e.g. a plain `PaletteDark`),
> the provider skips emitting code-highlight variables and code blocks fall back to the stylesheet's
> defaults. Use `MudMarkdownPaletteLight`/`MudMarkdownPaletteDark` to opt in.

# Custom palettes

A palette is a `MudMarkdownTheme.CodeHighlight` record. Assign your own colors - `MudColor` converts implicitly from a hex string:

```csharp
PaletteDark = new MudMarkdownPaletteDark
{
    CodeHighlight = new MudMarkdownTheme.CodeHighlight
    {
        Background = "#1E1E1E",
        Text       = "#D4D4D4",
        Keyword    = "#569CD6",
        String     = "#CE9178",
        Comment    = "#6A9955",
        Function   = "#DCDCAA",
        Type       = "#4EC9B0",
        Numbers    = "#B5CEA8",
    },
};
```

You can also start from a built-in palette and tweak a few colors (it's a `record`, so use `with`):

```csharp
CodeHighlight = MudCodeHighlightThemes.Dark.Dracula with
{
    Comment = "#8892b0",
    Numbers = "#ffb86c",
};
```

# Token slots

Every palette maps these slots:

| Property     | Applies to |
|--------------|------------|
| `Background` | code block background |
| `Text`       | default foreground (any token without a more specific color) |
| `Keyword`    | language keywords (`if`, `return`, `class`, `pub`, …) |
| `String`     | string & character literals |
| `Comment`    | comments |
| `Function`   | function / method names |
| `Type`       | type names (classes, structs, interfaces, enums) |
| `Numbers`    | numeric literals |