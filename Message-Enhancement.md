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
| study_type                     | Project       | WTSI Project State                                                             | Yes  | :white_check_mark:       |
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