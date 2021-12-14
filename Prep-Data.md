Workflow for preparing metadata for new items for ingest into Drupal.

1. Get existing taxonomy terms from Drupal.
    - script: [`get/getTaxonomyIdentifiers.py`](https://github.com/mjanowiecki/levy-api/blob/main/get/getTaxonomiesIdentifiers.py)
    - outputs: `levy-api/taxonomies` (folder containing taxonomy spreadsheets with all existing taxonomy terms))
2. Get existing **levy_collection_names** from Drupal
    - script: [`get/getNode_levy_collection_names.py`](https://github.com/mjanowiecki/levy-api/blob/main/get/getNode_levy_collection_names.py)
    - output: `allCollectionNames.csv` (spreadsheet containing all existing **levy_collection_names**)
3. Get list taxonomy terms and names from spreadsheet of new data.
    - input:
        - `allCollectionNames.csv` (spreadsheet containing all existing **levy_collection_names**)
        - `levy-api/taxonomies` (folder containing taxonomy spreadsheets with all existing taxonomy terms)
        - spreadsheet of new data
    - script: [`explodeTaxonomiesAndNames.py`](https://github.com/mjanowiecki/levy-api/blob/main/explodeTaxonomiesAndNames.py)
    - output:
        - `levy-api/aggregated` (folder of taxonomy spreadsheets aggregated by taxonomy name)
        - `levy-api/aggregated-role` (folder of **levy_collection_names** spreadsheets grouped by role and aggregated by title)
4. Compare new taxonomy terms to existing terms in Drupal.
    - input:
        - `levy-api/taxonomies`
        - `levy-api/aggregated`
    - script: [`findExistingTaxTermsAndTermsToCreate.py`](https://github.com/mjanowiecki/levy-api/blob/main/findExistingTaxTermsAndTermsToCreate.py)
    - output:
        - `levy-api/merged` (folder containing taxonomy spreadsheets with terms merged with Drupal identifiers, if they exist)
        - `taxonomyTermsDone.csv` (list of taxonomy terms that already exist in Drupal)
        - `taxonomyTermsToCreate.csv` (list of taxonomy that DO NOT exist in Drupal and need to be created)

5. Compare new **levy_collection_names** to existing terms in Drupal.
    - input:
        - `allCollectionNames.csv` (spreadsheet containing all existing **levy_collection_names**)
        - `levy-api/aggregated-role` (spreadsheets of **levy_collection_names** grouped by role and aggregated by title)
    - script: [`findExistingCollNamesAndNamesToCreate.py`](https://github.com/mjanowiecki/levy-api/blob/main/findExistingCollNamesAndNamesToCreate.py)
    - output:
        - `mergedCollectioinNames.csv` (spreadsheets of **levy_collection_names** merged with Drupal identifiers, if they exist)
        - `levy_collection_namesDone.csv` (list of **levy_collection_names** that already exist in Drupal)
        - `levy_collection_namesToCreate.csv` (list of **levy_collection_names** that DO NOT exist in Drupal and need to be created)