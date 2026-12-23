# Swedish Coordinate Conversions

Convert coordinates between WGS 84, SWEREF 99 (TM and the twelve local zones)
and RT 90, and see whether a point lies in Sweden and in which zones. A point
is typed in any of the usual notations, pasted as a link to a map, looked for
by the name of a place or by a street address, or clicked on the map. A whole
list is typed, pasted or opened from a file (CSV, Excel, GPX, KML, GeoJSON),
and saved as one of these.

**On the web:** <https://kvotab.se/proj.html>

This repository holds Swedish Coordinate Conversions on its own: the page
`proj.html` and its folder `proj/`, with the files of the site that they use,
at the same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/proj.html>. [proj/README.md](proj/README.md)
says more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
