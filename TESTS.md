# Test evidence

Verified locally over stdio on 2026-11-30 with the official
Python MCP SDK (mcp 1.x), Python 3.12. Unit tests:
`python3 -m unittest discover -s tests -v`: 10 tests, 9
passing, 1 live check skipped (it runs only when
FILINGS_API_KEY is set). The live session below exercised
all four tools end to end over stdio with a throwaway free
key, issued through POST /v1/keys on the live API and used
only in the test shell environment. It is not written in
this repository.

## Tool list (stdio, tools/list)

```
TOOLS: ['newest_businesses', 'businesses_by_category', 'businesses_by_need', 'state_count']
```

## No key set (stdio, tools/call)

The server boots and lists tools with no key. A call to
`newest_businesses` then returns, in full:

```json
{
 "error": "missing_api_key",
 "detail": "A filings API key is needed for this call. Set the FILINGS_API_KEY environment variable (stdio) or send the X-API-Key header (streamable-http). Free keys are self serve at https://la-new-business-filings-api.onrender.com: POST /v1/keys with your email and the key is issued at once."
}
```

## Real calls (stdio, tools/call, throwaway free key)

`state_count` with no arguments returned:

```json
{
 "state": "IA",
 "state_name": "Iowa",
 "count": 351617,
 "days": "all"
}
```

That total matches the API's own `/v1/regions` and
`/v1/categories` answers for Iowa exactly.

`newest_businesses` with days 90 and limit 5 returned count
3,093, age_reference_date 2027-01-01, and
5 row(s), newest first. The first row: SUDOL & AUSENHUS CPAS, LLP,
ALGONA, filed 2027-01-01,
charter number 891254. The trimmed
page is the worked example in README.md.

`businesses_by_category` with category
"real-estate-and-property" and limit 3 returned count
25,122, which matches the API's
`/v1/categories` total for that industry in Iowa exactly.

`businesses_by_need` with need "needs-bookkeeping" and limit 3
returned count 267,811, which matches
the API's `/v1/categories` total for that segment in Iowa
exactly.

## Transport note (measured, not guessed)

The client in mcp_server.py is built on http.client with
clean request headers, the same approach as the other
Second Desk wrapper servers: urllib's default headers make
the hosted API's proxy drop long responses. The filtered
queries this server runs answered in seconds throughout
testing. The client retries once on a 502 or a dropped
connection.
