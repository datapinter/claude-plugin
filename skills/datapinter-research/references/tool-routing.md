# DataPinter tool routing

All 66 tools require OAuth and account access. Select tools only for the user's requested research. Marketplace availability is determined by the actual tool schema, not by directory country availability.

| Source | Available operations |
| --- | --- |
| Shopee | ShopeeSearchProduct, ShopeeCategoryProduct, ShopeeProductDetail, ShopeeProductVariant, ShopeeStoreSearch, ShopeeStoreInfo, ShopeeStoreProduct, ShopeeKeyword |
| TikTok Shop | TiktokSearchProduct, TiktokCategoryProduct, TiktokStoreSearch, TiktokStoreProduct |
| TikTok Shop web catalog | TiktokWebSearchProduct, TiktokWebCategoryProduct, TiktokWebStoreSearch, TiktokWebStoreProduct |
| Tokopedia | TokopediaSearchProduct, TokopediaCategoryProduct, TokopediaProductStatistics, TokopediaStoreSearch, TokopediaStoreProduct |
| Lazada | LazadaSearchProduct, LazadaCategoryProduct, LazadaStoreSearch, LazadaStoreProduct |
| Blibli | BlibliProduct (keyword search), BlibliCategory (category products), BlibliStoreSearch, BlibliStoreProducts |
| Temu | TemuSearchProduct, TemuCategoryList, TemuCategoryProduct, TemuDetailProduct, TemuStoreSearch, TemuStoreProduct |
| Amazon | AmazonSearchProduct, AmazonCategoryProduct |
| Alibaba | AlibabaSearchProduct, AlibabaCategoryProduct, AlibabaDetailProduct |
| 1688 | The1688SearchProduct, The1688CategoryProduct (top 20 ranking, one page), The1688DetailProduct, The1688StoreSearch, The1688StoreProduct |
| AliExpress | AliexpressSearchProduct, AliexpressCategoryProduct, AliexpressDetailProduct, AliexpressStoreProduct |
| Daraz | DarazSearchProduct, DarazCategoryProduct, DarazDetailProduct, DarazStoreSearch, DarazStoreProduct |
| Miravia (Spain) | MiraviaSearchProduct, MiraviaCategoryProduct, MiraviaDetailProduct, MiraviaStoreSearch, MiraviaStoreProduct |
| Shopee affiliates | ShopeeSearchAffiliates, ShopeeGetAffiliateBatchDetail, ShopeeGetAffiliateCommission |
| TikTok affiliates | TiktokSearchAffiliates, TiktokGetAffiliateCreatorProfile |
| Cross-market research | RadarSearchProduct, RadarCategoryProduct (Shopee, TikTok Shop and Lazada; preserve source warnings) |

Shopee country codes are uppercase. TikTok Shop and Lazada regions use the exact schema enum values. TikTok web tools have a separate country input. ShopeeKeyword, Amazon, Alibaba and Temu tools do not acquire a country selector merely because another tool has one.

Product, seller, affiliate and category identifiers are different. Preserve the values and types returned by the source. Shopee detail needs both itemId and shopId. TikTok Shop seller products need the numeric shopId as a string, not a handle. TiktokWebStoreProduct needs seller_id. Temu seller products use storeId; Tokopedia seller products use storeDomain; Blibli uses username. Reuse the same region/source when moving from discovery to detail.

To list a seller's products on the newer marketplaces:

- 1688: pass `winPortUrl` from The1688StoreSearch, or `supplierUrl` from The1688DetailProduct, as `shop`.
- AliExpress: there is no store search. Pass `marketplaceData.aliexpress.storeId` from AliexpressDetailProduct as `storeId`.
- Daraz and Miravia: pass a found store's `sampleItemId` to the matching detail tool, then use `marketplaceData.daraz.store.shopSlug` or `marketplaceData.miravia.store.shopSlug` as `shop`. Keep the same Daraz `region`.

Daraz regions are `pk`, `bd`, `lk` and `np` (default `pk`); Miravia covers Spain only and has no region input. Prices are in the marketplace currency: CNY on 1688, the requested currency on AliExpress (default USD), PKR, BDT, LKR or NPR on Daraz, and EUR on Miravia. When `fx` is present, the `*Idr` fields are conversions at that rate; cite the rate and its date when comparing in rupiah.

Search history and usage accounting are incidental service records; research tools do not change marketplace listings or send messages. No MCP account-management, export, purchase, checkout or outreach operation is exposed. Private contact fields and internal diagnostics are filtered by the MCP response boundary.
