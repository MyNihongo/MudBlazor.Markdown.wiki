# SourceType and Value
The type of source for the markdown content. Based on this parameter the value of `Value` will be treated differently.

Available values:
- RawValue: raw markdown as a string (default).
- File: path to a file that contains markdown.
- Url: HTTP URL that points to markdown.

### RawValue
```razor
<MudMarkdown
	Value="**bold value** and `code value`."
/>
```
or explicitly:
```razor
<MudMarkdown
	Value="**bold value** and `code value`."
	SourceType="MarkdownSourceType.RawValue"
/>
```

![image](https://github.com/user-attachments/assets/5d066ef5-1433-482f-a75b-bf125675ca75)

### File
```razor
<MudMarkdown
	Value="/path/to/my/markdown.md"
	SourceType="MarkdownSourceType.File"
/>
```

Content of the file is:
```txt
#### Things to do in Japan:
- Go to Kawaguchi-ko
- Climb Aka-dake
- Visit Dogo-onsen
```

![image](https://github.com/user-attachments/assets/7cfec3dc-e1b8-441d-99c5-2cd5083be241)

### Url
```razor
<MudMarkdown
	Value="https://raw.githubusercontent.com/MyNihongo/MudBlazor.Markdown/refs/heads/main/README.md"
	SourceType="MarkdownSourceType.Url"
/>
```

![image](https://github.com/user-attachments/assets/6cbe9c76-b3a3-45ed-86ad-578d0edfc5b7)
