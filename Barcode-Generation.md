Barcodes are generated using a barcode prefix (the default is 'SM') and the id of the container (provided by Clarity, but the hypen gets stripped).

Firstly, the 2 letter prefix is turned into a 12 digit number e.g. 'SM' becomes **526000000000**.

Then, the container id (multiplied by 100) gets added to this e.g. container id of 27123 x 100 added on makes it **526002712300**

A unique ID is created from the combination of the barcode prefix and the container id, and a checksum is generated from that ID and added to the barcode. e.g. if the checksum was 82 the barcode becomes **526002712382**

Finally, a checksum is created from these first 12 digits, and added on the end e.g. if the checksum is 2, the final barcode is **5260027123822**

Couldn't be any simpler!

**5260027157698**

- 526   = Prefix turned to number
- 27157 = Container ID
- 69    = Checksum of unique ID generated from prefix and container ID
- 8     = Barcode checksum

Example barcodes:

- 5260027157698
- 5260027165693
- 5260027167710
- 5260027172684
- 5260027177733
- 5260027179751
- 5260027180689
- 5260027187756
- 5260027189774
- 5260027192729