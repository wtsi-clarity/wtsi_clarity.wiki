**Note**: For up to date schema visit [the Sanger Unified Warehouse repository](https://github.com/sanger/unified_warehouse/blob/next_release/db/structure.sql)

All messages destined for the unified warehouse have the basic format (triangular brackets indicate bits that are substituted, the brackets themselves aren't in the final json):

    {
      "<model>":{ < model json > },
      "lims":"<lims identifier>"
    }
`lims identifier` is an identifier of up to 10 characters that identifies the originating lims. (Ie. SQSCP for Sequencescape).

## Samples

| Field                      | Alias                       | Required | Notes                                                                   |
|----------------------------|-----------------------------|----------|-------------------------------------------------------------------------|
| uuid                       | uuid_sample_lims            | No       | LIMS-specific sample uuid                                               |
| id                         | is_sample_lims              | Yes      | LIMS-specific sample identifier                                         |
| name                       |                             | No       |                                                                         |
| reference_genome           |                             | No       |                                                                         |
| organism                   |                             | No       |                                                                         |
| consent_withdrawn          |                             | Yes      |                                                                         |
| accession_number           | sample_ebi_accession_number | No       |                                                                         |
| common_name                | sample_common_name          | No       |                                                                         |
| description                | sample_description          | No       |                                                                         |
| taxon_id                   | sample_taxon_id             | No       |                                                                         |
| father                     |                             | No       |                                                                         |
| mother                     |                             | No       |                                                                         |
| replicate                  |                             | No       |                                                                         |
| ethnicity                  |                             | No       |                                                                         |
| gender                     |                             | No       |                                                                         |
| cohort                     |                             | No       |                                                                         |
| country_of_origin          |                             | No       |                                                                         |
| geographical_region        |                             | No       |                                                                         |
| updated_at                 | last_updated                | Yes      | Used to ensure only most recent message picked                          |
| created_at                 | created                     | No       |                                                                         |
| deleted_at                 |                             | Yes      | Set when a sample is deleted. Doesn't remove if from WH, just flags it. |
| sanger_sample_id           |                             | No       |                                                                         |
| control                    |                             | No       |                                                                         |
| empty_supplier_sample_name |                             | No       |                                                                         |
| supplier_name              |                             | No       |                                                                         |
| public_name                | sample_public_name          | No       |                                                                         |
| sample_visibility          | sample_sra_hold             | No       |                                                                         |
| strain                     | sample_strain_attr          | No       |                                                                         |
| updated_by_manifest        |                             | No       |                                                                         |
| sample_tubes               |                             | No       | Ignore this field                                                       |
| donor_id                   |                             | No       |                                                                         |

## Study

| Field                          | Alias             | Required | Notes                                                                   |
|--------------------------------|-------------------|----------|-------------------------------------------------------------------------|
| uuid                           | uuid_study_lims   | No       |                                                                         |
| id                             | id_study_lims     | Yes      |                                                                         |
| name                           |                   | No       |                                                                         |
| reference_genome               |                   | No       |                                                                         |
| ethically_approved             |                   | No       |                                                                         |
| faculty_sponsored              | sac_sponsor       | No       |                                                                         |
| state                          |                   | No       |                                                                         |
| study_type                     |                   | No       |                                                                         |
| abstract                       |                   | No       |                                                                         |
| abbreviation                   |                   | No       |                                                                         |
| accession_number               |                   | No       |                                                                         |
| description                    |                   | No       |                                                                         |
| updated_at                     | last_updated      | Yes      | Used to ensure only most recent message picked.                         |
| created_at                     | created           | No       |                                                                         |
| deleted_at                     |                   | Yes      | Set when a sample is deleted. Doesn't remove it from WH, just flags it. |
| contains_human_dna             |                   | No       |                                                                         |
| contaminated_human_dna         |                   | No       |                                                                         |
| data_release_strategy          |                   | No       |                                                                         |
| data_release_sort_of_study     |                   | No       |                                                                         |
| data_release_timing            |                   | No       |                                                                         |
| data_release_delay_period      |                   | No       |                                                                         |
| data_release_delay_reason      |                   | No       |                                                                         |
| data_access_group              |                   | No       |                                                                         |
| ena_project_id                 |                   | No       |                                                                         |
| study_title                    |                   | No       |                                                                         |
| study_visibility               |                   | No       |                                                                         |
| ega_dac_accession_number       |                   | No       |                                                                         |
| array_express_accession_number |                   | No       |                                                                         |
| ega_policy_accession_number    |                   | No       |                                                                         |
| remove_x_and_autosomes         |                   | Yes      |                                                                         |
| separate_y_chromosome_data     |                   | Yes      |                                                                         |
| aligned                        | alignments_in_bam |          |                                                                         |

## Study Users

These are supplied within the study json: eg:

    "manager":[{"login":"js123","email":"js123@sanger.ac.uk","name":"John Smith"}],
    "owner":[{"login":"jb2","email":"jb2@sanger.ac.uk","name":"Joe Bloggs"}]


Roles are manager, follower, owner, slf_manager, lab_manager

## Fluidigm Plate

| Field               | Alias | Required | Notes                                                  |
|---------------------|-------|----------|--------------------------------------------------------|
| id_flgen_plate_tmp  |       | No       | Internal to this database id, value can change         |
| id_sample_tmp       |       | Yes      | Sample id, see "sample.id_sample_tmp"                  |
| is_study_tmp        |       | Yes      | Study id, see "study.id_study_tmp"                     |
| cost_code           |       | Yes      | Valid WTSI cost code                                   |
| id_lims             |       | Yes      | LIM system identifier, e.g. CLARITY-GCLP               |
| last_updated        |       | No       | Timestamp of last update                               |
| recorded_at         |       | No       | Timestamp of warehouse update                          |
| plate_barcode       |       | No       | Manufacturer (Fluidigm) chip barcode                   |
| plate_barcode_lims  |       | Yes      | LIMS-specific plate barcode                            |
| plate_uuid_lims     |       | No       | LIMS-specific plate uuid                               |
| id_flgen_plate_lims |       | Yes      | LIMS-specific plate id                                 |
| plate_size          |       | No       | Total number of wells on a plate                       |
| plate_size_occupied |       | No       | Number of occupied wells on a plate                    |
| well_label          |       | Yes      | Manufacturer well identifier within a plate, S001-S192 |
| qc_state            |       | No       | QC state; 1 (pass), 0 (fail), NULL (not known)         |

## Flowcell

| Field                      | Alias | Required | Notes                                                                     |
|----------------------------|-------|----------|---------------------------------------------------------------------------|
| id_iseq_flowcell_tmp       |       |          |                                                                           |
| last_updated               |       | Yes      | Timestamp of last update                                                  |
| recorded_at                |       | Yes      | Timestamp of warehouse update                                             |
| id_sample_tmp              |       | Yes      | Sample id                                                                 |
| id_study_tmp               |       | No       | Study id                                                                  |
| cost_code                  |       | No       | Valid WTSI cost code                                                      |
| is_r_and_d                 |       |          | A boolean flag derived from cost code, flags RandD                        |
| id_lims                    |       | Yes      | LIM system identifier e.g. CLARITY-GCLP, SEQSCAPE                         |
| priority                   |       | No       |                                                                           |
| manual_qc                  |       | No       | Manual QC decision, NULL for unknown                                      |
| external_release           |       | No       | Defaults to manual qc value; can be changed by the user later             |
| flowcell_barcode           |       | No       | Manufacturer flowcell barcode or other identifier                         |
| id_flowcell_lims           |       | Yes      | LIMs-specific flowcell id, batch_id for Sequencescape                     |
| position                   |       | Yes      | Flowcell lane number                                                      |
| entity_type                |       | Yes      | Lane type: library_indexed, library_indexed_spike                         |
| entity_id_lims             |       | Yes      | Most specific LIMs identifier associated with this lane or plex or spike  |
| tag_index                  |       | No       | Tag index, NULL if lane is not a pool                                     |
| tag_sequence               |       | No       | Tag sequence                                                              |
| tag_set_id_lims            |       | No       | LIMs-specific identifier of the tag set                                   |
| tag_set_name               |       | No       | WTSI-wide tag set name                                                    |
| is_spiked                  |       | No       | Boolean flag indicating presence of a spike                               |
| pipeline_id_lims           |       | No       | LIMs-specific pipeline identifier that unambiguously defines library type |
| bait_name                  |       | No       | WTSI-wide name that uniquely identifies a bait set                        |
| requested_insert_size_from |       | No       | Requested insert size min value                                           |
| requested_insert_size_to   |       | No       | Requested insert size max value                                           |
| forward_read_length        |       | No       | Requested forward read length, bp                                         |
| reverse_read_length        |       | No       | Requested reverse read length, bp                                         |
| id_pool_lims               |       | Yes      | Most specific LIMs identifier associated with the pool                    |
| legacy_library_id          |       | No       | Legacy library_id for backwards compatibility                             |
| id_library_lims            |       | No       | Earliest LIMs identifier associated with library creation                 |