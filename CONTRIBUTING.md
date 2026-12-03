# Contributing

Thank you for helping to keep this list useful.

## Adding a tool

Open a pull request that adds one line to the right section of `README.md`:

```
- [Name](link to the repository) - <img src="assets/icons/python.svg" alt="Python" height="16"> What it does, in one sentence. Licence. <img src="assets/marks/tests.svg" alt="tests" height="16"> <img src="assets/marks/released.svg" alt="released" height="16">
```

The icon shows the main language. Icons are in `assets/icons` (from [Devicon](https://github.com/devicons/devicon), MIT); add one there if your language is missing.

A tool belongs here when it:

- is open source, with a licence in its repository
- has been updated in the last 18 months: a push to any branch counts, as shown by the repository's last push date
- is useful for mineral exploration: geophysics, geology, drilling, geochemistry, geostatistics, remote sensing, prospectivity or the data behind them

If the tool has a page on [XploraHub](https://xplorahub.com/directory/organisations), add it after the licence, the same way for every entry:

```
- [Name](link to the repository) - <img src="assets/icons/python.svg" alt="Python" height="16"> What it does. Licence. <img src="assets/marks/tests.svg" alt="tests" height="16"> <img src="assets/marks/released.svg" alt="released" height="16"> [XploraHub page](link to the page).
```

Add new tools at the end of their section. If a tool fits no section, say so in the pull request and we will find it a place.

## Marks

After the licence, add each mark the repository shows, in this order:

- <img src="assets/marks/tests.svg" alt="tests" height="16">: it has automated tests.
- <img src="assets/marks/validated.svg" alt="validated" height="16">: its tests or documentation compare its results with a known answer, such as an analytical solution, independent software or a published benchmark. A paper describing the method does not count on its own. Link the evidence in the pull request.
- <img src="assets/marks/released.svg" alt="released" height="16">: it has a numbered version, as a release or tag, or as a package on PyPI, conda-forge, CRAN or similar.
- <img src="assets/marks/1-year.svg" alt="1 year+" height="16">: its first commit is more than a year old.

Marks are checked when an entry is added. To add or correct one later, open a pull request with a link to the evidence.

## Fixing or removing an entry

Pull requests that fix a broken link, a moved repository or a wrong licence are always welcome. If a tool has not been updated in 18 months, open a pull request to move it to [No longer maintained](README.md#no-longer-maintained), or to remove it if it no longer works or is no longer useful. Move the line unchanged into the drop-down named after its section (add the drop-down if it is not there yet), and end it with `Last updated YYYY.`

When an archived tool is updated again, move it back to the end of its section and take off `Last updated YYYY.`

## Conduct

By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md).
