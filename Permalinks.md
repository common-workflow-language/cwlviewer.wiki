* Permalink (for this page!): https://w3id.org/cwl/view

## Permalink URI scheme

The CWL permalink URI scheme is composed like this:

    https://w3id.org/cwl/view/{scheme}/{commit}/{path}{?part=fragment}

* `https://w3id.org/cwl/view/` fixed prefix at permalink service https://w3id.org/ (`/cwl` is our namespace)
* `{scheme}` - source code management protocol, currently only `git` supported:
  * `{commit}` - full git commit sha1 id (no branches or short commits allowed)
  * `{path}` - relative path to `.cwl` file within a checkout of that git commit
  * `{?part=fragment}` - an optional fragment within packed workflows, e.g. `id="main"` within the file is `?part=main` in the permalink

Any `git` permalinks are resolved using https://view.commonwl.org/git which  - if it knows about that particular git commit - will content-negotiate to provide various representations. Anyone can mint these permalinks for `.cwl` files for a given commit in any public or private git repository, given no uncommitted files or git submodules. 

## Example

Example:

  * https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?part=main
    
..which correspond to:
* https://view.commonwl.org/workflows/github.com/common-workflow-language/workflows/blob/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl%23main
* https://cdn.rawgit.com/common-workflow-language/workflows/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl
* https://raw.githubusercontent.com/common-workflow-language/workflows/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl 

## Content negotiation

If git commit behind the permalink is recognized by the public CWL Viewer, then resolving it can perform [content negotiation](https://en.wikipedia.org/wiki/Content_negotiation) to various media types, either by using the [HTTP `Accept` header](https://tools.ietf.org/html/rfc7231#section-5.3.2), or by adding a `?format=` parameter to the URL (e.g. to force a particular representation for browsers).

Note that some of these may perform HTTP redirects, so use `curl -L` or equivalent.

| `Accept: ` mediatype | `?format=` | Description | 
| ---------- | ---------- | ----------- |
| `text/html`| [`html`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=html)| Redirects to Browser view on workflow |
| `application/json` | [`json`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=json) (but see [#166](https://github.com/common-workflow-language/cwlviewer/issues/166)) | [JSON](http://json.org/) according to the [CWL Viewer API](https://view.commonwl.org/apidocs) |
| `text/turtle` | [`turtle`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=turtle) |  RDF [Turtle format](https://www.w3.org/TR/turtle/) as from `cwltool --print-rdf` | 
| `application/ld+json` | [`jsonld`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=jsonld) | RDF [JSON-LD format](https://json-ld.org/) |
| `application/rdf+xml` | `rdfxml` | [RDF/XML](https://www.w3.org/TR/rdf-syntax-grammar/) (not recommended) |
| `image/svg+xml` | [`svg`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=svg) | Workflow diagram in vector-based [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) format (recommended) |
| `image/png` | [`png`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=png) | Workflow diagram in bitmap PNG format |
| `application/vnd.wf4ever.robundle+zip` | [`ro`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=ro) | [Research Object Bundle](https://w3id.org/bundle/) containing workflow, visualizations, manifest and annotations |
| `application/zip` | [`zip`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=zip) | (same as above) | 
| `text/x-yaml` | [`yaml`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=yaml) | Redirect to [yaml](http://www.yaml.org/) view of the underlying CWL file |
| `application/octet-stream` | [`raw`](https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=raw) | (same as above) |

For example, using `curl` to request RDF in [Turtle format](https://www.w3.org/TR/turtle/):

```
curl -L -H "Accept: text/turtle" https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl
```

Or to download the image representation to the file `workflow.svg`:

```
curl -o workflow.svg -L -H "Accept: image/svg+xml" https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl
```

### Raw 

If you use `curl` or `wget` without any content negotiation, the server will default to the `application/octet-stream` redirect to the raw YAML file in [CWL format](https://w3id.org/cwl/). If you are accessing the permalink with a browser it should redirect to the `text/html` view unless you force it with `?format=`, e.g. https://w3id.org/cwl/view/git/933bf2a1a1cce32d88f88f136275535da9df0954/workflows/hello/hello.cwl?format=raw

In theory `?format=raw` should work for any file in that git repository. (but see [#167](https://github.com/common-workflow-language/cwlviewer/issues/167))

Note that the raw redirects only works for repositories hosted at https://github.com/ or https://gitlab.com/

### Packed workflows

For packed workflows (cwl files with more than one `Workflow`) it is needed to use the parameter `?part=fragment` where `fragment` correspond to the `#fragment` identifier as traditionally exposed in `--print-rdf` and when running with `cwltool`.

Note that this means there is a mismatch between the URIs returned by the RDF representations (which use `#fragment` without `?part`) and the access URIs.

For packed workflows the CWL Viewer is unable to resolve permalinks with `?part` except for `?format=raw`.

## References

* https://github.com/common-workflow-language/cwlviewer/issues/146
* https://github.com/common-workflow-language/cwlviewer/pull/158
* https://w3id.org/
* http://www.w3.org/TR/cooluris/
* https://doi.org/10.1371/journal.pbio.2001414