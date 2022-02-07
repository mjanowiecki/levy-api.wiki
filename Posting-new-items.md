## Step 1: Post taxonomies

1. Post new taxonomy terms and record identifiers.
    - input: `termsToCreate/taxonomyTermsToCreate.csv`
    - script: [`postTaxonomyTerms.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postTaxonomyTerms.py)
    - output: `logs/logOfTaxonomyTermsAdded.csv`
2. Add taxonomy identifiers to spreadsheet of new items.
    - input: 
        - `logs/logOfTaxonomyTermsAdded.csv`
        - `levy-api/items-matched/`
        - `finalmetadata.csv`
    - script: [`addTaxonomyIdentifiersToSpreadsheet.py`](https://github.com/mjanowiecki/levy-api/blob/main/addTaxonomyIdentifiersToSpreadsheet.py)
    - output: 
       - `completed_field_instrumentation_metadata_id.csv`
       - `completed_field_publisher_id.csv`
       - `completed_field_publisher_id.csv`
       - `01_finalmetadata.csv`
       - `allTaxonomyIdentifiersByFileIdentifiers.csv`

## Step 2: Post levy_collection_name nodes and paragraphs

1. Posts new levy_collection_names nodes and collection_name paragraphs. Record identifiers.
    - input: 
        - `termsToCreate/levy_collection_namesToCreate.csv`
        - `matched_CollectionNames.csv`
    - script: [`postNodeAndParagraph_collection_names.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postNodeAndParagraph_collection_names.py)
    - output: 
        - `logs/logOfLevyCollectionNamesAdded.csv`
        - `paragraph_levy_collection_namesToAdd.csv`
        - `logs/logofLevyParagraphCollectionName.csv`
4. Add levy_collection_name identifiers to spreadsheet of new items.
    - input: 
        - `logs/logofLevyParagraphCollectionName.csv`
        - `01_finalmetadata.csv`
    - script: [`addParagraphIdentifiersToSpreadsheet.py`](https://github.com/mjanowiecki/levy-api/blob/main/addParagraphsIdentifiersToSpreadsheet.py)
    - output: `02_finalmetadata.csv`

## Step 3: Post files
1. Post new image and PDF files to Drupal site and create associated collection_item_images paragraphs and record identifiers.
    - input: 
        - `allFiles.csv`. The spreadsheet should have the following columns:
            - fileIdentifier
            - copyright
            - image_directory
            - image
            - pdf_directory
            - pdf
    - script: [`postFilesAndParagraph_collection_item_images.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postFilesAndParagraph_collection_item_images.py)
    - output: `logs/logOfImagesAndPDFs.csv`
3. Add PDF file identifiers and collection_item_images paragraph identifiers to spreadsheet of new items.
    - input: `logs/logOfImagesAndPDFs.csv` and `02_finalmetadata.csv`
    - script: [`addFileInfoToSpreadsheet.py`](https://github.com/mjanowiecki/levy-api/blob/main/addFileInfoToSpreadsheet.py)
    - output: `03_finalmetadata.csv`

## Step 4: Post new levy_collection_items
1. Post levy_collection_item.
    - script: [`postNode_levy_collection_item.py`](https://github.com/mjanowiecki/levy-api/blob/main/post/postNode_levy_collection_item.py)
      - Creates new levy_collection_item.
      - Updates `parent_id` in collection_name paragraphs with `drupal_internal__nid` from levy_collection_items and record `drupal_internal__revision_id`.
      - Updates `parent_id` in collection_item_image paragraphs with `drupal_internal__nid` from levy_collection_items.
      - Updates `field_people` with `type`, `id`, and `target_revision_id` from collection_name.
      - Updates `field_images` with `type`, `id`, and `target_revision_id` from collection_item_image.