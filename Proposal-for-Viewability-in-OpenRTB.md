# Background

Per IAB, a viewable impression requires ["a minimum of 50 percent of pixels in view for a minimum of 1 second"](http://www.iab.net/iablog/2014/03/viewability-has-arrived-what-you-need-to-know-to-see-through-this-sea-change.html).

Currently OpenRTB standard doesn’t explicitly address ad viewability. 

# Viewability at Bidding Time

At the time of bid request, it's unknown if impression will be in view after a second, so there are the following options:

1. Provide historic viewability of the placement. Some exchanges already track this and certain 3d party platforms that perform viewability measurements provide an API to such data. Proposal: add a field in bid request that will provide the historic viewability.
2. Pass "initial viewability", i.e. if the placement at the time of bid request has a minimum of 50 percent of pixels in view. OpenRTB section 5.4 already describes “Ad Position” (esp. “Above the Fold”, “Below the Fold”), but neither OpenRTB standard nor QAG defines what it means exactly (there is no "50% pixels" criteria). Proposal: a "50% pixels" criteria should be added to these definitions. 

# Actual Viewability (Post-Bid)

Actual viewability can be measured the following ways:

1. Without IFRAMEs: by using JavaScript (can be implemented in ad markup)
2. With IFRAMEs: by implementing [IAB SafeFrame](http://www.iab.net/safeframe) (requires exchange and publishers to support it) or by using 3d parties, who employ various browser tricks to understand if IFRAME is visible (can be implemented in ad markup)
3. In apps: can't be obtained directly(?), so the app must explicitly report it

In all cases, the proposal is to:

1. Add a flag in Bid Request that tells if exchange supports viewability tracking on this bid
2. Add pixels in Bid Response that will be explicitly called by the exchange when impression comes into view

# Summary of Proposed Changes 

Comparing to OpenRTB 2.3:

1. New request **imp.hviewability**; integer; default -1; Historic viewability of the placement, value in % between 0 and 100, -1 reserved for "unknown"
2. New request field **imp.viewtrack**; integer; default 0; 1 = exchange supports viewability tracking on this bid, 0 = otherwise
2. Changes to **banner.pos** and **video.pos**: extend definitions of above fold or below fold to mean "50% or more" for above fold and "less than 50%" for below fold. Also **imp.native** currently doesn't have this field, so its worth promoting **pos** from **banner** / **video** to **imp** level.
3. New response field **bid.viewtrack[]**; array of strings; Array of viewability tracking URLs, expected to return a 1x1 image or 204 response. These URLs are called by exchange once impression becomes viewable (as per IAB definition).

## Examples

### Request

```
{
    "id": "48a6666792dc1ebfb68f8fb16aaa7bb5e6f0cccf",
    "at": 2,
    "tmax": 120,
    "imp": [
        {
            "id": "1",
            "tagid": "30174",
            "hviewability": 87,
            "viewtrack": 1,
            "banner": {
                "w": 300,
                "h": 250,
                "pos": 1,
                "battr": [],
                "topframe": 1
            }
        }
    ],
    "site": {
        "id": "12345",
        "name": "Example Site",
        "domain": "example.com",
        "cat": [
            "IAB1-1",
            "IAB1-3"
        ],
        "page": "http://www.example.com/foo?bar=1",
        "publisher": {
            "id": "67890"
        }
    },
    "device": {
        "ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_7_5) AppleWebKit/537.4 (KHTML, like Gecko) Chrome/22.0.1229.94 Safari/537.4",
        "ip": "192.168.1.10",
        "geo": {
            "country": "NLD",
            "region": "NB",
            "type": 2
        },
        "language": "en",
        "js": 1,
        "devicetype": 2
    },
    "user": {
        "id": "fe845197532eb8b02a11a1576b12e7957ab7d26f",
        "buyeruid": "2761F376-7D7A-472A-8392-0735FF36F74C"
    }
}
```

### Response

```
{
    "id": "48a6666792dc1ebfb68f8fb16aaa7bb5e6f0cccf",
    "seatbid": [
        {
            "seat": "731",
            "bid": [
                {
                    "price": 2.250013,
                    "adm": "<script type='javascript' src='http://example.com/dsp/creative?id=12345678&auction=${AUCTION_ID}&price=${AUCTION_PRICE}'></script>",
                    "adomain": [
                        "highbidder.com"
                    ],
                    "crid": "12345678",
                    "dealid": "XYZ-123-456",
                    "id": "1",
                    "impid": "1",
                    "viewtrack": [
                        "http://www.example.com/pixel1/inview",
                        "http://www.example.com/pixel2/inview"
                    ]
                }
            ]
        }
    ]
}
```

# Alternatives

## Summary

* move hviewability and viewtrack into a sub-object of imp
* change score from a % to a float
* added a vendor representing top-level domain of the organization responsible for scoring

## Request

```
{
    "id": "48a6666792dc1ebfb68f8fb16aaa7bb5e6f0cccf",
    "at": 2,
    "tmax": 120,
    "imp": [
        {
            "id": "1",
            "tagid": "30174",
            "viewability": {
                "score": 0.87,
                "vendor": "integralads.com",
                "track": 1
            },
            "banner": {
                "w": 300,
                "h": 250,
                "pos": 1,
                "battr": [],
                "topframe": 1
            }
        }
    ],
    "site": {
        "id": "12345",
        "name": "Example Site",
        "domain": "example.com",
        "cat": [
            "IAB1-1",
            "IAB1-3"
        ],
        "page": "http://www.example.com/foo?bar=1",
        "publisher": {
            "id": "67890"
        }
    },
    "device": {
        "ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_7_5) AppleWebKit/537.4 (KHTML, like Gecko) Chrome/22.0.1229.94 Safari/537.4",
        "ip": "192.168.1.10",
        "geo": {
            "country": "NLD",
            "region": "NB",
            "type": 2
        },
        "language": "en",
        "js": 1,
        "devicetype": 2
    },
    "user": {
        "id": "fe845197532eb8b02a11a1576b12e7957ab7d26f",
        "buyeruid": "2761F376-7D7A-472A-8392-0735FF36F74C"
    }
}
```

# Trust and Fraud

Subject of trust and fraud is outside of scope of this document. DSPs should take additional steps to validate  correct use of initial viewability and correct reporting of actual viewability (e.g., doing spot checks or using a 3d party).