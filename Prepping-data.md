This is a workflow for preparing metadata for new items for ingest into Drupal.

## Get list of existing terms from Drupal

### 1. Get existing taxonomy terms from Drupal.

input: none<br/>
script: [`get/getTaxonomyIdentifiers.py`](https://github.com/mjanowiecki/levy-api/blob/main/get/getTaxonomiesIdentifiers.py)<br/>
output: `levy-api/existing-taxonomies`

First, you need to get existing taxonomy terms from Drupal. This is to ensure you don't make duplicates of already existing terms. To 
do this, run [`getTaxonomyIdentifiers.py`](https://github.com/mjanowiecki/levy-api/blob/main/get/getTaxonomiesIdentifiers.py) against
your production site. This will create a folder in your `levy-api` directory called `existing-taxonomies` and will create a CSV for 
each type of taxonomy in Drupal. 

Currently, there are six taxonomies in the Lester Levy Sheet Music Collection:

- Composition Metadata (composition_metadata.csv)
- Content List (c)
- Creator Roles (creator_r.csv)
- Duplicate Reason Codes (duplicat.csv)
- Instrumentation Metadata (instrumentation_metadata.csv)
- Publishers (publishers.csv)
- Subjects (subjects.csv)

### 2. Get existing levy_collection_names from Drupal.

input: none<br/>
script: [`get/getNode_levy_collection_names.py`](https://github.com/mjanowiecki/levy-api/blob/main/get/getNode_levy_collection_names.py)<br/>
output: `allCollectionNames.csv`
    
 Next, you need to get existing levy_collection_names (the entity used for creator/contributor names) from Drupal. This is to ensure you 
don't make duplicates of already existing names. To do this, run [`getNode_levy_collection_names.py`](https://github.com/mjanowiecki/levy-api//blob/main/get/getNode_levy_collection_names.py) against your production site. This will create a CSV called `allCollectionNames.csv` containing all existing levy_collection_names in Drupal in your main `levy-api` directory.

## Get list of terms from new data.

### 3. Get list of taxonomy terms and levy_collection_names from spreadsheet of new data.

input: Spreadsheet of new data<br/>
script: [`explodeTaxonomiesAndNames.py`](https://github.com/mjanowiecki/levy-api/blob/main/explodeTaxonomiesAndNames.py)<br/>
output: `levy-api/aggregated-taxonomies` & `levy-api/aggregated-roles`

Now, we need to determine what taxonomy terms and levy_collection_names are contained in the metadata for our new items. This script "explodes" taxonomy terms and levy_collection_names from our metadata spreadsheet into CSVs aggregated by the terms themselves (for instance, "love" or "Smith, Bob"). In step four, we will compare these terms/names to those found in Step 1 and Step 2 and determine what terms/names are new and should be created in Drupal.

To do this, run [`explodeTaxonomiesAndNames.py`](https://github.com/mjanowiecki/levy-api/blob/main/explodeTaxonomiesAndNames.py) with your metadata spreadsheet in the main `levy-api` directory.

## Determine what terms need to be created in Drupal. 

### 4. Compare taxonomy terms from new items to existing terms in Drupal.

input: spreadsheets in `levy-api/existing-taxonomies` & `levy-api/aggregated-taxonomies`<br/>
script: [`findExistingTaxTermsAndTermsToCreate.py`](https://github.com/mjanowiecki/levy-api/blob/main/findExistingTaxTermsAndTermsToCreate.py)<br/>
output: `levy-api/items-matched`, `taxonomyTermsDone.csv`, `taxonomyTermsToCreate.csv`

### 5. Compare levy_collection_names from new items to existing terms in Drupal.

input: `allCollectionNames.csv` & `levy-api/aggregated-roles`<br/>
script: [`findExistingCollNamesAndNamesToCreate.py`](https://github.com/mjanowiecki/levy-api/blob/main/findExistingCollNamesAndNamesToCreate.py)<br/>
output:`matched_CollectionNames.csv`, `levy_collection_namesDone.csv`, `levy_collection_namesToCreate.csv`

***

## Next: [Posting new items](https://github.com/mjanowiecki/levy-api/wiki/Posting-new-items)