## Sample

| Field                      | Clarity Model | Clarity Field                  | UDF? | Status             |
|----------------------------|---------------|--------------------------------|------|--------------------|
| uuid                       | Sample        | name                           | No   | :white_check_mark: |
| id                         | Sample        | limsid                         | No   | :white_check_mark: |
| name                       | Sample        | name                           | Yes  | :white_check_mark: |
| reference_genome           | Sample        | Reference Genome               | Yes  | :white_check_mark: |
| organism                   | Sample        | WTSI Organism                  | Yes  | :white_check_mark: |
| consent_withdrawn          |               |                                |      | :x:                |
| accession_number           |               |                                |      | :question:         |
| common_name                | Sample        | WTSI Organism                  | Yes  | :white_check_mark: |
| description                |               |                                |      | :x:                |
| taxon_id                   | Sample        | WTSI Taxon ID                  | Yes  | :white_check_mark: |
| father                     |               |                                |      | :x:                |
| mother                     |               |                                |      | :x:                |
| replicate                  |               |                                |      | :question:         |
| ethnicity                  |               |                                |      | :x:                |
| gender                     | Sample        | WTSI Supplier Gender - (SM)    | Yes  | :white_check_mark: |
| cohort                     |               |                                |      | :x:                |
| country_of_origin          |               |                                |      | :x:                |
| geographical_region        |               |                                |      | :x:                |
| updated_at                 |               |                                |      | :x:                |
| created_at                 |               |                                |      | :x:                |
| deleted_at                 |               |                                |      | :x:                |
| sanger_sample_id           |               |                                |      | :x:                |
| control                    | Sample        | Control?                       | Yes  | :white_check_mark: |
| empty_supplier_sample_name |               |                                |      | :x:                |
| supplier_name              | Sample        | WTSI Supplier Sample Name (SM) | Yes  | :white_check_mark: |
| public_name                |               | WTSI Supplier Sample Name (SM) | Yes  | :white_check_mark: |
| sample_visibility          |               |                                |      | :x:                |
| strain                     |               |                                |      | :x:                |
| updated_by_manifest        |               |                                |      | :x:                |
| donor_id                   | Sample        | WTSI Donor ID                  | Yes  | :white_check_mark: |

## Study

| Field                          | Clarity Model | Clarity Field                                                                  | UDF? | Status     |
|--------------------------------|---------------|--------------------------------------------------------------------------------|------|------------|
| uuid                           |               |                                                                                | No   | :x:                      |
| id                             | Project       | limsid                                                                         | No   | :white_check_mark:       |
| name                           | Project       | name                                                                           | No   | :white_check_mark:       |
| reference_genome               | Project       | WTSI Study reference genome                                                    | Yes  | :white_check_mark:       |
| ethically_approved             |               |                                                                                |      | :x:       |
| faculty_sponsored              |               |                                                                                |      | :x:       |
| state                          | Project       | WTSI Project State                                                             | Yes  | :white_check_mark:       |
| study_type                     | Project       | WTSI Type                                                             | Yes  | :white_check_mark:       |
| abstract                       | Project       | WTSI Project Abstract                                                          | Yes  | :white_check_mark:       |
| abbreviation                   | Project       | WTSI Project Abbreviation                                                      | Yes  | :white_check_mark:       |
| accession_number               | Project       | WTSI Accession Number                                                          | Yes  | :white_check_mark:       |
| description                    | Project       | WTSI Project Description                                                       | Yes  | :white_check_mark:       |
| updated_at                     |               |                                                                                |      | :x:       |
| created_at                     |               |                                                                                |      | :x:       |
| deleted_at                     |               |                                                                                |      | :x:       |
| contains_human_dna             | Project       | WTSI Do samples contain Human DNA?                                             | Yes  | :white_check_mark:       |
| contaminated_human_dna         | Project       | WTSI Contaminated with Human DNA that needs removal?                           | Yes  | :white_check_mark:       |
| data_release_strategy          | Project       | WTSI Release Strategy                                                          | Yes  | :white_check_mark:       |
| data_release_sort_of_study     |               |                                                                                |      | :question: |
| data_release_timing            | Project       | WTSI Data release timing                                                       | Yes  | :white_check_mark:       |
| data_release_delay_period      |               |                                                                                |      | :x:       |
| data_release_delay_reason      |               |                                                                                |      | :x:       |
| data_access_group              | Project       | WTSI Data Access Group                                                         | Yes  | :white_check_mark:       |
| ena_project_id                 |               |                                                                                |      | :x:       |
| study_title                    | Project       | WTSI Study Title for Publishing                                                | Yes  | :white_check_mark:       |
| study_visibility               |               |                                                                                |      | :question: |
| ega_dac_accession_number       | Project       | WTSI Accession Number                                                          | Yes  | :white_check_mark:       |
| array_express_accession_number |               |                                                                                |      | :x:       |
| ega_policy_accession_number    |               |                                                                                |      | :x:       |
| remove_x_and_autosomes         | Project       | WTSI Does the study require the removal of X-chromosome and autosome sequence? | Yes  | :white_check_mark:       |
| separate_y_chromosome_data     | Project       | WTSI Does the study require the removal of Y-chromosome and autosome sequence? | Yes  | :white_check_mark:       |
| aligned                        |               |                                                                                |      | :x:       |

