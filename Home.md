# CarbonDB Rest API

> **Waning:** this is an ongoing work. You should not rely on this API for production purposes.

The CarbonDB rest API provides an access to the [CarbonDB](http://www.carbondb.org) data.

You can access all the API methods prefixing the following calls with http://www.carbondb.org. All the API calls must be postfixed with the version name (currently, only `latest` and `wip` are available).

For instance, if you want to get all the categories of the latest from CarbonDB, you would call `http://www.carbondb.org/categories/latest`.

All the API methods return JSON formatted data.

* [[Get the category tree|GET_categories]]
* [[Get a process group or a coefficient group|GET_group]]
* [[Get a single process or a single coefficient|GET_process_or_coefficient]]