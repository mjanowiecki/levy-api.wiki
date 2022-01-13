1. Post new taxonomy terms and record identifiers.
    - data: `taxonomyTermsToCreate.csv`
    - script: [`postTaxonomyTerms.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postTaxonomyTerms.py)
    - results: `logOfTaxonomyTermsAdded.csv`
2. Post new **levy_collection_names** and record identifiers.
    - data: `levy_collection_namesToCreate.csv`
    - script: [`postNode_levy_collection_names.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postNode_levy_collection_names.py)
    - results: `logOfLevyCollectionNamesAdded.csv`
3. Create spreadsheet for **collection_name** paragraphs for each `field_people` field, using **levy_collection_names** and **creator_r** identifiers.
    - data: `matched_CollectionNames.csv`, `logOfLevyCollectionNamesAdded.csv`
    - script: 
    - results: `paragraph_levy_collection_namesToAdd.csv`
4. Post new **collection_name** paragraphs and record identifiers.
    - data: `paragraph_levy_collection_namesToAdd.csv`
    - script: [`postParagraph_collection_name.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postParagraph_collection_name.py)
    - results: `logofLevyParagraphCollectionName.csv`
5. Post new image files to Drupal site and create associated **collection_item_images** paragraphs and record identifiers.
    - data: spreadsheet with image file locations and fileIdentifiers
    - script: [`postFilesAndParagraph_collection_item_images.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postFilesAndParagraph_collection_item_images.py.py)
    - results: `logofParagraphCollectionItemImages.csv`
6. Post new pdf files to Drupal site and record identifiers.
    - data: spreadsheet with pdf file locations and fileIdentifiers
    - script: [`postPDFs.csv`](https://github.com/mjanowiecki/levy-api/blob/main/post/postPDFs.py)
    - results: `logOfPDFS.csv`
7. Construct **levy_collection_items** csv using taxonomy, **levy_collection_name**, **pdf**, and **collection_item_images** identifiers.
    - data: `logOfParagraphLevyCollectionName.csv`, `logOfPDFs.csv`, `logofParagraphCollectionItemImages.csv`, `logOfTaxonomyTermsAdded.csv`, `matched_field_instrumentation_metadata.csv`, `matched_field_publisher.csv`, `matched...`

8. Post **levy_collection_item**.
    - script: [`postNode_levy_collection_item.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postNode_levy_collection_item.py)
      - Creates new **levy_collection_item**.
      - Updates `parent_id` in **collection_name** paragraphs with `drupal_internal__nid` from **levy_collection_items** and record `drupal_internal__revision_id`.
      - Updates `parent_id` in **collection_item_image** paragraphs with `drupal_internal__nid` from **levy_collection_items**.
      - Updates `field_people` with `type`, `id`, and `target_revision_id` from **collection_name**.
      - Updates `field_images` with `type`, `id`, and `target_revision_id` from **collection_item_image**.