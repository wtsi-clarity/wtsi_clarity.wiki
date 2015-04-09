The steps to copy the configuration from test to production environment.

1. Login to the test server and go to the config-slicer directory
2. Creates the configuration manifest file: `java -jar config-slicer-<version>.jar -o custom -s <clarity_test_server_address> -u <username> -p <password> -m <text_file_name.txt> -w <workflow_name1> -w <workflow_name2> -w <workflow_name3>`
2. Backup the generated configuration file: `cp text_file_name.txt text_file_name_copy.txt`
3. EXPORT: Creates the configuration package file: `java -jar config-slicer-<version>.jar -o export -s <clarity_test_server_address> -u <username> -p <password> -m <text_file_name.txt> -k <text_file_name.xml>`
4. Copy the created XML file to the production application server: `scp <text_file_name.xml> <username>@<clarity_prod_server_address>:<config-slicer directory path>`
5. Login to the production server and go to the config-slicer directory
6. Create a backup from the current configuration:
    Execute the followings:
    a.) `java -jar config-slicer-<version>.jar -o example -s <clarity_prod_server_address> -u <username> -p <username> -m <text_file_name_production_backup.txt>`
    b.) `cp <text_file_name_production_backup.txt> <text_file_name_production_backup_copy.txt>`
    c.) `java -jar config-slicer-<version>.jar -o export -s <clarity_prod_server_address> -u <username> -p <username> -m <text_file_name_production_backup.txt> -k <text_file_name_production_backup.xml>`
7. IMPORT: Installing a configuration package file: `java -jar config-slicer-<version>.jar -k <configuration-package-file>.xml -o importAndOverwrite -s <server> -u <username> -p <password>`
8. Validate the import: `java -jar config-slicer-<version>.jar -k <configuration-package-file>.xml -o validate -s <server> -u <username> -p <password>`