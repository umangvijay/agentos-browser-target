# AgentOS browser test fixture

A minimal static HTML page for checking browser interactions against predictable content. The [page](index.html) contains a heading with ID `h` and a text input with ID `f`, name `field` and initial value `seed`.

## Check it locally

Open `index.html` directly or serve the repository root with Python 3.

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Visit [the local page](http://127.0.0.1:8080/), locate the **Controlled** heading and replace the input value. Open the page in a fresh tab to check its initial state. The fixture contains no application backend, login or persistence layer.
