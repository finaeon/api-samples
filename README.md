# Finaeon API Scripts

Documentation and example scripts for the [Finaeon API](https://api.finaeon.com), which provides historical price data, series metadata, and fundamentals for stocks, commodities, and other financial series.

## v2 (current)

The current API. Replaces the login/token flow with API key authentication — send your key in the `X-Api-Key` header on every request. Endpoints live under the `/v2/` prefix. No v2 legacy `.ashx` endpoints have been released; v2 request parameters are otherwise the same as v1 (minus the `token` field), and response shapes are documented in the [v2 README](v2/README.md).

| Authentication | Endpoints |
|---|---|
| API key via `X-Api-Key` header (managed in the Self-Service Portal) | `/v2/search`, `/v2/searchbycikcodes`, `/v2/series`, `/v2/fundamentals` |

The [v2](v2) folder contains the full v2 API documentation.

## Trial access

Trial users have access to the full history of all US stocks from 1/1/2019 to current, and full access to these stock series:

> CVX, AXP, DIS, PG, CAT, HD, MCD, WMT, IBM, JNJ, MRK, MMM, BA, KO, HON, VZ, SHW, JPM, AAPL, NKE, TRV, MSFT, AMGN, CSCO, UNH, GS, AMZN, NVDA, CRM, V

Fundamentals data and pre-2019 stock history require an upgraded subscription — contact [sales@finaeon.com](mailto:sales@finaeon.com).

## v1 (obsolete)

> **Obsolete:** v1 is no longer the recommended API. Use v2 for new integrations. v1 documentation is retained here for existing users and maintenance only.

The original API uses `/login` with a username and password, then passes a bearer token in the body of every subsequent call. v1 also includes the legacy `GET` endpoints (`/api/api.ashx`, `/api/bulk.ashx`, `/api/fundamentals.ashx`, `/api/search.ashx`) that authenticate with query-string credentials and return CSV/Excel files.

See the [v1 documentation](v1/README.md). The [v1](v1) folder also contains example clients:

- [v1/python](v1/python) — Python script, Jupyter notebook, and API guide
- [v1/R](v1/R) — R script and API guide

## Resources

- [Terms of Service](https://finaeonpolicies.blob.core.windows.net/legal/Terms.pdf)