## Fluidigm Plate

| Field               | Clarity Model | Clarity Field          | UDF? | Status             |
|---------------------|---------------|------------------------|------|--------------------|
| id_flgen_plate_tmp  |               |                        |      |                    |
| id_sample_tmp       | Sample        | limsid                 | No   | :white_check_mark: |
| is_study_tmp        | Study         | limsid                 | No   | :white_check_mark: |
| cost_code           | Project       | WTSI Project Cost Code | Yes  | :white_check_mark: |
| id_lims             |               |                        |      | :white_check_mark: |
| plate_barcode       |               |                        |      | :question:         |
| plate_barcode_lims  |               |                        |      | :question:         |
| plate_uuid_lims     |               |                        |      | :x:                |
| id_flgen_plate_lims | Container     | limsid                 | No   | :white_check_mark: |
| plate_size          | Container     | Can just work it out   | No   | :white_check_mark: |
| plate_size_occupied | Container     | occupied-wells         | No   | :white_check_mark: |
| well_label          |               |                        |      | :question:         |
| qc_state            |               |                        |      | :question:         |

## iSeq Flowcell

| Field                      | Clarity Model | Clarity Field                  | UDF? | Status                                                                                                    |
|----------------------------|---------------|--------------------------------|------|-----------------------------------------------------------------------------------------------------------|
| flowcell_barcode           | Process       | Flow Cell ID                   | Yes  |                                                                                                           |
| flowcell_id                | Container     | limsid                         | No   |                                                                                                           |
| forward_read_length        | Sample        | Read Length                    | Yes  |                                                                                                           |
| reverse_read_length        | Sample        | Read Length                    |      |                                                                                                           |
| updated_at                 |               |                                |      |                                                                                                           |
| entity_type                |               |                                |      | Either library_indexed or library_indexed_spike                                                           |
| position                   |               |                                |      | :question:                                                                                                |
| id_pool_lims               |               |                                |      | Last tube that contains pool                                                                              |
| tag_index                  |               |                                |      | Hardcoded for spiked plex                                                                                 |
| tag_sequence               |               |                                |      | Hardcoded for spiked plex                                                                                 |
| pipeline_id_lims           |               |                                |      | Default to GCLP-CLARITY-ISC                                                                               |
| bait_name                  | Sample        | WTSI Bait Library Name         |      |                                                                                                           |
| requested_insert_size_from | Sample        | WTSI Requested Size Range From |      |                                                                                                           |
| requested_insert_size_to   | Sample        | WTSI Requested Size Range To   |      |                                                                                                           |
| sample_uuid                | Sample        | name                           |      |                                                                                                           |
| study_uuid                 | Study         | name                           |      |                                                                                                           |
| cost_code                  | Project       | WTSI Project Cost Code         |      |                                                                                                           |
| entity_id_lims             |               |                                |      | The latest container barcode with the library before pooling for well barcode of the plate : well address |