# Options for URL designs for our endpoints.

***

## Approach 1:

At present, URLs for the endpoints have the state id in them. For example:

`/api/v1/**ka**/boundaries`

This approach was taken for the following reasons:

* Endpoint URLs are very clear and easy to read. The state you are querying is part of the URL. 
* From a ILP UI perspective, everything happens in the context of a state. i.e. UI for Odisha or Karnataka etc.. Similarly, data entry will also happen on a state basis. 
* It suits ILP's needs

### Open Questions:

How do we allow people to query info at an India level without specifying state? One way is to do something like:

`/api/v1/india/boundaries`

There will be some amount of code changes to accomodate this. But it is do-able at this point.

***

## Approach 2:

Another way to look at the data is to always assume India-level info and filter per state if needed.

The URLs will look like:
`/api/v1/boundaries?state=ka`

Pass the state as a filter via query param. If no state is passed in, we get India level information. 

Code-wise, this approach is also clean. If no query param is passed in, we don't do any filtering at all and return ALL the data we have. If a param is passed, we filter per state.

***
### Comments:

Subha: Okay with either approach. I am a bit partial towards Approach 1 because the URLs are so neat. But Approach 2 also is quite readable once we look at the query params.