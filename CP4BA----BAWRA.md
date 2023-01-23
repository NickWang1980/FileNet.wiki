## Workflow RT
![diag_baw_containers_arch](https://user-images.githubusercontent.com/12274449/213947073-cfbf3e73-acba-4531-8cc6-fd8ab2ec6889.png)
https://www.ibm.com/docs/en/cloud-paks/cp-biz-automation/22.0.2?topic=workflow-runtime

***

## IBM Workflow Authoring
![diag_wfl_impexp_install](https://user-images.githubusercontent.com/12274449/213947125-bfae5b0e-3d58-4e5b-800a-dd67928d9f00.png)
https://www.ibm.com/docs/en/cloud-paks/cp-biz-automation/22.0.2?topic=workflow-authoring

***

## Planning for installation
Authoring tooling (Case Builder) should only exist in the lowest stage,e.g. DEV. Here you can author and test your Case Management solutions. For any higher stage, you would use the Case Admin desktop (or the deployment manager) to deploy the Case solution artefacts. When moving to BAW containers on CNCF, you would add a Process Center installation which provides the Case Builder (and also WebPD) authoring tools. From Workflow Center, you export your BAW Case solution artefacts and you can either use the BAW admin desktop or the BAW container runtime workflow operations REST API to deploy the exported artefacts to the higher workflow runtime stages.
***
## BAW on Containers RT
![34c791018ab84780be7ba66d1937f112](https://user-images.githubusercontent.com/12274449/213952153-8e39ea40-d2ca-4c82-8af1-ee3a5cd190b0.png)
***
![b581121ecb2840ec8437c0feb637cedd](https://user-images.githubusercontent.com/12274449/213952202-f110f99a-10d9-4d6f-a7a5-078162f86f99.png)

