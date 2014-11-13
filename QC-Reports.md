QC Reports are created using information from the processes a sample has been through in the Sample Management workflow. An array of headers in [wtsi_clarity::util::report](https://github.com/wtsi-clarity/wtsi_clarity/blob/devel/src/perl/lib/wtsi_clarity/util/report.pm) make up the headers of the report.

The epp script that builds the QC Report is [wtsi_clarity::epp::sm::report_maker](https://github.com/wtsi-clarity/wtsi_clarity/blob/devel/src/perl/lib/wtsi_clarity/epp/sm/report_maker.pm). There are no (extra) required inputs for this script (`process_xml` is always required). The script will create a csv text file (the report), which it will place in its working directory, which will then be automatically attached to the step by Clarity.

Information for the report can come from two places. Sample information can come from the Sample endpoint directly (see [the Clarity REST docs ](http://genologics.com/files/permanent/API/latest/rest.version.samples.limsid.html)). Information that comes from the sample directly include the sample name and supplier. 

Information can also be obtained using the [search parameters on the artifacts endpoint](http://genologics.com/files/permanent/API/latest/rest.version.artifacts.html). 

The [wtsi_clarity::util::clarity_query](https://github.com/wtsi-clarity/wtsi_clarity/blob/devel/src/perl/lib/wtsi_clarity/util/clarity_query.pm) module, enables the search of artifacts, derived from a particular sample, that has a particular UDF set on it. An example search query for Fluidigm call rate on sample 1234 would look like so:

http://www.claritybase.com/api/v2/artifacts?type=analyte&samplelimsid=1234&udf.WTSI Fluidigm Call Rate (SM).min=0

This is how the QC report retrieves the necessary information.

***Note: Currently, if a sample has been through a process multiple times the QC report will fail, as it was unknown how the script was to know which process was the most recent. Confirmation from Genologics that limsids are guaranteed to be continuous means the we can use the process with the highest limsid as the latest. However, this has not yet been reflected in the code.***