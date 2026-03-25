

chunk mode

document mode 

FUSION STRATERGY PARAMS

| Parameter         | Description                                                                                                                                                                                                                                                                                                       |
| :---------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `INTERSECT`       | Returns only the rows that are common to both text search results and vector search results.<br><br>Score condition: `text_score > 0 AND vector_score > 0`                                                                                                                                                        |
| `UNION` (default) | Combines all distinct rows from both text search results and vector search results.<br><br>Score condition: `text_score > 0 OR vector_score > 0`                                                                                                                                                                  |
| `TEXT_ONLY`       | Returns all distinct rows from text search results plus the ones that are common to both text search results and vector search results. Thus, the fused results contain the text search results that appear in text search, including those that appear in both.<br><br>Score condition: `text_score > 0`         |
| `VECTOR_ONLY`     | Returns all distinct rows from vector search results plus the ones that are common to both text search results and vector search results. Thus, the fused results contain the vector search results that appear in vector search, including those that appear in both.<br><br>Score condition: `vector_score > 0` |
| `MINUS_TEXT`      | Returns all distinct rows from vector search results minus the ones that are common to both text search results and vector search results. Thus, the fused results contain the vector search results that appear in vector search, excluding those that appear in both.<br><br>Score condition: `text_score = 0`  |
| `MINUS_VECTOR`    | Returns all distinct rows from text search results minus the ones that are common to both text search results and vector search results. Thus, the fused results contain the text search results that appear in text search, excluding those that appear in both.<br><br>Score condition: `vector_score = 0`      |
| `RERANK`          | Returns all distinct rows from text search ordered by the aggregated vector score of their respective vectors.<br><br>There is no score condition for this field since the text search is followed by the use of the aggregated document vector scores.                                                           |

SEARCH SCORER

- `RSF` (default) to use the Relative Score Fusion (RSF) algorithm
-  `RRF` to use the Reciprocal Rank Fusion (RRF) algorithm
- `WRRF` to use the Weighted Reciprocal Rank Fusion (WRRF) algorithm


| Parameter            | Description                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DOCUMENT` (default) | Returns document-level results. In document mode, the result of your search is a list of document IDs from the base table corresponding to the list of best documents identified.                                                                                                                                                                                                              |
| `CHUNK`              | Returns chunk-level results. In chunk mode, the result of your search is a list of chunk identifiers and associated document IDs from the base table corresponding to the list of best chunks identified, regardless of whether the chunks come from the same document or different documents.<br><br>The content from these chunk texts can be used as input for LLMs to formulate responses. |


AGGREGATOR PARAMS

|Parameter|Description|
|:--|:--|
|`MAX` (default)|Standard database aggregate function that selects the top chunk score as the result score.|
|`AVG`|Standard database aggregate function that sums the chunk scores and divides by the count.|
|`MEDIAN`|Standard database aggregate function that computes the middle value or an interpolated value of the sorted scores.|
|`BONUSMAX`|This function combines the maximum chunk score with the remainder multiplied by the average score of the other top scores.|
|`WINAVG`|This function computes the maximum average of the rolling window (of size `windowSize`) of chunk scores.|
|`ADJBOOST`|This function computes the average "boosted" chunk score. The chunk scores are boosted with the `BOOSTFACTOR` multiplied by average score of the surrounding chunk's scores (if they exist).|
|`MAXAVGMED`|This function computes a weighted sum of the `MAX`, `AVGN`, and `MEDN` values.|
https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/search.html#GUID-A386BDB0-35D0-41E1-8F41-49AEBEC13BFC

