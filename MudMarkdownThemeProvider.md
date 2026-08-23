# Code Highlight Theming

How to color fenced code blocks rendered by `MudMarkdown`.

> **Heads up - `CodeBlockTheme` is deprecated.**
> The old `CodeBlockTheme` enum (set via `MudMarkdownStyling.CodeBlock.Theme` or `IMudMarkdownThemeService`)
> is obsolete. Code highlighting is now driven by your **`MudTheme` palette** through
> [`MudMarkdownThemeProvider`](#the-provider), so the code colors follow the same light/dark switch as the
> rest of your app. See [Migrating from `CodeBlockTheme`](#migrating-from-codeblocktheme).

## Contents

- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [The provider](#the-provider)
- [Built-in palettes](#built-in-palettes)
- [Custom palettes](#custom-palettes)
- [Token slots](#token-slots)
- [Supported languages](#supported-languages)
- [Migrating from `CodeBlockTheme`](#migrating-from-codeblocktheme)
- [Advanced: the CSS variables](#advanced-the-css-variables)

## How it works

1. Code is tokenized **natively in C#** (no `highlight.js`) into `hljs-*` spans.
2. `MudMarkdownThemeProvider` (a drop-in replacement for `MudThemeProvider`) reads the **active**
   palette - `PaletteDark` when dark mode is on, otherwise `PaletteLight` - and, if that palette implements
   `IMudMarkdownPalette`, emits a set of CSS variables for the code colors.
3. The bundled stylesheet maps the `hljs-*` classes onto those variables.

Because the colors are just palette values, toggling `IsDarkMode` re-colors the code automatically.

## Quick start

**1. Use `MudMarkdownThemeProvider`** instead of `MudThemeProvider` (typically in `MainLayout.razor`
or `App.razor`):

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

That's it. No `Styling`/`CodeBlockTheme` needed.

## The provider

`MudMarkdownThemeProvider` derives from `MudThemeProvider`, so it accepts **all** the same parameters
(`Theme`, `IsDarkMode`, `@bind-IsDarkMode`, `ObserveSystemThemeChange`, …). Swap the tag name and keep
everything else:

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

## Built-in palettes

Ready-made palettes live in `MudCodeHighlightThemes`, grouped by intended background.

**`MudCodeHighlightThemes.Light`**

`LightPlus` · `GitHub` · `Solarized` · `OneLight` · `Gruvbox` · `Ayu` · `QuietLight` · `Tomorrow`
· `CatppuccinLatte` · `RosePineDawn` · `PaperColor` · `Xcode` · `Material`

**`MudCodeHighlightThemes.Dark`**

`DarkPlus` · `Dracula` · `Monokai` · `OneDark` · `Nord` · `Solarized` · `Gruvbox` · `TokyoNight`
· `NightOwl` · `Material` · `GitHub` · `Cobalt2` · `Zenburn` · `CatppuccinMocha` · `RosePine` · `Ayu`

```csharp
PaletteLight = new MudMarkdownPaletteLight { CodeHighlight = MudCodeHighlightThemes.Light.OneLight };
PaletteDark  = new MudMarkdownPaletteDark  { CodeHighlight = MudCodeHighlightThemes.Dark.OneDark };
```

The defaults (if you don't set `CodeHighlight`) are VS Code **Light+** / **Dark+**.

## Custom palettes

A palette is a `MudMarkdownTheme.CodeHighlight` record. Assign your own colors -
`MudColor` converts implicitly from a hex string:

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

## Token slots

Every palette maps these eight slots:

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

## Supported languages

Highlighting is applied for the following code-fence languages (aliases in parentheses).
Any other language renders as plain (uncolored) code.

| Language | Fence identifiers |
|----------|-------------------|
| C#       | `csharp`, `cs`, `c#` |
| Go       | `go`, `golang` |
| Kotlin   | `kotlin`, `kt`, `kts` |
| Rust     | `rust`, `rs` |
| Razor    | `razor`, `cshtml`, `razor-cshtml` |

````markdown
```csharp
public record Point(int X, int Y);
```
````

## Migrating from `CodeBlockTheme`

**Before** - theme chosen per component or via the theme service:

```razor
<MudMarkdown Value="@_markdown"
             Styling="@(new MudMarkdownStyling { CodeBlock = { Theme = CodeBlockTheme.Monokai } })" />
```

```csharp
// or globally
themeService.SetCodeBlockTheme(CodeBlockTheme.DraculaBase16);
```

**After** - colors live on the app theme; the provider applies them:

```razor
<MudMarkdownThemeProvider Theme="_theme" @bind-IsDarkMode="_isDarkMode" />

<MudMarkdown Value="@_markdown" />
```

```csharp
private readonly MudTheme _theme = new()
{
    PaletteLight = new MudMarkdownPaletteLight { CodeHighlight = MudCodeHighlightThemes.Light.LightPlus },
    PaletteDark  = new MudMarkdownPaletteDark  { CodeHighlight = MudCodeHighlightThemes.Dark.Monokai  },
};
```

Benefits: a single source of truth for colors, automatic light/dark switching, and server-side rendering
(no client round-trip to a JS highlighter for the supported languages).

## Advanced: the CSS variables

For the supported palette, the provider writes these variables onto the theme's `:root` block; the bundled
stylesheet consumes them. You normally never touch these - set the palette instead - but they can be
overridden in your own CSS if needed:

```text
--mud-markdown-codehightlight-background
--mud-markdown-codehightlight-text
--mud-markdown-codehightlight-keyword
--mud-markdown-codehightlight-string
--mud-markdown-codehightlight-comment
--mud-markdown-codehightlight-function
--mud-markdown-codehightlight-type
--mud-markdown-codehightlight-number
```
