

# Release notes
(put latest release always on top of the page)

## Release Notes v2.20.0, 2026-12-09

- Hotfix: Fixed study membership changes (new members, rights and removals) not reaching the datasets service ([#4085](https://github.com/fli-iam/shanoir-ng/pull/4085))

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0088_study_users_update.sql


## Release Notes v2.20.0, 2026-12-02

- Optimization: datasets microservice upgraded to Spring Boot 4 and Java 25 - #4049
- Optimization: ShanoirUploader logs exceptions with context instead of printing stack traces - #4055
- Bug fix: fix ShanoirUploader mass import, broken since v2.14.1 (null pointer on selectedSeries, import job not readable by the import microservice) - #4043

## Release Notes v2.19.0, 2026-11-24

- Feature: clear 422 when DICOM ZIP contains no patient- #4051
- Feature: Solr indexation trims values - #4022 #4023
- Feature: allowing any dicom modality type at import, not only specific ones anymore - #4009
- Feature: allowing an external import sender to send import request in parallel - #4008
- Feature: users checking imports now receive mail when a dataset is copied - #3977
- Optimization: better exception management/clarity for HTTP endpoints - #3991
- Bug fix: fix empty pseudonymus hashs when copying datasets - #4039
- Bug fix: fix user expiration_dates correctly set - #4038
- Bug fix: fix OHIF viewer URL - #4033
- Bug fix: fix type check for executions to pick correct compression according to pipeline - #4032 
- Bug fix: fix examination with extra files deletion when stored on S3 - #4029
- Bug fix: fix misalignements between specifications and existing code - #3993
- Bug fix: fix study import list by removing some studies in which users could not import - #4000
- Bug fix: better study data alignement/parity when STOW-RS import - #3950


## Release Notes v2.18.1, 2026-11-16
- Bug fix: fix study_user.expiration_date update in micro services users and import when updating a study - #4038

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/import/0005_fix_study_user_expiration_date.sql
- docker-compose/database-migrations/db-changes/users/0008_fix_study_user_expiration_date.sql


## Release Notes v2.18.0, 2026-11-09
- Feature: **study statistics**, now fully integrated into Shanoir web - #3759
- Feature: send import email in case of extra-data upload - #3974
- Feature: send import email in case of copy-datasets - #3977
- Feature: harmonization of examinationDate/comment handling, cross-imports - #4011
- Feature: stow-rs import: better handle existing instances - #4010
- Feature: blacklist emails, that are not academic - #3656
- Performance optimization: fix(solr): soft auto-commit instead of per-update hard commits - #3981
- Bug fix: ShUp: fix out of bound exception thrown when no rule is applied to datasetAcquisition - #4015
- Bug fix: ShUp: existing subject other study (profile OFSEP) - #4014

## Release Notes v2.17.0, 2026-11-03
- Feature: full Neurobagel integration - #3902, #3903, #3907, #3941
- Feature: Study administrators can manage members' mail preferences (import/member mails) - #3978
- Feature: ShanoirUploader lets users with several OTP devices choose which one to use at login. - #3989
- Feature: VIP compression level is configurable, and a dataset missing from the PACS no longer stops the transfer. - #3934
- Refactor: Examination details: "Research study" label renamed to "Study" - #4002
- Bug fix: it updates the statistics procedure and fixes several things, so it has a row in each section. - #3933
- Bug fix: endless requeue of failed RabbitMQ messages: now retried 5 times, then dropped - #3922
- Bug fix: subject creation: Save button stayed disabled, anonymized toggle lost the common name - #3971
- Bug fix: deleting a center's acquisition equipment was not working - #3995
- Bug fix: study DUA file: Update button greyed out when deleting it, and server error on update for studies with several members - #4001
- Bug fix: OHIF viewer: large DICOM SEG export rejected (HTTP 413), nginx upload limit raised - #3984
- Bug fix: BIDS export participants.tsv: no trailing tab at end of lines - #3907
- Bug fix: the study statistics endpoint returned an error since the Hibernate 7 migration. - #3997
- Bug fix: the examination label showed "null" when the examination has no comment. - #4012
- CI: Playwright automatic web-UI tests introduced (studies, members, files, centers, equipments, coils) - #3968

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/studies/0035_add_study_neurobagel_export.sql
- docker-compose/database-migrations/db-changes/datasets/0087_update_statistics_procedure.sql


## Release Notes v2.16.0, 2026-10-28
- Security: Keycloak upgrade: to version 26.8.0 - #3917
- Feature: new viewer added for EEG data: VIDEPE - #3931
- Import: remove unzipped work directory when DICOM zip upload fails - #3870
- Hide "Account activated" from non-admins on user profile - #3943
- Bug fix: empty study-details history tab: table always empty - #3928
- Bug fix: stow-rs DICOMWeb import (was not working for not-MR modalities) - #3926
- Bug fix: admin-role web-import error related to centers list (no study card) - #3938
- Bug fix: welcome page console errors when the instance has no public studies - #3940
- Bug fix: OHIF viewer DICOM SEG download/export no longer crashes - #3935
- Extension: more subject-details during stow-rs DICOMWeb import - #3927
- Performance optimization for mass runs on quality cards - #3900
- Make the 2FA devices readable in Keycloak template - #3960
- Keycloak 2FA setup not forced anymore when updating Shanoir profile - #3961
- Manage studies: clearer default columns and namings - #3972
- CI: longer timeout for the Docker build step in the release pipeline - #3929


## Release Notes v2.15.0, 2026-10-12
- Migration to Spring Boot 4 and Java 25 for MS-IMPORT, MS-STUDIES, MS-USERS, MS-NIFTI-CONVERSION and MS-PRECLINICAL
- **Security**: improving authentication when using VIP
- **Security**: change encryption algorithm in ShanoirUploader (Blowfish to AesGcm)
- **Authentication**: Modifying account request to manage password reset after extension is accepted
- **Frontend**: Improve execution pipeline list layout for dataset processing
- **Frontend**: fixing "Manage studies" menu that showed value 1 for every studies in Members' column
- **Import**: harden series sort during DICOM zip upload
- **Dataset processing**: refresh the tree when dataset processing is deleted
- **Dataset processing**: increase VIP webclient buffer size
- **BIDS**: fixes on the bids validator 
- **Logs**: Improving DICOM zip upload failures logs
- **Dataset copy**: Improving performances
- Cleaning of the code related to obsolete SubjectStudy entity
- **Discoverability**: Improving JSON-LD exposed in public home page on public studies and detailed public statistics
- **Github Actions**: update of used Java version
- **ShanoirUploader**: fixing a bug in the field to choose an existing examination during import

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0079_missing_fk_indexes.sql
- docker-compose/database-migrations/db-changes/datasets/0085_index_processing_resource.sql‎
- docker-compose/database-migrations/db-changes/datasets/0086_update_statistics_procedure.sql‎

- docker-compose/database-migrations/db-changes/studies/0033_drop_subject_study.sql
- docker-compose/database-migrations/db-changes/studies/0034_studyStatistics_procedure_drop_subject_study.sql


## Release Notes v2.14.2, 2026-09-30 (Patch release)
- Fix regression bug in ShanoirUploader, unable to retrieve previous examinations of a subject

## Release Notes v2.14.1, 2026-09-17 (Patch release)
- Solr search: fixed "Apply study card" failing with a LazyInitializationException on dataset acquisitions
- Events: cascade deletions (acquisitions, datasets) no longer publish their own events, only the parent one
- VIP: fixed the user/event relation for executions, so monitoring events are attributed to the right user
- VIP: `parentId` added to the DatasetProcessing DTO, fixing processed-dataset download through py_noir/eCAN
- Processed datasets: DICOM metadata node restored on dataset-processing outputs
- Processed datasets: A task is published in the job list for a Dataset Processing deletion
- Processed datasets: Dataset processing without output datasets deletion failure fixed
- Subject deletion: examinations are again really deleted in ms datasets, fixing the transaction that left examination rows behind while the task reported success
- Subject deletion: userId now propagated to child events, with unit test coverage
- ShanoirUploader: the configured proxy is now used when checking for updates
- ShanoirUploader: study cards filtered by the study's acquisition centers, and matching device serial number bubbled up
- ShanoirUploader: magnetic field strength only validated for MR modality (fixes PET imports with "unknown")
- ShanoirUploader: fixed the 500 errors on the findSubjectByIdentifier endpoint (regression reintroduced by a bad merge)
- Maintenance: shanoir-downloader submodule bumped (Keycloak authorization-code with PKCE auth flow)
- Maintenance: docker-compose service images bumped to the latest release version
- CI: free disk space before building the Docker images to avoid intermittent "no space left on device" failures

## Release Notes v2.14.0, 2026-09-09 (Big feature release)
- **Roadmap feature**: Quality Control now finished in ShanoirUploader
- **Roadmap feature**: send email to all instance users or study members
- **Roadmap feature**: prepare mass annotations: new rights added CAN_ANNOTATE and CAN_ANNOTATE_REVIEW
- New DICOM import modality: **radiotherapy** (RTSTRUCT, RTDOSE, RTPLAN)
- Maintenance: **Angular 22** migration
- Maintenance: **Keycloak** update to 26.7.3
- All imports: multiple optimizations/refactoring
- Welcome page: re-looking/new style

**IMPORTANT NOTE!**
Keycloak has been updated to version 26.7.3 in this release. Due to an issue in the Keycloak repository, installations that do not upgrade Keycloak using an export/import cycle of the shanoir-ng realm will need to first upgrade to version 26.6.4 and run the platform, and only afterwards upgrade Keycloak to 26.7.3. Further details can be found here.

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0077_subject_without_study.sql
- docker-compose/database-migrations/db-changes/datasets/0078_add_user_id_to_dataset.sql
- docker-compose/database-migrations/db-changes/datasets/0078_rename_quality_examination_rule.sql
- docker-compose/database-migrations/db-changes/datasets/0079_add_quality_tag_to_dataset_acquisition.sql
- docker-compose/database-migrations/db-changes/datasets/0080_update_studyStatistics_quality_tag.sql
- docker-compose/database-migrations/db-changes/datasets/0081_add_solr_column_quality_tag.sql
- docker-compose/database-migrations/db-changes/datasets/0083_create_table_rt_dataset.sql
- docker-compose/database-migrations/db-changes/datasets/0084_add_expiration.sql
- docker-compose/database-migrations/db-changes/import/0005_add_expiration.sql
- docker-compose/database-migrations/db-changes/studies/0032_update_quality_tag.sql
- docker-compose/database-migrations/db-changes/studies/0033_add_expiration.sql
- docker-compose/database-migrations/db-changes/users/0008_add_expiration.sql

## Release Notes v2.13.1, 2026-07-15 (Hot fix)
- Roadmap feature: auto-execution: complete execution template with offline token
- Hot fix for auto BIDS export launch when modifying study history grid size
- Hot fix for Copy datasets: with .tsv file from Excel and "wrong" line break

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0076_add_offline_token_to_execution_template.sql

## Release Notes v2.13.0, 2026-07-08 (Feature release)
- Roadmap feature: Arbitrary file import & data relationship
- Preparation for Kubernetes: optimize Keycloak host
- Bug fix for vr issue (MultiframeExtractor), team Neurinfo
- Integration tests: extended for StudyDraftTest scenario
- Welcome page: better display numberOfQueries while loading
- Login page: password policy update text removed (now standard)

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0074_add_extra_data_for_acquisition.sql
- docker-compose/database-migrations/db-changes/datasets/0075_rename_examination_extra_data_file_path.sql
- docker-compose/database-migrations/db-changes/users/0007_create_events_last_update_index.sql

## Release Notes v2.12.1, 2026-06-25 (Hot fix)
- Fix copyDatasets report + statistics export download
- Extend Raw Data Storage (_PhysioLog + _RR(_TENSOR))
- New env-variables for OHIF viewer: max requests
- Study: less fields mandatory now (introduced with study draft)

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/studies/0031_study_extra_details_optional_fields.sql

## Release Notes v2.12.0, 2026-06-16 (Feature release)
- Roadmap feature: S3 storage PR, first version
- Maintenance: migration to **Angular 21** (main frontend library updated)
- Feature: Keycloak: de-/activate an user from within Shanoir GUI (ROLE_ADMIN)
- Feature: Keycloak: de-/activate OTP for an user within Shanoir GUI (ROLE_ADMIN)
- Fix for MultiframeExtractor (Enhanced DICOM)
- Fix BIDS import examination date from scans.tsv and sessions.tsv
- Fix(dicomweb): return buffered DICOM body from findInstance
- Fix issue#3547: Fix email subject for studies (study draft)
- Feature: ShUp: mass import adding exam comment to check if exam already exists
- BIDS dataset: display in Papaya, as NIfTI
- Statistic export:  dataset source (when copied) added
- Auto-exec at import: configuration available, processus not working yet

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0071_create_execution_template.sql
- docker-compose/database-migrations/db-changes/datasets/0072_create_miscellaneous_parameter_table.sql
- docker-compose/database-migrations/db-changes/datasets/0073_update_statistics_procedure.sql
- docker-compose/database-migrations/oneshot-updates/clean_running_execution_status.sql
- docker-compose/database-migrations/oneshot-updates/subject_without_study.sql

## Release Notes v2.11.4, 2026-06-10 (Hot fix)
- Fix for findBySubjectIdentifier REST call: create new subject

## Release Notes v2.11.3, 2026-05-25 (Hot fix)
- Multi-job fixes : fixes related to v2.11.2

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0070_multi_job_fix_for_new_fields.sql

## Release Notes v2.11.2, 2026-05-20 (Feature release)
- Multi-job integration : Shanoir can now manage multi-job VIP execution

**db-changes to apply**:
- docker-compose/database-migrations/db-changes/datasets/0069_multi_job_processing_update.sql

## Release Notes v2.11.1, 2026-05-13 (Hot fix)
- Fix Solr indexation : Automatic detection of solr scheme change + autoIndex at start-up

## Release Notes v2.11.0, 2026-05-12 (Feature release)
- Roadmap 2025/Q3+Q4: **MR-004 feature**
- Roadmap 2025/Q3+Q4: **BIDS validator feature**
- Roadmap 2025/Q3+Q4: **MySQL 5.7 to MariaDB 11.4 LTS upgrade**
- Roadmap 2026/Q1+Q2: **Data reuse agreement feature**
- Roadmap 2026/Q1+Q2: **2FA (OTP) for ShanoirUploader feature**
- Fix OHIF AI segmentation: configure onnxruntime-web wasmPaths
- Keycloak security upgrade: migrate to version 26.2.5
- Fix: ShUp: Query PACS: multiple patients, but same PatientID: show studies

**schema.xml (Solr search index): new field added dataReuseAgreement**

**db-changes to apply (folder has now changed with new mechanism)**:
- docker-compose/database-migrations/db-changes/datasets/0065_create_table_sr_dataset.sql
- docker-compose/database-migrations/db-changes/datasets/0066_add_data_reuse_agreement_for_exam.sql
- docker-compose/database-migrations/db-changes/datasets/0067_add_statistics_procedure.sql
- docker-compose/database-migrations/db-changes/datasets/0068_subject_id.sql

## Release Notes v2.10.0, 2026-03-24 (Feature release)
- Roadmap 2026/Q1+Q2: **Study draft feature**
- Studies are now draft by default and are created once a ROLE_ADMIN user validates them.
- The study card rule copy and import rules functionalities are restored.
- Unthread VIP execution monitoring.
- Fixing a bug blocking the download of DICOM series exceeding a certain size.
- Fixing a bug in ShanoirUploader when trying to mass import from excel file on a study with study card set to “mandatory”.
- New “check for updates” feature in ShanoirUploader.
- Splitting of database container into database and migrations.
- SQL query optimization, particularly used in a mass processing context.
- createExecutionMonitoring right removing to allow every role to run executions.
- output_extraction can now be based on dataset criteria, not only processing criteria.

**db-changes to apply**:
- docker-compose/database/db-changes/studies/0028_add_study_draft.sql
- docker-compose/database/db-changes/studies/0029_create_study_extra_details.sql
- docker-compose/database/db-changes/studies/0030_add_start_end_date_to_studies.sql
- docker-compose/database/db-changes/datasets/0064_add_study_draft.sql

## Release Notes v2.9.3, 2026-03-04 (Feature release)
- Performance improvements in STOW-RS and PACS communication.
- Fix for STOW-RS issue with subject replication.
- Fixed reconstructed series missing in SHUP.
- Security and authentication fixes, including Keycloak 2FA QR code display.
- Improved handling of metadata in DICOM-web.
- Fixes related to ImageOrientationPatient and tag structures.
- Enhanced robustness in acquisition and dataset import workflows.
- Improvements in statistics computation, including overall statistics and automatic execution at startup.
- Optimized recognition of parallel acquisition techniques.
- Fixed issues when retrieving public studies before statistics computation.
- Frontend and dependency updates.

**db-changes to apply**:
- docker-compose/database/5_add_computeOverallStatistics_procedure.sql (only if not done with previous release)

## Release Notes v2.9.2, 2026-02-09 (Feature release)
- Roadmap: **Security: Add HTTP CSP-header**
- OHIF viewer upgrade: much **better segmentation tooling** within OHIF v3.11.0
- Security/Keycloak: option to active 2-Factor-Authentication (disabled by default).
So now the shanoir-theme is ready for 2-Factor-Auth with OTP.
- Prepa MR-004 and copy datasets fix (successfully tested with 1250 datasets)
- Instance/server statistics on the welcome page

**db-changes to apply**:
- docker-compose/database/db-changes/datasets/0062_add_overall_statistics.sql
- docker-compose/database/db-changes/datasets/0063_add_computeOverallStatistics_procedure.sql

## Release Notes v2.9.1, 2026-01-28 (Hot fix)
- Fix bug with equipment modality type selection

## Release Notes v2.9.0, 2026-01-20 (Feature release)
- Roadmap: **Update password policies** (12 chars etc.)
- SMTP configuration (.env from outside, THX! to Axel and Anthony)
- Upgrade and fix on **copy datasets** feature (former Derived study)
- Equipment preparation for OLDEP-TBS
- **Preclinical import**: a lot of bug fixes
- **Single-study subject**: final clean-up in frontend
- **Unique subject name** : better form validation
- Remove button columns from **csv table exports**
- **Solr date filters** : now specified dates are "included"
- Better downloaded **zip file name**
- **Download options** : 
    - Mention 'only for dicoms datasets' whith nifti
    - Propose granularity for ordering when downloading
- **Quality / Study Cards** rules edition bug fixes

**db-changes to apply**:
- docker-compose/database/db-changes/studies/0027_equipment_unicity.sql
- docker-compose/database/db-changes/preclinical/0004_sync_subject_ids.sql
- docker-compose/database/db-changes/preclinical/0005_rename_col_extradatatype.sql


## Release Notes v2.8.1, 2025-12-10 (Hot fix)
- Fix download bug with NIfTI files

## Release Notes v2.8.0, 2025-12-09 (Christmas release)
- Angular update (v19 to v20)
- Checkstyle (code quality) introduction + increased check levels (touches really many files)
- Roadmap: New import: DICOMWeb STOW-RS
- Roadmap: Extend new rights for execution
- Download refactoring (processed datasets) + bug fix for tree download
- Neurobagel interoperability: participants.tsv (existed, but much better now)
- Single-study subject: final frontend refactoring
- Examinations consistency check (on server)
- Fix for empty exams (rare), with expert/user role
- Fix for create subject and use defined: center prefix
- Fix for OHIF viewer: same exam, 2. import with new series
- Fix for BIDS imports
- Fix for Copy datasets (in projection to OLDEP-TBS)
- Performance optimization: faster Solr indexation (end of each import)
- Many more smaller bug fixes and performance optimizations
- **db-changes to apply**:
- docker-compose/database/db-changes/datasets/0060_ecc.sql
- docker-compose/database/db-changes/datasets/0061_stowrs.sql

## Release Notes v2.7.5, 2025-10-21 (Hotfix)
- [Hotfix] Fix download bug for some datasets
- Change the "concact" mail address on the Shanoir public front page to : developers_shanoir@inria.fr

## Release Notes v2.7.4, 2025-10-20 (Hotfix)
- [Hotfix] Fix Shanoir Downloader bug with some Solr requests

## Release Notes v2.7.3, 2025-10-17
- Fix loading of prefilled values in dataset processing creation form
- Fix missing study name in subject details
- Better detection of compatible download formats for a given datasets selection
- Fix processings download bug
- clean up the database from deprecated references of origin study for a subject
- Fix VIP output extraction failing over bad hibernate set up
- Fix unit test in Shanoir Uploader
- Add mandatory syntax rules for the web app code (eslint) 
- Web app code refactoring to meet the new standards of the framework (ngModel)

## Release Notes v2.7.2, 2025-09-30
- Feature: DUA assistant
- Feature: Allow users to type in the study's name at import
- Fix: Mass nifti deletion per study is now available
- Fix: Java heap space issue for big exams into backup PACS in Shanoir
- Code cleanup

## Release Notes v2.7.1, 2025-09-15
- Bug fix for multi-exam import and no study card option
- Single-study subject: MS Import migrated (cleaned from SubjectStudy)
- Single-study subject: MS Datasets migrated (cleaned from SubjectStudy)
- Front-end refactoring on lists (exam, study, dataset): faster as reuse studyIds
- ShanoirUploader: pseudonymus key now from server (not locally anymore)
- ShanoirUploader: DICOM tree view: disable multi-patient selections (PACS or ZIP)
- **db-changes to apply**:
  - docker-compose/database/db-changes/datasets/0058_single-study_subject.sql
  - docker-compose/database/db-changes/studies/0024_single-study_subject.sql
  - docker-compose/database/db-changes/studies/0025_pseudonymus_key.sql

## Release Notes v2.7.0, 2025-08-26
- ShanoirUploader: all now released on Github (own workflow), packaging
with Java included to run on all OS (no Java installation necessary anymore)
- ShanoirUploader: option "no study cards" implemented
- Single-study subject: first big step: backend switched to single-study
- Performance optimizations on multiple levels (tree and security checks)
- Import form fixes: create subject/equipment etc.
- VIP executions/processing: get output datasets for examId
- ShanoirUploader: order imports tab by columns
- Bug fix: OFSEP, more than 1.000 centers: subjectName auto-create fix 
- Bug fix: for issue MrScanningSequence.DERIVED mapping
- **db-changes to apply**:
  - docker-compose/database/db-changes/studies/0024_single-study_subject.sql

## Release Notes v2.6.9, 2025-07-29 (Hotfix)
- Hot fix for VIP processing

## Release Notes v2.6.8, 2025-07-24 (Hotfix)
- Some fixes for VIP : https://github.com/fli-iam/shanoir-ng/pull/2923 , https://github.com/fli-iam/shanoir-ng/pull/2891, https://github.com/fli-iam/shanoir-ng/pull/2937

## Release Notes v2.6.7, 2025-06-25 (Hotfix)
- Fix delete subject from edit study (sync issue) https://github.com/fli-iam/shanoir-ng/pull/2895

## Release Notes v2.6.6, 2025-06-03 (Hotfix)
- Fix for VIP execs tracking : cutting list of dataset names to 66 max length 

## Release Notes v2.6.5, 2025-05-20
- Security: Keycloak update from 25.0.4 to **26.2.1**
- Angular update to 19.2.10
- Pseudonymization: update to [new version of DICOM standard](https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html)
- Better logs serieID folder duplicate issue

More info: https://github.com/fli-iam/shanoir-ng/releases/tag/NG_v2.6.5


## Release Notes v2.6.4, 2025-04-29
- **Roadmap:** Configurable study cards, web import only (ShUp coming in the next weeks)
- Fix for issue #2796: delete DICOMs from DICOM server only, if entity is origin (source == null)
- Fix for Enhanced MR Image: index out of bounds (issue #2647)
- ShanoirUploader: remove XML usage (only json, clean legacy code)
- ShanoirUploader: bring back to work integration tests for REST-API of server

## Release Notes v2.6.3, 2025-04-16
- 1741 : solr auto exec complete #2582 (technical roadmap)
- Solr indexation not blocking anymore when failed #2618 (technical roadmap)
- Fix download issues with datasets (having a processing with lots of inputDatasets)
- VIP tracing: huge extension
- Fix for ShUp: KO for profile OFSEP
- Fix for create AnimalSubject (preclinical)
- Fix for studyTags == null in MS Datasets (when create or update study in MS Studies)
- Extend meta-data in Shanoir for sliceThickness and numberOfSlices
- Fix performance issues with huge subject list in tree view #2676
- Web import: multi-exam zip import: fix for missing profile

## Release Notes v2.6.2, 2025-03-18
- **Roadmap**: account request upgrade
- **Roadmap**: add tags to datasets in mass, via REST-API
- Feature: add account name into account/extension request mails
- Feature: extend ShUp to display seriesNumber in tree GUI view (DICOM Q/R)
- Fix for preclinical subjects list

## Release Notes v2.6.1, 2025-03-04
- shanoir-issue#2658: delete dataset (async), delete dataset optimization (none-blocking on db-connection anymore, async)
- Increase db-pool size (Hikari) of ms import and ms datasets
- open-api/swagger fix to display REST interface doc
- Hot fix: DicomWeb /instances (== fix for issue #2654), contains exception fix
for content-length in DicomWebService (fix for OHIF DICOM SEG overlay issue)
- ShUp: modality == null for mass import fix

## Release Notes v2.6.0, 2025-02-24
- **Update to Angular 19**, from 17 (technical roadmap to keep frameworks up-to-date)
- **Spring Boot 3.4.0**, from 3.2.2 (technical roadmap to keep frameworks up-to-date)
- **Search (Solr) sorting index** (== DICOM.seriesNumber) added to search table/filter
- **Performance optimization** on subject list loading (see Ican 3.000 subject list)
- **DICOM deletion optimization: cascade delete**, now when an exam is deleted, the DICOM
study is called for deletion, same for acquisition and dataset
- **Stats export: now in 50.000 chunks as well** (reduce high resource consumption)
- New implementation of source and copies for copy-datasets feature (derived study)
- BIDS import: fix for mac-os files in zip file and fix for no-ses-folder imports
- FUNDINGS.md and CONTRIBUTORS.md added
- MrScanningSequence.FFE added to enum
- New tree view (GUI): refresh tree button added (if new data imported in between)
- Search (Solr) indexation: now in chunks of 100.000 documents and async (avoid bottlenecks)
- OHIF viewer: fix for XA-modality DICOM, now as well displayed (RHU eCAN)
- REST-API extension: in/output download from a list of processingIds (RHU PRIMUS)
- Fix for Spring Boot update: OHIF missing images (content-length exception)
- Fix for import mail (sent by Shanoir): order by seriesNumber now
- Fix for frameOfReferenceUID in pseudonymization module
- Fix for image preview with Papaya, opening dataset after dataset
- Feature: solr search detects keywords and switches automatically to expert mode
- Shorten acquisition names in tree (acquisitions with many datasets)
- Fix manual import of processed datasets and tree display
- Feature: delete subject: display list of linked studies and attention on consequences
- Feature: delete exam as async task in jobs and included fixes
- Ops: bootstrap.sh adapted for docker-compose-dev.yml
- New release of ShanoirUploader, see here: https://github.com/fli-iam/shanoir-ng/wiki/ShanoirUploader-Release-Notes

## Release Notes v2.5.1, 2024-11-13 (hotfix)
- Fix for create-subject (new) with ShUp (see issue https://github.com/fli-iam/shanoir-ng/issues/2497)

## Release Notes v2.5.0, 2024-11-05
- New tree view: filter by subject name alphabetically, or by id, or by keyword
- Stats download export (OFSEP), now as async task in Job list, to avoid connection timeout in hospital env
- Ignore series, with BurnedInAnnotation == YES, by default and do not import them
- New releases of ShanoirUploader, see here: https://github.com/fli-iam/shanoir-ng/wiki/ShanoirUploader-Release-Notes
- We used to convert and store niftis at the import, this is not the case anymore. We are now able to delete, study by study, the existing niftis (for environmental, or financial purpose). Please send us an email in case you want the niftis of your study deleted.
- Fix: avoid empty subject names now in shanoir (create subject) and filter beginning/trailing spaces in subject names in the tree to show an even better alphabetical order

## Release Notes v2.4.0, 2024-10-01
- **Web GUI: New tree view**: keep study tree always open and open details on the right
(see more here: https://project.inria.fr/shanoir/new-study-tree-navigation/)
- **OHIF-viewer migration from v2 to v3 (big step)**, now on latest **v3.9.74**
(see more here https://project.inria.fr/shanoir/new-version-of-viewer-ohif-integrated/)
- OHIF viewer: select 1-10 timepoints to compare examinations in one view (browser tab)
- In Chrome: new download options: **all DICOM files (unzipped) in one folder**
- **Study's history**: study-admins can now see all events, that happened on their study
- Important **security hot fix** on com.mysql:mysql-connector-j
- **Security update**: latest version of Keycloak migrated (**v25.0.4**)
- No more redirecting Users to homepage when opening a page requiring to be Expert or Admin
- Solr search: fix for import date filter in facets (left column)
- Solr search: show full content of cell in table with on-mouse-over
- Fix error message when creating an account with an already existing email address
- Fix for very big series with n-folders for their images (VHD + zip file import (not ShUp))
- Fix for Bruker import: select study card (as MR)
- Legacy architecture pattern: open-session-in-view removed from microservices import, users
and studies
- Tag creation: auto-focus and validate with 'Enter' key

## Release Notes v2.3.1, 2024-07-11
- Second migration to java 21
- Bugfix on tag on OFSEP server (study edition too slow)
- Bugfix on examination update (subject update)
- Bugfix on dataset-metadata for old datasets
- Technical upgrade

## Release Notes v2.3.0, 2024-06-26
- Bugfix on processed datasets & processing (processing display and deletion, processed datasets in solr, etc..)
- Bugfix on study copy for preclinical subjects
- Bugfix on studycard with dicom fields multiplicity
- Tags on datasets (not from the interface yet)
- Tags are now displayed in solr
- Migration to java 21 (temurin)
- Update swagger (API interface) to make it functional
- Studycard policy (after import or only on demand)

## Release Notes v2.2.1, 2024-05-22
- Mass NIfTI conversion: fix for /tmp space usage (disk saturation problem)

## Release Notes v2.2.0, 2024-05-14
- Mass NIfTI conversion
- CoilType SYNERGY added for ofsep-import-bug-fix
- Add S to ScanningSequence for ofsep-import-bug-fix
- New properties API endpoints
- Add examination.comment to examination-list
- Filter tasks/jobs by user
- shanoir-issue#2155: improve delete of examination
- Migration Angular 15 to 17
- Filter processed datasets in Solr

## Release Notes v2.1.1, 2024-03-13
- Security update: Keycloak, new version 23.0.5 from 20.0.0
- Mass downloads in Chrome, fixes for Windows
- Mass processing with VIP: corrections/extensions/logs
- Fixes + refactor for downloads (WADO-URLs)

## Release Notes v2.1.0, 2024-03-05
- Migration to Spring Boot 3.2.2 (from 3.1.2)
- New import data type: XA DICOM Images
- WebGUI: error console, allow scrolling in Linux version, of Firefox
- Fix: manage subjects: create new subject (force selection of study)
- Fix for PACS query: StudyRootLevel
- Exam deletion: continue deletion, when images missing
- Study volume storage: performance optimization
- PACS Import: ShUp + webGUI: use wild cards again
- New API endpoint to expose study statistics
- ShUp: code integration v8.0.0 of ShUp (big refactor)
- ShUp: create equipment + center from ShUp

## Release Notes v2.0.9, 2024-01-30
- Fix for ShUp import issue with raw data storage (fixed on server, applies for all new imports)
- Fix for PRIMUS: missing db connections
- PRIMUS: statistics export extensions

## Release Notes v2.0.8, 2024-01-25
- Hot fix PRIMUS
- Hot fix downloads, single-dataset

## Release Notes v2.0.7, 2024-01-23
- Hot fix PRIMUS

## Release Notes v2.0.6, 2024-01-23
- Roadmap: derived studies!!!
- Create new study: better indicate must-have values with *
- Jobs table: fix for date format
- Download: duplicate dataset_files, avoid huge logs
- Statistics export: extended with dataset file size + series number (sorting index)
- vip-2-vip: mass processing extensions for PRIMUS
- shanoir-issue#1943: use dicom data to pre-fill center and acq equipment forms during imports
- Study cards: clean up for incomplete rules

## Release Notes v2.0.5, 2023-12-19
- Shanoir hotfix missing sop uid

## Release Notes v2.0.4, 2023-12-19
- Hotfix for processing

## Release Notes v2.0.3, 2023-12-14
- Quality control/cards: pre-final version
- VIP integration: execMonitoring and more...
- Keycloak logs to named volume
- ShUp: rememberProfile flag added
- BIDS import : [NIRS modality](https://bids-specification.readthedocs.io/en/stable/modality-specific-files/near-infrared-spectroscopy.html) now implemented
- [CI]: auto-generated tagged docker-images

## Release Notes v2.0.2, 2023-11-23
- Bug fix: all DICOMs download issue (multi-part header in files)
- Bug fix: Solr search: acquisition equipment errors
- Big refactoring on VIP-related operations
- Bug fix: some wrong exam dates in Solr search (correct format now)
- Bug fix: multi-frame download issue (via DICOMWeb-REST link)
- Bug fix: Fix some small issues on dataset view
- Auto-create release-version-tagged docker images per microservice (Kubernetes prepa)

## Release Notes v2.0.1, 2023-11-07
- Chrome browser: mass downloads via web GUI + change on Firefox usage
- Fix for import-from-pacs with multiple DICOM studies
- import-from-pacs: performance optimization with query pacs
- Data user agreement (DUA): fixes and optimizations
- Refactor ShanoirUploader finished: now common code with MS Import
and migrated to dcm4che3 library, imports from files and pacs working again
- Performance optimization: getAllSubjects from study details
- Infrastructure: migration to Debian Bookworm

## Release Notes v2.0.0, 2023-10-10
- Migration to Spring Boot 3 and Java 17 (before 2 and Java 11)
- Beta-version for test: mass processing and integration with VIP
- Extension for ofsep-identification-pipeline value storage
- Multi-exam import: optimizations and fixes
- Storage volume: now as part of the list of studies, to have an overview
- Search extension (Solr): now filter by equipment and subject type
- WebGUI: re-introduction of measurement units
- WebGUI: imports (all) better error/ignore management + display
- BIDS-tree generation: fix for wrong subject prefix in dataset file names
- Fix for OFSEP: NPE with isSpectro on server
- Fix for EEG import
- Fixes for quality cards
- Fixes for preclinical subject management
- ShanoirUploader: big refactoring to share code with MS import + migration to dcm4che3 (before 2)

## Release Notes v1.6.9, 2023-07-06
- Hot fix of hot fix: make new datasets again downloadable

## Release Notes v1.6.8, 2023-06-29
- Hot fix: block some datasets within a time range from download/access

## Release Notes v1.6.7, 2023-06-08
- Hot fix: edit study member and change rights

## Release Notes v1.6.6, 2023-06-07
- Open data: DataCatalog and Datasets for bioschema and Google Dataset Search, by Pierre-Henri (https://github.com/fli-iam/shanoir-ng/pull/1726)
- Jobs menu: better import messages, by Youenn (https://github.com/fli-iam/shanoir-ng/pull/1727)
- Server log messages: better import logs (reduced)
- Fix for long center names, by Julien
- Fix for subject-prefix per center, by Pierre-Henri
- Fix for multi-exam-zip import, by Jean-Come
- Infrastructure: migration to Debian Bullseye (from Stretch), by Julien

## Release Notes v1.6.5, 2023-05-23
- fix import bug ("body" in coil in studycards)

## Release Notes v1.6.4, 2023-05-09
- Download datasets limit to 500 (https://github.com/fli-iam/shanoir-ng/pull/1661)
- New statistics procedure (export)
- Quality control fixes (https://github.com/fli-iam/shanoir-ng/pull/1654)
- Import summary logs back to work (https://github.com/fli-iam/shanoir-ng/pull/1677)
- Study volume counter: include extra file(s) size (on exams)
- Bug fix: white page issue (clean cache required) (https://github.com/fli-iam/shanoir-ng/issues/1678)
- Bug fix: create acquisition equipment from import (https://github.com/fli-iam/shanoir-ng/issues/1625)
- Bug fix: invite new user to study using userName
- Bug fix: allow blocked import for one user (related_datasets issue)
- Some GUI optimizations

## Release Notes v1.6.3, 2023-04-19
- Quality control, v1 (retrospective data)
- Downloads (all) direct streaming of result
- New graphical interfaces: public catalog + home page + access requests
- Study volume counter (for new imported data)
- Bug fix: Solr selection tab: delete datasets from selection
- Bug fix: for parallel acquisition technique

## Release Notes v1.6.2, 2023-03-30
- add subject name to single dataset download
- optimize VIP (Virtual Imaging Platform, CREATIS) integration
- massiveDownloadByExamId added (front + back)
- fixes on access requests (e.g. mail sending and mail content)
- Dataset search (Solr): directly open OHIF-Viewer added
- 2 fixes for examDate missing in Search datasets (Solr) + wrong version of OHIF viewer
- oneshot optimization + fix version of Angular docker image

## Release Notes v1.5.1, 2023-02-15
- Fix for account extension request
- Fix for Solr search date filtering

## Release Notes v1.5.0, 2023-02-08
- Roadmap issue: [[NG-2021-16] Access Request](https://github.com/fli-iam/shanoir-ng/issues/1073)

Study admins have already received an information email on the subject.
users can now be invited by email address to join
studies in Shanoir. If studies are "visible by default" anonymous users or any other user already
in Shanoir can ask an access to a study. Once the access request "accepted" users are directly added
to studies, what will save everybody a lot of time and give higher control to study admins.

- Roadmap issue: [[NG-2022-9] Towards FAIR datasets in Shanoir: step 1 "Findable"](https://github.com/fli-iam/shanoir-ng/issues/1363)

Studies, that select "visible by default", are now display on a public catalog page, see
screenshot, and expose very little meta-data publicly (no public access to the data!).

- Roadmap issue: Migration to version 20.0.0 of Keycloak (security update)

- Performance optimization: studies + subjects lists

- Minor fixes: examination list fix #1524

## Release Notes v1.4.3, 2023-01-18
- Fix for 4D MULTIGRE
- Study detail: adds pseudonymization profile to study and displays it
- FAIR: FINDABLE: add schema.org data catalog header to login page for auto-indexation via web bots

## Release Notes v1.4.2, 2022-11-17
- OHIF viewer: performance fix

## Release Notes v1.4.1, 2022-11-10
- Multi-exam web import (ZIP)
- Some fixes

## Release Notes v1.4.0, 2022-10-25
- OHIF viewer integration
- DICOMWeb implementation
- New WebGUI import (clinical context)

## many more, missed to update in the past

## Release Notes v1.1.10, 2022-03-30
- Fix for shanoir-issue#1234 dataset download comment contains '/' bug
- Fix for Solr bug (can't use several keywords)
- Fix for Clinical context bug

## Release Notes v1.1.9, 2022-03-23
- **Fix for Solr Search and multiple word search**

## Release Notes v1.1.8, 2022-03-16
- **Fix on study tabs**
- **Fix on downloads with "/"**

## Release Notes v1.1.7, 2022-03-09
- **BIDS-Import! (raw NIfTI, no DICOM required)**
	- The import of a single-subject zip file in BIDS format is now possible using the web interface
		- We have this limit, because of the too big file sizes otherwise
	- With multi-modality (MR, CT, EEG) and multi-session (exams) support
	- We are moving into the direction of mass imports:
		- This development is the first step, to allow multi-subject imports on a local BIDS structure
		  using ShanoirUploader in the next weeks
		- Please do not forget, that we support already a mass import using a CSV file
		  from a clinical PACS using ShanoirUploader (used for 800 patients in two days!)
	- THX to Jean-Come!
- **Multiple search optimisations**
	- Auto-completion and paging now in facets on all available data, not only the displayed facets
	- THX to Julien!
- **Tabs for View/Edit Study**
	- The information on View/Edit study has become more and more over the last months
	- Now we have introduced a tab based structure, to better display the information
	- THX to Julien!

## Release Notes v1.1.6, 2022-02-02
* **BIDS (Brain Imaging Data Structure v1.6.1) Auto-Export**, v1.0 FINISHED
(PR [852](https://github.com/fli-iam/shanoir-ng/pull/852))
Please see the very nice video of Jean-Come on [shanoir.org](https://project.inria.fr/shanoir/news/):
Upcoming imports, can now use the study cards in Shanoir-NG
to generate automatically a compliant BIDS tree (raw NIfTIs).
We can discuss for the future, if sharing rights dedicated to the BIDS tree
could be interesting (not share the DICOMs, but the NIfTIs in BIDS format)
When the re-application of study cards is implemented, this feature will
apply on retrospective studies too.

* **Subject-Name-Prefix per center** (PR [1178](https://github.com/fli-iam/shanoir-ng/pull/1178))
Concerns imports with the WebGUI only, no change for ShUp;
Now in Edit Study you can configure a PREFIX for each center, that will be proposed
for the Subject Name Creation during the import, to harmonise the subject naming.

* **Shorter import**: (PR [1185](https://github.com/fli-iam/shanoir-ng/pull/1185)) you will save one click, as "Import now" is now on the
clinical context page of the import, what avoids clicking on Next before.

## Release Notes v1.1.3, 2021-12-15
* **Import Processed Dataset** (PR [1086](https://github.com/fli-iam/shanoir-ng/pull/1086))
* **Papaya now full-screen** (PR [1114](https://github.com/fli-iam/shanoir-ng/pull/1114))
* **Email sent to user, when new user added to study** (PR [1143](https://github.com/fli-iam/shanoir-ng/pull/1143))

All details under: [PR List](https://github.com/fli-iam/shanoir-ng/pulls?q=is%3Apr+is%3Aclosed+merged%3A2021-11-25..2021-12-20+base%3Adevelop+sort%3Aupdated-desc)

## Release Notes v1.1.1, 2021-11-24
* **Set login options clearer :** (PR [1098](https://github.com/fli-iam/shanoir-ng/pull/1098))
* **Display correctly animal therapies / pathologies :** (PR [1097](https://github.com/fli-iam/shanoir-ng/pull/1097))
* **[Bug Fix] Remove unnecessary study-card warning :** (PR [1095](https://github.com/fli-iam/shanoir-ng/pull/1095))
* **Update statistics procedure to export dates :** (PR [1089](https://github.com/fli-iam/shanoir-ng/pull/1089))
* **Columns resizing feature :** (PR [1082](https://github.com/fli-iam/shanoir-ng/pull/1082))
* **Send a mail to the study admin when an import fails :** (PR [1011](https://github.com/fli-iam/shanoir-ng/pull/1011))

## Release Notes v1.1, 2021-11-15
* **New Search and all other tables: configure column width with mouse drag** In all tables with sh-ng an user can now manipulate the column settings for each table using the mouse, and for each table the configuration is stored in the browser.
* **Receive Member Mail** If a new member is added to a study, a study responsible can receive an email.
* **Image preview online (Papaya) optimised** Images are better centred now for preview in browser.
* **Increase Keycloak access token lifetime to 15 minutes** Token lifetime has been increased to 15min to avoid disturbance with very big file uploads.
* **Direct links added to better navigate between entities** Move better between the entity hierarchy: exam -> subject/acquisition, subject -> study/exam etc.
* **Progress bar for the import/upload** For very big uploads: now a upload progress bar is displayed.
* **Automatic database updates** db-changes contains numbered files now, that are automatically applied on the database, if missing,
to perfectly trace the evolution of the database for everybody.
* **GDPR text on account request form** (PR [GDPR](https://github.com/fli-iam/shanoir-ng/pull/1035))
For each account request the Inria text for GDPR compliance is displayed.
* **Tags on subjects** (e.g. tag a subject with a clinical score value) (PR [tags on subjects](https://github.com/fli-iam/shanoir-ng/pull/1016))
Configure available "free text tags" on study level (expert) and select them during import for each subject.
* **Migration to Spring Boot 2 and Java 11**
(PR [Spring Boot 2 Migration](https://github.com/fli-iam/shanoir-ng/pull/974))
Spring Boot 1.4.1 not supported anymore since 2019. Mandatory update!
* **FIX: new search:** subjects with "-" minus characters can be directly found in none-expert search!
(PR [custom solr config to fix "-" minus tokenizer issue](https://github.com/fli-iam/shanoir-ng/pull/1026))
* **Import jobs overview:** direct link to created exam (PR [direct link to exam](https://github.com/fli-iam/shanoir-ng/pull/1038))
When the list of import jobs is displayed, the created exam can now be accessed via a direct link to avoid searching it.
* **FIX: Password reset allows usage of old password #192** (PR [https://github.com/fli-iam/shanoir-ng/pull/1061](https://github.com/fli-iam/shanoir-ng/pull/1061))
* Last deployment done on the 20.09.2021
