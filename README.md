[![Build Status](https://github.com/DSpace/dspace-angular/workflows/Build/badge.svg?branch=main)](https://github.com/DSpace/dspace-angular/actions?query=workflow%3ABuild)

# DSpace Angular — Nepal Open University Thesis Repository (frontend)

This is a customized fork of [dspace-angular](https://github.com/DSpace/dspace-angular) 9.2, the
Angular user interface for the **Nepal Open University Thesis Repository**. It is paired with a
matching [backend fork](https://github.com/Supriya090/nou-dspace-backend).

**If you are deploying, upgrading, or troubleshooting this repository, start with the backend
repo's [HANDOVER.md](https://github.com/Supriya090/nou-dspace-backend/blob/local-customizations/HANDOVER.md).**
It covers deploying both repos together, the config values you must change before anything works,
and warnings you need to know about — including two that concern this repo directly: the
hand-patched, view-only PDF viewer, and the fact that view-only is a UI restriction, not real access
control.

## What was customized

All customizations live on the `local-customizations` branch (this is the branch you want, not
`main`), on top of the unmodified `dspace-9.2` tag. In short: NOU branding (logo, colors, homepage
text), a vendored copy of the pdf.js viewer patched to open bitstreams in a view-only mode instead
of linking to a download, and some page-text relabeling. See [CUSTOMIZATIONS.md](CUSTOMIZATIONS.md)
for the full file-by-file list — required reading before upgrading to a newer DSpace version, since
every one of those files will need its customization re-applied by hand against the new release.

## Upstream DSpace documentation

For general DSpace/Angular questions not specific to this deployment — how the frontend framework
works, configuration reference, contributing — the upstream project's resources still apply:

* [DSpace Documentation Wiki](https://wiki.lyrasis.org/display/DSDOC/)
* [Upstream dspace-angular repository](https://github.com/DSpace/dspace-angular)
* [Configuration reference](docs/Configuration.md)

## License

DSpace source code is freely available under a standard [BSD 3-Clause license](https://opensource.org/licenses/BSD-3-Clause).
The full license is available in the [LICENSE](LICENSE) file or online at http://www.dspace.org/license/
