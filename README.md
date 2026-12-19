<table>
  <tr>
    <td valign="middle">
      <img src="https://raw.githubusercontent.com/wispsy/parse-md/main/docs/assets/parse-md-avatar.png" width="75" alt="parse-md mark" />
    </td>
    <td valign="middle">
      <h1>parse-md</h1>
      <a href="https://github.com/wispsy/parse-md/blob/main/docs/native-toolchain.md"><img src="https://img.shields.io/badge/CI%20%F0%9F%8D%91-private-blue" alt="CI 🍑 | private" /></a>
      <a href="https://pypi.org/project/parse-md/"><img src="https://img.shields.io/pypi/v/parse-md" alt="pypi | version" /></a>
      <a href="#quickstart"><img src="https://img.shields.io/badge/python-3.14%2B-blue" alt="python | 3.14+" /></a>
    </td>
  </tr>
</table>

Bounded, source-preserving Markdown parsing and safe typed HTML rendering.
Python 3.14+, with no runtime dependencies. Extracted from prettynb;
see [provenance](https://github.com/wispsy/parse-md/blob/main/PROVENANCE.md).

## Quickstart

```sh
python -m pip install parse-md
```

In an existing [Evok](https://github.com/wispsy/evok) project:

```sh
ev add parse-md
ev install
```

```python
from parse_md import EXTENDED, RendererContext, parse, render

document = parse('# Heading\n\n**Hello**.\n')
assert document.to_markdown() == '# Heading\n\n**Hello**.\n'
assert '<strong>Hello</strong>' in document.to_html()

result = render('| A | B |\n| --- | --- |\n| one | two |\n', dialect=EXTENDED)
assert '<table>' in result.html
```

The default CommonMark profile preserves original slices, code-point source
spans and bounded parsing. The opt-in extended profile adds generic document
tables, tasks, footnotes, attributes, TOC, strike/highlight, wiki/image syntax and
diagram metadata. Unknown syntax remains literal source. HTML is escaped by
default; `RendererContext(trust='trusted')` explicitly permits raw HTML and is
not sanitization.

Application callbacks resolve wiki/image destinations, filter tags, decorate
links or render explicitly selected node types. The engine imports no notebook
models, graph, routes, templates, icons, HTTP client or filesystem state. The
caller owns its application policy and any callback-produced HTML.

See [the API contract](https://github.com/wispsy/parse-md/blob/main/docs/api.md) for immutable dialect identities, limits,
callbacks and extraction/adoption boundaries. Headless spreadsheet tables remain
separate values; any adapter is optional. Terminal layout belongs to escape-colors and HTML-tree processing to astree.

[Verification and release](https://github.com/wispsy/parse-md/blob/main/docs/native-toolchain.md).

The implementation retains its MIT notices. The complete 652-example CommonMark
0.31.2 fixture corpus retains its separate CC BY-SA 4.0 attribution in
[tests/fixtures/markdown/NOTICE.md](tests/fixtures/markdown/NOTICE.md).
