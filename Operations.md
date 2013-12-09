## Time

Returns current UTC time on the server. All requests must include request time in the signature, and the request time must be +/- 2 minutes within the server time.

Path: `__api/v2/time`

Returns server time in UTC formatted as an ISO8601 string without the "Z" in the end. (For example: `2013-12-01T15:12:20`).

## Statistics

### Basic stats

Returns basic community statistics with count of members, count of contributions including all messages, library resources, and events (excluding any message attachments), community age in days, date of the first contribution, and the date of the last contribution. Countries refers to the number of countries the community members are representing - if some of the members did not provide the country in their profile, the number will be offset by one, representing the 'Other' country.

Path `__api/v2/stats/basic`

#### Example

    {
        "DisplayName": "Community1",
        "Uri": "/community1",
        "Age": "540",
        "Members": "1369",
        "Contributions": "365",
        "Contributors": "89",
        "Countries": "81",
        "FirstContribution": "2012-06-14T16:26:47.023Z",
        "LastContribution": "2013-11-26T10:51:55.15Z" 
    }