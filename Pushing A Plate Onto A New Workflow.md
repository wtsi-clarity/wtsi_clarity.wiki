##Overview

A common process in the GCLP Sample Flow is stamping a plate, and assigning the original plate to a new workflow. For example, this occurs at working dilution, where the newly created working dilution plate carries on the sample flow, while the original stock plate is assigned to the beginning of the ***Sample Management Cherrypicking*** workflow.

This is achieved by running an EPP script with the action ***assign_to_workflow***. There is one required parameter for this action, ***new_wf***, which is the name for the workflow that the inputs of a process will be assigned to.

**Example:**

`epp --action assign_to_workflow ---new_wf "GCLP ISC Sequencing"`

In this example, the input analytes of a process will be assigned to the GCLP ISC Sequencing. The EPP would usually be run at the end of a process.

##Advanced Usage

You can also assign input artifacts to a particular ***stage*** (see below) by using the additional parameters ***new_step*** and ***new_protocol***.

**Example:**

`epp --action assign_to_workflow ---new_wf "GCLP ISC Sequencing" --new_protocol "Cherrypick to Post Lib PCR QC" --new_step "Library Creation"`

A step is unique within a protocol, and a protocol is unique within a workflow. This means that each step (within each protocol within each workflow) is unique, and is referred to in Clarity as a ***stage***.


![Stages in Clarity](https://raw.githubusercontent.com/wtsi-clarity/wtsi_clarity/devel/img/stages.png)

##What the EPP script is doing

To assign artifacts to a new workflow, the EPP uses the `route/artifacts` API endpoint (See [Genologics documentation](http://genologics.com/files/permanent/API/latest/rest.version.route.artifacts.html)). To use this endpoint, a workflow ID is needed (which is looked up by name from the ***new_wf*** parameter). If the ***new_protocol*** and ***new_step*** parameters are also set, it will look up the id of a stage instead.

An error will occur:
* If you include the ***new_protocol*** parameter but not the ***new_step*** parameter
* If you include the ***new_step*** parameter but not the ***new_protocol*** parameter
* If either of ***new_wf***, ***new_protocol***, or ***new_step*** can not be found
* If you specify step that is not within the given protocol
* If you specify a protocol that is not within the given workflow

