:warning: Disclaimers :warning:
We do not take any responsibility on any data loss with the below recommendations!

# Type of files (persistent and temporary)

## MS Studies - persistent
- Study files (protocol, zip) (table protocol_file_path)
- Data use agreement (.pdf) (table data_user_agreement_file)

Either in /var/studies-data or in studies S3 bucket.
## MS Studies - temporary
- BIDS tree (on-the-fly) in /var/bids-data (used by MS Datasets as well to mutually complete meta-data)

## MS Datasets - persistent
- Examination files, named extra-data (contains either clinical or preclinical extra-data, e.g. Bruker zip archive) (table extra_data_file_path)

Either in /var/datasets-data or in datasets S3 bucket.
### Dataset files (table dataset_file)
MOST IMPORTANT: contains links to DICOM files in dcm4chee-arc or to BIDS files (NIfTI format)
- http://pacs (DICOM), either WADO-URI or WADO-RS format, dcm4chee-arc itself stores either in file-system or S3
- file:///var-datasets/... (old NIfTI files)
- s3:///datasets/... (when using S3 storage), other than DICOM, e.g. BIDS imported NIfTI files

## MS Datasets - temporary
- BIDS tree (on-the-fly) in /var/bids-data (used by MS Studies as well to mutually complete meta-data)

## MS Preclinical - persistent
## MS Preclinical - temporary

## MS bids-validator - temporary
- BIDS tree (on-the-fly) in /var/bids-data to validate the generated BIDS tree

# File-system or S3

Shanoir offers the possibility to store your persistent data either with a **file-system**
approach (standard) or a **S3** (Amazon Simple Storage Service) approach (to configure).
In general, **temporary files** like the DICOM files used during the import or on-the-fly
converted NIfTI files are **NOT** considered as persistent storage and remain managed in the
file-system, mostly in a /tmp folder/named volume, that exists for this specific reason and
that is shared between multiple microservices to give shared file-system based access.
Depending libraries, we use e.g. for DICOMDIR generation or BIDS validation, still use a
file-system based approach and we did not want to re-implement them again, at least not now.

# File-system
Do nothing, works out of the box.

By default, as adapted for developer environment, and not for production environment,
where we want to persist all our data storage in Shanoir long time, Shanoir stores its content
in **Named Volumes**, that are part of the local Docker Engine and Docker is taking care
of them. More info on Named Volumes: [Docker Documentation](https://docs.docker.com/storage/volumes/).

Therefore, see on the bottom of the **docker-compose.yml**, the declaration of all named volumes used:
* volumes:
*   keycloak-database-data:
*   rabbitmq-data:
*   database-data:
*   datasets-data:
*   extra-data:
*   studies-data:
*   dcm4chee-ldap-data:
*   dcm4chee-sldap-data:
*   dcm4chee-database-data:
*   dcm4chee-arc-wildfly-data:
*   dcm4chee-arc-storage-data:
*   solr-data:
*   certificate-share-data:
*   tmp:
*   logs:

Please find below the named volumes necessary to adapt for long term, persistent production
storage:
* **keycloak-database-data**: contains your user database
* **database-data**: contains all SQL data of all Shanoir microservices
* **datasets-data**: contains all NIfTI files generated during import
* **extra-data**: contains all extra files, attached to exams in shanoir
* **studies-data**: contains all extra files for studies, like DUAs and study protocols
* **dcm4chee-database-data**: contains all SQL data of the internal PACS of Shanoir
* **dcm4chee-arc-storage-data**: contains all DICOM files of the internal PACS of Shanoir
* **certificate-share-data**: could contain your certificate, but in production better store outside
* **logs**: contains all log files, important to persist as well

On your production environment you have two options to adapt the above storage to a long term solution:
1. You use local mount, so called **Bind Mounts**, and mount your local disk space
[Bind Mounts](https://docs.docker.com/storage/bind-mounts/)
2. You use the Named Volumes with **volume drivers** etc. and configure your corresponding solution

Take care of the final backup of your corresponding storage space for all data above.

In our config the volumes **datasets-data**, **dcm4chee-arc-storage-data** and **studies-data** are hosted directly on a NAS.
The other volumes are local to the VM. In terms of volume, it is mainly the first two (datasets-data, dcm4chee-arc-storage-data)
that are big (NIfTI and DICOM files). _studies-data_ and _extra-data_ contain the additional files attached to studies or datasets.
We are in the order of 10 gigabytes for studies-data. extra-data is almost empty so we did not deport it.

# S3
Switch **SHANOIR_STORAGE_TYPE** from "file-system" to "**s3**" and complete the properties for your
S3 endpoint.

## Configuration (docker-compose), edit .env
Please edit the file .env at the top level of the shanoir-ng code repository to switch to s3.

* SHANOIR_STORAGE_TYPE=s3
* S3_ENDPOINT=your-endpoint
* S3_REGION=your-region
* S3_ACCESS_KEY_ID=your-access-key
* S3_SECRET_ACCESS_KEY=your-secret-access-key

# Developer testing with S3-Ninja
- Please use the additional docker-compose file "docker-compose-dev-s3.yml"
- Start Shanoir server with "docker compose -f docker-compose-dev.yml -f docker-compose-dev-s3.yml up"
- Connect to the S3-Ninja GUI to obtain the keys: [http://localhost:9444/ui](http://localhost:9444/ui)
- Add both keys to **.env** for your-access-key and your-secret-access-key
- Run again "docker compose -f docker-compose-dev.yml -f docker-compose-dev-s3.yml up"
- Attention: always run docker compose from shanoir-ng root folder to find .env file

# Migration steps (coming with S3 extension)
### Named volume extra-data removed
### Named volume preclinical-data added
### Named volume bids-data added (temporarily)
This volume is used to generate a BIDS-tree from the existing data already in Shanoir.
MS Datasets is the domain owner of this and delegates the subject-specific information
to MS Studies, that is why both require access to the bids-data folder.

:warning: Disclaimers :warning:
We do not take any responsibility on any data loss with the below recommendations!