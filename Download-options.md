# Download options

Note : You need to have "Can download" rights on the shanoir study to be able to download.
If it is not the case, ask a study admin to give you those rights in the Members tab of the study menu.

## WebGUI: Solr Search
DICOM and NIfTI files can be downloaded from Shanoir-NG server using the web interface.
The Solr search table allows a very fine filter on the datasets and selected datasets
can be added into a kind of shopping/download basket and selected for DICOM or NIfTI download.

Limit: 500 datasets per download.

<img width="1806" height="550" alt="download_solR" src="https://github.com/user-attachments/assets/590c57d6-a0fe-4277-9a0b-d27230fcd3d2" />

## WebGUI: on each dataset or in the studies tree

<img width="1798" height="560" alt="download_tree" src="https://github.com/user-attachments/assets/751acebb-e0b5-4d4c-8c28-cff416f1dd39" />

## Python script: mass downloads
**shanoir_downloader.py** is the recommended tool for mass downloads from Shanoir-NG server.

## Python script + CSV-export of database (OFSEP)
The CSV-export of the entire database can be used as source of IDs to download and then
be injected into shanoir_downloader.py for actual download.

## ShanoirUploader: GUI contains a menu for dataset downloads
The GUI of ShanoirUploader contains a menu for downloads + a Java class ShanoirDownloader.java.

## REST-API of MS Datasets
The API endpoints are described on MS Datasets Swagger page of your instance (https://{your_instance}/shanoir-ng/datasets/swagger-ui/index.html) in the section "dataset".