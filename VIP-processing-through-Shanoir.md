# Virtual Imaging Platform  (VIP)
[VIP](https://vip.creatis.insa-lyon.fr/) is a web portal for medical imaging applications. It allows access to scientific applications as a service, as well as distributed computing resources available in the biomed virtual organization of the EGI e-infrastructure. VIP is developed and maintained by the [CREATIS](https://www.creatis.insa-lyon.fr/site7/fr) team of INSA Lyon.

Shanoir allows an authenticated user to process datasets on VIP platform pipelines. The resulting data is reintegrated into Shanoir as _processed datasets_.

# How to deploy your pipeline on VIP

Access VIP user documentation here : https://vip.creatis.insa-lyon.fr/documentation/

## Containerizing your pipeline

Your pipeline (i.e. script, executable) needs to be packaged into a docker container.
For that you need to :
- [install Docker](https://docs.docker.com/engine/install/) on your machine
- write a [Dockerfile](https://docs.docker.com/reference/dockerfile/)
- [build the Docker](https://docs.docker.com/build/guide/intro/) image from Docker file and test it
- [export the image](https://docs.docker.com/reference/cli/docker/image/save/) as an archive

You can follow this step-by-step official tutorial : https://docs.docker.com/guides/workshop/

## Describing your pipeline

In order to be integrated into VIP, your pipeline needs to be described following the Boutiques specification : https://github.com/boutiques/boutiques/tree/master/boutiques/schema

![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/eb918b7b-64a0-448c-93ac-6d959e054474)

## Pushing your pipeline to VIP
### Create a VIP user account
To access VIP pipelines and start execution from Shanoir, the authenticated user must have previously created an account on the VIP platform.

This user must have the **same email address than the Shanoir account**, so that the two accounts can be linked between the two applications.

To create an account on VIP, see https://vip.creatis.insa-lyon.fr/sign-up.html.

### Contact a VIP admin

To deploy your pipeline, its Boutiques descriptor needs to be provided to a VIP admin that will deploy it.

Contact the VIP team : https://vip.creatis.insa-lyon.fr/index.html#team

### Push your docker image
Your pipeline Docker image needs to be available either :
- on the Docker official public repository : https://hub.docker.com/
- on the VIP private repository : your image needs to be provided to a VIP admin

# How to process your Shanoir data on VIP with Shanoir UI
## Selecting dataset(s) to process

Datasets to process through VIP pipeline are **selected through the _Dataset search (Solr)_ view**.

Once the selection made, click the `Run a process` button. Users must have **admin rights on all the selected datasets**.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/634e261e-6ea4-42cc-823f-14515f6a623d)

## Choosing a pipeline

Users can then select one of the VIP pipelines he has access to. They click `Run this pipeline` button to configure the pipeline execution.

![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/721b1470-68fe-4304-acb3-c2ce3493a415)

## Configuring execution

- `Execution name` is filled by default but can me modified by the user
- `Group by` allow users to define the level of dataset files grouping (by dataset, acquisition, examination) expected by the VIP pipeline.
- `Dataset export format` allow users to select the dataset export format (NIfTI or DICOM) expected by the VIP pipeline.

Other fields are execution parameters, specific to the chosen pipeline.

`infile` type fields correspond to the selected datasets. User can alter their selection by using regular expressions in these fields.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/1f022821-27fc-4d82-b829-81ccc208ac1f)

Once the execution started (after a few seconds), users are redirected to the _Details on dataset processing_ view.

## Following execution

Users can follow the state of the execution through the _Jobs_ view.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/18f55ab0-dd60-45f7-bf44-a349199077e5)

In the _Details on dataset processing_ view, they can check the status of the execution, and download some logs from VIP.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/0351a496-57e8-4e49-a1ae-bd0de54b9682)

## Accessing results

At the end of a successful execution, _processings_ and _processed datasets_ are created under each selected datasets. 

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/973233c7-e273-4276-9c1f-4d70e60e4ab8)

The processings represents the VIP pipeline execution.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/ac74b90b-7845-4dd7-8690-681d5c29f0c2)

The processed dataset contains the raw results archive of the VIP execution, that can be downloaded through the `Download process data` button in the _Details on dataset_ view

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/8eddd7ef-bd78-4930-b6a8-abf110399eed)

Some pipelines (e.g. `ofsep_sequence_identification`) can trigger specifically developed post-processing.

# Video demo

[Shanoir x VIP : The OFSEP Sequence Identifier use case](https://www.youtube.com/watch?v=_Lpb3Pvw6e8)

[![Youtube Thumbnail](http://img.youtube.com/vi/_Lpb3Pvw6e8/0.jpg)](http://www.youtube.com/watch?v=_Lpb3Pvw6e8 "Shanoir x VIP : The OFSEP Sequence Identifier use case")

# How to process your Shanoir data on VIP with PyNoir

PyNoir is a python git repository maintained by the Shanoir team, its goal is to simplify, specify and serialize HTTP request to the Shanoir API. It's not specific to VIP statements, but a major part of the PyNoir code is relative to that. You can find the repository [here](https://github.com/fli-iam/py_noir). If you can not access to this repository, please get in touch with the Shanoir team.

## Configure your python client

Please refer to this [ReadMe](https://github.com/fli-iam/py_noir/blob/main/README.md). You can consider existing projects as example.

## Use your python client

You just have to execute your main.py. There is a log system and a resumption system directly in the generic source code. You can refer to this [ReadMe](https://github.com/fli-iam/py_noir/blob/main/README.md) for more details.




