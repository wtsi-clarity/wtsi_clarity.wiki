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