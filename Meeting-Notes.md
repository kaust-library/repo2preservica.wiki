### Meeting notes 6/06/2023
**Updates**
* Rawan identified issue with checksum manifest files. Requires the generation of two checksum files. 1 file for the primary content/data files. 1 file for the checksum files.
* Marcelo continues to work on the two part ingest process.
* Meetings will be put on hold until the Repository upgrade is complete.

### Meeting notes 5/29/2023
**Updates**
* Marcelo has resolved the API 2FA ingest issue.
* Marcelo is investigating an issue with the checksum manifest files. They are failing the ingest verification process.
* Rawan updated that the Repository upgrade is 50% complete.

### Meeting notes 5/22/2023
**Updates**
* Marcelo has flagged an issue with the Preservica API. It now requires 2 factor authentication to perform ingests. He is unable to perform test ingests until a solution is found. A ticket with the Preservica help desk has been submitted.

### Meeting notes 5/15/2023
**Updates**
* Rawan provided 6 repository items for testing purposes
* Marcelo to develop a two part ingest process. Ingest and verification will be done with separate actions. A book keeping function will need to be developed to monitor files during ingest and verification. 

### Meeting notes 4/5/2023
**Updates**
* Marcelo tested and confirmed there is not a limit on the number of uploads. Script pauses 2 minutes between ingests and successfully uploads 10+ SIPs.

**Actions**
* Eamon to email Rawan to request 5 versioned SIPs for update testing.

### Meeting notes 03/23/2023
**Updates**
* Rawan has addressed missing SHA1 checksum. It is present in Repository exports.
* Rawan tested repopulation from Preservica files.
* The metadata structure that is exported and ingested to Preservica from the Repository is not sufficient for repopulation. This should be resolved when the Repository is upgraded to DSpace 7.
* Marcelo continues to test the ingest process. It is successful but we need to confirm if there is an ingest limit of 10 files.

**Decision - Addressing the metadata structure export issue will be put on pause until after the DSpace 7 upgrade has completed. Scheduled to finish May 19, 2023. Once addressed we can proceed with ingesting Repository content to Preservica.** 

**Actions**
* Marcelo to confirm if there is an ingest limit using the pyPreservica script.

### Meeting notes 03/13/2023
**Updates**
* Marcelo has identified an issue with ingest. SIP directory is created successfully but files are not uploaded. A failure message is not generated.
* Eamon added integration plan to wiki.
* Eamon sent zip of Repository files to Rawan for repopulation testing.

**Actions**
* Rawan continues to investigate including SHA1 checksum for SHA1 checksum manifest.
* Rawan to test repopulating the Repository from exported Preservica files.
* Marcelo to address issue of failed upload without error message.
 
### Meeting notes 03/06/2023
**Updates**
* Marcelo has successfully setup Preservica SHA1 ingest verification.
* Rawan exported large file(100MB) for testing purposes.

**Actions**
* Eamon to send zip of Repository files from Preservica to Rawan for Repository repopulation testing.
* Rawan continues to investigate including SHA1 checksum for SHA1 checksum manifest.
* Rawan to test repopulating the Repository from exported Preservica files.
* Eamon to add and cleanup project documentation to Github wiki.

**Discussion**
* Next steps once ingest and repopulation have been confirmed
1. Test ingest of versioned Repository files.
2. Determine most efficient method to run full ingest of Repository to Preservica.
3. Determine update schedule for Repository Preservica collection. 

### Meeting notes 02/27/2023
**Updates**
* Marcelo is continuing to work on SHA1 ingest verification. 
* SHA1 checksum is missing from Repository SIP. It is required in the SIP for ingest checksum verification.

**Actions**
* Rawan to export large(100MB) Repository file for testing purposes.
* Rawan to investigate including SHA1 checksum in Repository SIP.
* Eamon to add and cleanup project documentation to Github wiki.

***

### Meeting notes 02/16/2023
**Updates**
* Eamon added project documentation to project Github 
* Marcelo continuing to investigate obtaining SHA1 checksum from Preservica bitstream
* Discussed feasibility of doing checksum verification post-ingest

**Actions**
* Eamon to confirm all checksums are present in Repository export files
* Rawan to export large(100MB) Repository file for testing purposes

***

  
### Meeting notes 02/07/2023
**Updates**
* Rawan exported 12 test files that contain both SHA1 and SHA256 checksum manifest files
* Marcelo is investigating on how to obtain the SHA1 metadata from Preservica to conduct the checksum verification at ingest

