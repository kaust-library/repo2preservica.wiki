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

## Tasks
1. Export test content from Repository(Rawan)
2. Setup and test PyPreservica API ingest(Marcelo and Eamon)
3. Assess ingest process(Eamon)
4. Documentation(Eamon)

### Integration plan
1. Export 50-100 Repository files to Repository test server space

a. Test push of files to Preservica via PyPreservica API

i. Repository SIP test


2. Test ingest using PyPreservica API
