![[Pasted image 20260118161836.png]]

k = small positive constant
Notebook ::
https://colab.research.google.com/drive/1uQyC2DOi_pdHTiAXmpFYiuLRhLKZ7NRx?usp=sharing

![[Pasted image 20260118162242.png]]
```ALGORITHM ReciprocalRankFusion(result_lists, k)
    // result_lists: A collection of ranked lists (e.g., [List_BM25, List_Vector])
    // k: A constant (smoothing factor, usually 60)
    
    INITIALIZE rrf_score_map as an empty Dictionary/Hashmap
    
    FOR EACH result_list IN result_lists:
        FOR EACH doc_id AT position rank IN result_list:
            // Normalize rank to start at 1 if index starts at 0
            current_rank = rank + 1
            
            // Calculate the reciprocal score
            reciprocal_score = 1.0 / (k + current_rank)
            
            // Update the global map
            IF doc_id EXISTS IN rrf_score_map:
                rrf_score_map[doc_id] = rrf_score_map[doc_id] + reciprocal_score
            ELSE:
                rrf_score_map[doc_id] = reciprocal_score
            END IF
        END FOR
    END FOR
    
    // Create final ranking by sorting scores
    ranked_results = SORT rrf_score_map BY score DESCENDING
    
    RETURN ranked_results
END ALGORITHM