**Actions**
* Eamon to confirm all checksums are present in Repository export files. 
* Eamon to review project documentation on Github

***


### Meeting notes 01/30/2023 
**Updates**
* We discussed the feasibility and timeline for Repository ingest to Presevica
* Option 1 – Use existing pyPreservica script
* Pro
* Maintains hierarchical Repository SIP folder structure
* Is currently functional
* Feasible for completing project in FY2023
* Con
* Generates SHA1 checksum at ingest
* Option 2 – Develop our own pyPreservica script
* Pro
* Will enable the generation of SHA256 checksum at ingest
* Development will benefit our current FRED ingest process
* Con
* Eliminates the SIP folder structure, all records are ingest at the same level
* Development will be time consuming
* Decision – **We will use option 1 for Repository ingests to Preservica. We will aim to develop optional two in FY23-24**

***


### Meeting notes 01/16/2023
**Updates**
* Marcelo tested ingest of Repository packages to Preservica
* Discovered an issue that the data structure of the SIP is lost during ingest and submitted a ticket to pyPreservica github
* https://github.com/carj/pyPreservica/issues/10
* We will need to confirm the flat structure of the ingested Repository SIP does not cause issues when trying to repopulate the Repository.

**Action Items**
* Marcelo to follow-up on pyPreservica github regarding the feasibility of generating a SHA256 checksum during ingest. Currently pyPreservica ingest generates a SHA1 checksum.
* Marcelo to export an ingested Repository SIP from Preservica with flat structure.
* Rawan to test repopulation of Repository from the flat structure Repository SIP.

***


### Meeting notes 12/19/2022
**Updates**
* Rawan implemented SHA256 generation for Repository exports
* Rawan provided SHA256 example to use for Preservica ingest testing
* Marcelo confirmed ingest to Preservica is functional
* Data structure of repository files in Preservica
* Primary directory  - REPOSITORY ID[10754_209405] - directory
* Sub-directory 1 - REPOSITORY ID[10754_209405] - directory in Primary directory
* Sub-directory 2 - Data – directory subdirectory 1
* Primary content - files in subdirectory 2
* Metadata - files in subdirectory 1
* Decision – **Current structure will be used for ingests. Structure, though redundant, may provide additional options when updating Repository files in Preservica**. 

**Action Items**
* Eamon to add requirements for Preservica SHA256 ingest verification to project Github.
* Marcelo to test SHA256 ingest verification based on requirements.

***


### Meeting notes 12/12/2022
**Updates**
* Eamon added Marcelo to Preservica ingest failure notifications

**Action Items**
* Rawan to reference to Repository export SHA256 samples, emailed on Nov. 7
* Rawan to test PHP checksum function for generating SHA256 hash

***

### Meeting notes 12/5/2022
**Updates**
* Marcelo testing ingest script and resolving bug

**Action Items**
* Rawan to investigate adding SHA256 checksum to Repository export
* Eamon to add Marcelo to Preservica ingest failure notifications

***

### Meeting notes 11/22/2022
**Updates**
* Marcelo removed EJS credentials from ingest script and continues to work on script

**Action Items**
* Eamon to email Rawan regarding SHA256 checksum in Repository export
* Marcelo to email Rawan with /repo/in(repository export location) information

***

### Meeting notes 11/15/2022 
**Updates**
* 5 repository test bags/packages with SHA256 checksums are ready for testing
* Marcelo setup Github instance for project
* Marcel is working on the Preservica ingest script
* Removing EJS credentials
* Rewriting script based on Repository to Preservica project requirements

***


### Meeting notes 11/7/2022 
**Action items** 
* Marcelo to setup Github instance for project 
* Daryl to export 5 Repository test packages 
* Eamon to generate file manifest with SHA256 checksum file for 5 Repository test packages 
* Rawan to setup process to generate file manifest with SHA256 checksum for Repository export – Eamon will send sample package 
* Marcelo to test ingest of 5 Repository test files with file manifest checksums 
* Setup process to verify Repository package ingest into Presevica 
1. * Verfiy SHA256 checksums match 
1. * Pass/Fail message 
1. * Generate log
***
 

### Meeting notes 8/15/2022
**Action items**
* Eamon to show Marcelo folder structure reference in Python script
* Eamon and Rawan to identify and finalized files to be included in test export
* Rawan to retest Repository export and Preservica Ingest – 1 record
* Eamon to verify ingest 
* Rawan to test Repository export and Preservica Ingest – 100 files
* Eamon to verify ingest
* 125 record ingest – update and new record test
* Eamon to verify
* Plan and run Preservica to Repository repopulation test
