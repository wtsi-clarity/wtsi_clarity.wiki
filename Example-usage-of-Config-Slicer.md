The steps to copy the configuration from test to production environment.

1. java -jar config-slicer-3.0.17.jar -o custom -s web-claritytest-01.internal.sanger.ac.uk -u <username> -p <password> -m <text_file_name.txt> -w <workflow_name1> -w <workflow_name2> -w <workflow_name3>
2. Backup the generated configuration file: cp text_file_name.txt text_file_name_copy.txt
3. java -jar config-slicer-3.0.17.jar -o export -s web-claritytest-01.internal.sanger.ac.uk -u <username> -p <password> -m <text_file_name.txt> -k <text_file_name.xml>
4. Copy the created XML file to the production application server: