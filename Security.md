# Security model

The web application has to have writable access to the data as certain [RESTful APIs](https://github.com/oracle/opengrok/wiki/Web-services-(RESTful-API)) that need to be able modify the data such as configuration, index data etc. It does not have to have writable access to the source data, though.

# Securing a deployment

For security conscious setup, it is desirable to enable HTTPS handling in the application server. The indexer needs to be able to send RESTful API requests to the web application during indexing. These requests generally need to have the appropriate authentication Bearer token set in the HTTP headers (see https://github.com/oracle/opengrok/wiki/Webapp-configuration#configuration-tunables).

Also see https://github.com/oracle/opengrok/wiki/Authorization

# Reporting vulnerabilities

If you believe you have found a security vulnerability, please submit a report to secalert_us@oracle.com preferably with a proof of concept. Please refer to [Reporting Vulnerabilities](https://www.oracle.com/corporate/security-practices/assurance/vulnerability/reporting.html) for additional information including our public encryption key for secure email. We ask that you do not contact project contributors directly or through other channels about a report.
