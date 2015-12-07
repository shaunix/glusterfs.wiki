GlusterFS 4.0 Release Planning
------------------------------

Tentative Dates:

Feature proposal for GlusterFS 4.0
----------------------------------

This list has been seeded with features from <http://goo.gl/QyjfxM> which provides some rationale and context. Feel free to add more. Some of the individual feature pages are still incomplete, but should be completed before voting on the final 4.0 feature set.

### Node Scaling Features

-   [Features/thousand-node-glusterd](Features/thousand-node-glusterd "wikilink")
     Glusterd changes for higher scale.

<!-- -->

-   [Features/dht-scalability](Features/dht-scalability "wikilink")
     a.k.a. DHT2

<!-- -->

-   [Features/sharding-xlator](Features/sharding-xlator "wikilink")
     Replacement for striping.

<!-- -->

-   [Features/caching](Features/caching "wikilink")
     Client-side caching, with coherency support.

### Technology Scaling Features

-   [Features/data-classification](Features/data-classification "wikilink")
     Tiering, compliance, and more.

<!-- -->

-   [Features/SplitNetwork](Features/SplitNetwork "wikilink")
     Support for public/private (or other multiple) networks.

<!-- -->

-   [Features/new-style-replication](Features/new-style-replication "wikilink")
     Log-based, chain replication.

<!-- -->

-   [Features/better-brick-mgmt](Features/better-brick-mgmt "wikilink")
     Flexible resource allocation + daemon infrastructure to handle (many) more bricks

<!-- -->

-   [Features/compression-dedup](Features/compression-dedup "wikilink")
     Compression and/or deduplication

### Small File Performance Features

-   [Features/composite-operations](Features/composite-operations "wikilink")
     Reducing round trips by wrapping multiple ops in one message.

<!-- -->

-   [Features/stat-xattr-cache](Features/stat-xattr-cache "wikilink")
     Caching stat/xattr information in (user-space) server memory.

### Technical Debt Reduction

-   [Features/code-generation](Features/code-generation "wikilink")
     Code generation

<!-- -->

-   [Features/volgen-rewrite](Features/volgen-rewrite "wikilink")
     Technical-debt reduction

### Other Features

-   [Features/rest-api](Features/rest-api "wikilink")
     Fully generic API sufficient to support all CLI operations.

<!-- -->

-   [Features/mgmt-plugins](Features/mgmt-plugins "wikilink")
     No more patching glusterd for every new feature.

<!-- -->

-   [Features/perf-monitoring](Features/perf-monitoring "wikilink")
     Always-on performance monitoring and hotspot identification.

Proposing New Features
----------------------

New features should follow the template proposed here:

`* `[`New` `Feature` `Template`](Feature_Template "wikilink")

Use the template to create a new feature page, and then link to it from the "Feature Proposals" section above - or from [Features](Features "wikilink")

Release Criterion
-----------------

-   TBD

