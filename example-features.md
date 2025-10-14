# Advanced GitHub Markdown Features

## 1. Task Lists

- [x] Completed item
- [ ] Pending item
- [ ] Subtask
  - [x] Nested task

## 2. Collapsible Sections

<details>
<summary>Click to expand</summary>

Hidden content, code, or images can go here.

```python
print("Revealed only when expanded")
```

</details>

## 3. Syntax Highlighting for Code Blocks

```kotlin
fun greet(name: String) = println("Hello, $name!")
```

## 4. Automatic URL Linking and Mentions

Plain URLs like https://github.com become links.
You can @mention users or link issues:
- @octocat
- #123
- user/repo#45

## 5. Tables with Alignment

| Key | Value | Description |
|:--- | ----:|:-----------:|
| A   |  123 | right aligned |
| B   |  456 | mixed formatting |

## 6. Images with Titles and Links

[![Sample kitten image](https://placekitten.com/300/150 "Kitten")](https://placekitten.com/)

## 7. Inline HTML (safe subset)

<div align="center">
  <em>Centered caption</em><br>
  <img src="https://placekitten.com/300/150" width="200" alt="Kitten">
</div>

## 8. Emoji Shortcodes

:+1: :sparkles: :tada: :rocket: :robot:

## 9. Code Diff Rendering

```diff
- old line
+ new line
```

## 10. Relative Links to Repo Files

See the [Home page](Home.md) or [Full feature demo](new-doc/full-feature-example.rst).

## 11. Alerts via Blockquotes

> **Note**
> GitHub renders blockquotes with nested formatting like this.

## 12. Tables of Contents (via HTML anchor IDs)

<a id="demo"></a>

[Go to Demo](#demo)

---

All these render directly in GitHub Wiki without any plugins or extensions.

