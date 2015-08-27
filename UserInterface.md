**TOC**


# CumulusRDF Web GUI

CumulusRDF has its own Web GUI at

```
http://localhost:8080/cumulus/
```

## System Information

![https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_info.png](https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_info.png)

![https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_info_schema.png](https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_info_schema.png)

## Query GUI

![https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_query.png](https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_query.png)

## Upload GUI

![https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_upload.png](https://cumulusrdf.googlecode.com/svn/wiki/screens/cumulusRDF_v1.0.1_GUI_upload.png)

# 3rd Party GUIs

CumulusRDF features a SPARQL 1.1 endpoint under the URL

```
http://localhost:8080/cumulus/sparql
```

see also the [Webapps](Webapps.md) page. Thus, one may use the following GUIs in order to access and modify data stored in CumulusRDF:

## Sesame Workbench

[Sesame](http://openrdf.org/) offers a [Workbench](http://openrdf.callimachus.net/sesame/2.7/docs/users.docbook?view#section-sesame-server-installation) for accessing and modifying Sesame RDF stores. This may be used as a GUI for CumulusRDF.

  1. **Installation** Please see [Sesame documentation](http://openrdf.callimachus.net/sesame/2.7/docs/users.docbook?view#section-sesame-server-installation).
  1. **New Repository** Add your CumulusRDF store as a new **SPARQL repository** in your running Sesame Workbench. **Update as well as query endpoint** are:
```
http://localhost:8080/cumulus/sparql
```
  1. **Query and Update** As CumulusRDF support SPARQL1.1 you may update (see [SPARQL documentation](http://www.w3.org/TR/sparql11-overview/)) your data as well as issue queries.

## Yas Gui

[YasGui](http://laurensrietveld.nl/yasgui/) offers a nice GUI over a (or multiple) SPARQL endpoints. This may be used as a **query-only** GUI for your CumulusRDF endpoint.