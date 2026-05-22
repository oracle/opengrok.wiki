# Security model

The web application has to have writable access to the data as it employs RESTful APIs that need to be able modify the data such as configuration, index data etc. It does not have to have writable access to the source data, though.

# Securing a deployment

For security conscious setup, it is desirable to enable HTTPS handling in the application server. The indexer needs to be able to send RESTful API requests to the web application during indexing. These requests generally need to have the appropriate authentication Bearer token set in the HTTP headers (see https://github.com/oracle/opengrok/wiki/Webapp-configuration#configuration-tunables).

Also see https://github.com/oracle/opengrok/wiki/Authorization

# Reporting vulnerabilities

If you find what you think is a security problem, report it via email to one of the core contributors.