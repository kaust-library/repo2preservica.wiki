# Repository to Preservica Integration Project
This is a pilot project to export Repository content to Preservica for long term preservation.

# **Repository package - SIP structure**

2 file folders - child nested within parent
1.  Parent
* [SIP – [Repository ID]
* [Repository SIP metadata files]
* [SHA256 checksum manifest for all SIP files]
* [SHA1 checksum manifest for all SIP files]
2. Child
* [Repository primary content file]
* [Repository primary content file metadata file] - Naming convention: [Primary content file name + .metadata]
* [Supplementary files(if present)]

**Preservica Structure**

All Repository SIPs will be stored in a single Preservica directory.

## Tasks
1. Export test content from Repository(Rawan)
2. Setup and test PyPreservica API ingest(Marcelo and Eamon)
3. Assess ingest process(Eamon)
4. Documentation(Eamon)

### Integration plan
1. Export 50-100 Repository files to Repository test server space
* Repository SIP structure
* Investigate using test server space as holding area
* Investigate direct ingest of files from Repository to Preservica, bypass test server space
2. Test ingest using PyPreservica API
* Test ingest verification via SHA1 checksum
* Confirm Preservica ingest log is created and accurate
* Investigate sending notification of ingest success/failure
* Investigate if confirmation email can be set after successful ingest
3. Assessment
* Identify issues
* Resolve
* Test repopulating Repository from Preservica ingest SIPs
4. Test ingest of Repository files with updates and new Repository files
* Repository files are versioned when specific updates are made to the files. Versioned files Repository ID will correspond to the original ID with a version suffix.
* Test new files can successfully be ingested to Preservica.
5. Assessment of update ingest
* Identify issues
* Resolve
* Test repopulating Repository from Preservica ingest versioned SIPs
6. Full ingest of Repository to Preservica
* Schedule full ingest of Repository files to Preservica
* Investigate partitioning Repository collection for ease of ingest - by year, collection, resource type? Rawan and Daryl to recommend.
* Setup monthly schedule schedule for new files and versions to be ingested to Preservica.

